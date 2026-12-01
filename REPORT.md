# Báo cáo Lab Day 17 — Agent Knowledge Base

> Sao chép tệp này thành `REPORT.md` ở gốc repo. Tối đa 4 trang. Mỗi nhận định nên dẫn về một con số hoặc một câu hỏi cụ thể (`q11`, `q14`…).

**Họ tên:** Nguyễn Như Duy An · **MSSV:** 2A202603783 · **Provider / model:** `LLM_PROVIDER=openai` (OpenRouter), `MODEL_STRONG=openai/gpt-4.1`, `MODEL_FAST=openai/gpt-4.1-mini`

## 0. Đọc repo (mục 0.1)

1. **Tính công bằng & cộng dồn token song song (`kb/llm.py`, `kb/flat_rag.py`):**
   - Benchmark công bằng vì mọi hệ thống (ngoại trừ `closed_book`) đều đi qua cùng một hàm `generate()` với cùng system prompt `ANSWER_SYSTEM`, cùng `chat()` client, cùng model `MODEL_STRONG` và `max_tokens=500`; biến số thay đổi duy nhất là ngữ cảnh (`context`) đưa vào. Ngoài ra, cache `out/cache/llm_cache.jsonl` lưu kèm `sec` (latency gốc) và phát lại khi cache hit nên thời gian đo không bị méo khi chạy lại; chi phí của LLM-as-judge cũng được `reset_usage()` tách riêng khỏi hệ thống.
   - Token của các thread song song được ghi nhận độc lập trên từng thread qua `_local = threading.local()` (`usage()` / `reset_usage()`). Trong `imap()` (và `pmap()`), trước khi chạy từng item trên worker thread, bộ đếm của worker được reset; trong khối `finally`, `child = reset_usage()` được cộng dồn về bộ đếm `parent` của thread gọi bằng `_merge(parent, child)` dưới bảo vệ của `threading.Lock()` (`_lock`).
2. **Metadata trang trong `data/raw/` (`kb/crawl.py`):**
   - Mỗi trang markdown có 7 trường front-matter: `url`, `title`, `section`, `prev`, `next`, `links`, `symbols` (khi đọc bằng `read_page()` sẽ có thêm `slug` và `markdown`).
   - Cách sử dụng ở các phần sau:
     - `links` và `next`: dùng trong **Part 3** (`tool_follow_links` của `kb/agentic_rag.py` để agent duyệt trang liên kết / trang kế tiếp) và **Part 5** (`deterministic_layer` của `kb/graph_build.py` tạo cạnh `LINKS_TO`, `NEXT`).
     - `symbols`: các anchor API (`api.html#Chart_expand` → `Chart.expand`), dùng trong **Part 5** (`deterministic_layer` tạo node `sym:` / `obj:` và cạnh `MENTIONS`, `MEMBER_OF`), từ đó sinh tiếp cạnh `RELATED` ở lớp `derived` và phục vụ seed/mở rộng trong **Part 6** (`GraphRAG`).
     - `prev`: được trích từ nút điều hướng trang trước nhưng không tạo cạnh riêng ở lớp deterministic (chỉ dùng `next`).
3. **Các loại câu hỏi trong `data/questions.json` & dự đoán:**
   - Có 6 loại trên tổng 25 câu: `single_hop` (13), `multi_hop` (4), `cross_component` (3), `aggregation` (2), `unanswerable` (2), `conflict` (1).
   - **Dự đoán:** `flat` RAG (top-6 chunk 1 lượt) sẽ yếu ở `multi_hop` (`q06`, `q17`, `q18`, `q23`), `cross_component` (`q09`, `q10`, `q14`), và đặc biệt là `conflict` (`q11` — chỉ lấy được 1 vế thay vì cả 2 trang mâu thuẫn). Với `aggregation` (`q07`, `q21`), nếu thông tin trải rộng nhiều chunk hoặc bị cắt đoạn, `flat` cũng dễ thiếu ý.

## 1. Khám phá corpus

| Section | Số trang | Section | Số trang |
|---|---:|---|---:|
| `timeline-js` | 24 | `best-practices` | 7 |
| `timeline-react` | 21 | `integrations` | 6 |
| `examples` | 13 | `about` | 5 |
| `features` | 12 | `graph-nexus` | 3 |
| `installing` | 10 | `site` | 1 |
| `basics` | 8 | **Tổng** | **110** |

- **Trang dài nhất / ngắn nhất:** `graph-nexus-timeline-js-api` (41,246 ký tự) / `examples-teammessages` (105 ký tự).
- **Số cặp gần trùng (khác section, shingle 5 từ, Jaccard ≥ 0.5):** **16 cặp**, toàn bộ thuộc `timeline-js` ↔ `timeline-react` (ví dụ `handling-time` 0.98, `time-zones` 0.97, `entities` 0.85, `api` 0.74).
- **Top symbol (số trang xuất hiện):** `Chart.load` (12), `Chart.layout` (10), `Chart.foreground` (8), `Chart.merge` (6), `Chart.expand` (6), `Graph.neighbours` (6), `Chart.options` (6), `Chart.setProperties` (6).

**Nhận xét:** Corpus này gây khó cho *chunk-level* retrieval ở ba điểm chính: (1) **Trùng lặp cao** — 16 cặp trang `timeline-js`/`timeline-react` gần như giống hệt nhau nên dễ chiếm trùng nhiều vị trí trong top-k chunk, đẩy mất các nguồn hữu ích khác; (2) **Độ dài phân hóa mạnh & thông tin rải nhiều trang** — trang API dài tới >41K ký tự dễ bị cắt rời ngữ cảnh, còn các câu hỏi tương tác giữa hai tính năng (như `combos` + `map-mode` hay `self-links` + `centrality`) đòi hỏi đồng thời chunk từ nhiều trang mà một truy vấn BM25 đơn khó kéo đủ; (3) **Mâu thuẫn chéo giữa các trang** — ví dụ `graph-nexus-features-pdf-export` khẳng định PDF export không cần thư viện ngoài, trong khi `graph-nexus-about-security` ghi chú cần PDFKit/SVG-to-PDFKit, khiến truy hồi cục bộ rất dễ chỉ đưa ra một phía.

## 2. Chunking, BM25, flat RAG

Thống kê chunk trên 110 trang: `fixed` tạo **499** chunk (median 1,200 ký tự), `heading` tạo **808** chunk (median 386 ký tự). Đo gold-page recall trong top-6 trên toàn bộ 23 câu có gold: `fixed` đạt **92.0%** (19/23 đủ gold) còn `heading` đạt **93.5%** (20/23 đủ gold). Minh họa 7 câu tiêu biểu:

| Câu hỏi | Gold page | `fixed` top-6 có gold? | `heading` top-6 có gold? |
|---|---|---|---|
| `q01` (WebGL support) | `integrations-webgl` | Có (1/1) | Có (1/1) |
| `q06` (self links + centrality) | `features-self-links`, `features-graph-centrality` | Có (2/2) | Có (2/2) |
| `q09` (combos + map mode) | `basics-map-mode`, `basics-combos` | Thiếu (1/2: thiếu `combos`) | Thiếu (1/2: thiếu `combos`) |
| `q10` (3D view + map mode) | `features-3d-view`, `basics-map-mode` | Thiếu (1/2: thiếu `map-mode`) | Thiếu (1/2: thiếu `map-mode`) |
| `q11` (PDF export conflict) | `features-pdf-export`, `about-security`, `integrations-third-party-libraries` | **Thiếu (2/3: mất `pdf-export`)** | **Có (3/3)** |
| `q18` (deprecation notice) | `about-deprecation-process`, `installing-upgrading` | Thiếu (1/2: thiếu `upgrading`) | Thiếu (1/2: thiếu `upgrading`) |
| `q23` (combos performance) | `about-performance`, `basics-combos`, `basics-layout-basics` | Có (3/3) | Có (3/3) |

- **Vai trò của breadcrumb:** Mỗi chunk mang sẵn đường dẫn tiêu đề (ví dụ `PDF Export > Dependencies`), giữ được chủ thể của đoạn văn ngay cả khi phần thân rất ngắn (`"None. The PDF writer is built into Nexus..."`). Nhờ đó ở `q11`, `heading` tìm được chunk `PDF Export > Dependencies` (trong khi `fixed` gộp nhiều mục dài 1,200 ký tự bị phạt độ dài BM25 và đánh rơi hẳn trang `pdf-export`, dẫn đến bỏ sót một vế mâu thuẫn).
- **Vai trò của tokenizer tách `camelCase` và tên có dấu chấm:** Tài liệu SDK chứa nhiều định danh kiểu `GraphNexus.webGLSupport()` hay `selfLinks`. Việc tách thành cả chuỗi đầy đủ lẫn từng thành phần (`graphnexus`, `web`, `gl`, `support`, `self`, `links`) giúp BM25 vừa thưởng điểm cao khi câu hỏi gọi đúng tên API, vừa vẫn khớp được khi người dùng diễn đạt bằng ngôn ngữ tự nhiên (như `"WebGL support"` hoặc `"self links"`).

## 3. Agentic loop

| Câu | Số bước | Chuỗi hành động | Dừng vì |
|---|---|---|---|
| `q01` (dừng ngay bước 1) | 1 | `answer()` | Đủ ngữ cảnh (`sufficient=True`) ngay sau `tool_search` ban đầu |
| Thử nghiệm liên kết trang (`graph-nexus-about-security` + obfuscation)* | 2 | `open_page(graph-nexus-about-security)[+1]` → `answer()` | Đủ ngữ cảnh (`sufficient=True`) sau khi đọc thêm toàn trang |
| `q24` (unanswerable) | 2 | `search(Nexus commercial license cost developer seat)[+2]` → `search(commercial Nexus license cost per developer seat)[+0]` | Bị kẹt (`added=0`, `sufficient=False`); generator từ chối trả lời |

*\*Ghi chú thực nghiệm với `MODEL_FAST=openai/gpt-4.1-mini`:* Trên trọn bộ 25 câu benchmark, không có câu nào tự gọi `follow_links` (23/25 câu dừng ngay bước 1, chỉ `q24` và `q25` chạy 2 bước `search`). Lý do là BM25 top-4 vốn đã có recall cao nên fast judge dễ "tự tin sớm" (`sufficient=True`) ngay cả khi thiếu vế thứ hai (ví dụ `q11` dừng ở bước 1 chỉ với `third-party-libraries` + `about-security` mà bỏ qua `pdf-export`, hay `q18` bỏ qua chu kỳ phát hành năm ở `installing-upgrading`).

**Chi phí so với `flat` (trung bình trên 25 câu):**
- `flat`: **1.00** lời gọi LLM/câu, **1,000** token vào / **65** token ra, chi phí **\$0.00252/câu**.
- `agentic`: **2.08** lời gọi LLM/câu (**+1.08** lời gọi fast judge/câu), **1,689** token vào (**+68.9%**) / **86** token ra (**+32.3%**), nhưng chi phí chỉ **\$0.00234/câu** (nhẹ hơn `flat` ~7%) vì generator (`MODEL_STRONG`) ở bước đầu chỉ nhận top-4 chunk thay vì top-6, còn các lượt judge thêm chạy trên `MODEL_FAST` rẻ hơn 5×. Tuy nhiên với câu unanswerable như `q24`, `agentic` tốn 3 lời gọi và 2,989 token vào (\$0.00282 vs \$0.00188 của `flat`).

## 4. Compiled wiki

- **Dòng `CONFLICT:` tìm được trong `data/wiki/export.md` (trích nguyên văn từ `data/wiki/_lint.md`):**
  > `CONFLICT: [graph-nexus-features-pdf-export] states PDF export requires no extra dependencies, the PDF writer is built-in; [graph-nexus-integrations-third-party-libraries] says PDFKit and SVG-to-PDFKit are optionally used for PDF export. INTERPRETATION: Export works without third-party dependencies, but can use them for broader features or compatibility.`
- **Kiểm tra lại trên trang gốc:** Mâu thuẫn là **có thật**, thậm chí gay gắt hơn mức wiki tự diễn giải ("optionally"): `graph-nexus-features-pdf-export` ghi *"None. The PDF writer is built into Nexus, so there is nothing extra to install, import or load"*, còn `graph-nexus-integrations-third-party-libraries` ghi *"Two optional features require additional libraries: ... PDF export uses PDFKit and can also use SVG-to-PDFKit"* và `graph-nexus-about-security` ghi *"Using PDF chart export requires importing PDFKit and optionally SVG-to-PDFKit as third-party plugins"*. (Ngoài ra wiki còn phát hiện thêm mâu thuẫn thật ở `versions-upgrading` giữa `about-alpha-beta-features` và `timeline-js-alpha-beta-features` về hỗ trợ tính năng Alpha trên production; tổng 22 trang chủ đề, 16 trang gần trùng bị gộp, 8 dòng lint.)
- **Chi phí index wiki (`out/index_costs.json`):** **132** lời gọi (110 fast + 22 strong), **197,412** token vào / **52,171** token ra, tổng thời gian LLM **597.5s**, chi phí **\$0.4307**.

## 5. Knowledge graph

Tổng đồ thị đầy đủ (110 trang): **1,289 node**, **4,869 cạnh** (`deterministic`: 1,242 · `llm`: 1,174 · `derived`: 2,453). Chi phí build lớp LLM (`out/index_costs.json`): **110** calls, **116,859** token in / **82,544** out, **552.2s**, **\$0.8941**.

| Loại node / quan hệ | Số lượng | Lớp |
|---|---:|---|
| **Nodes:** `Symbol` (266), `Page` (110), `Section` (11), `Object` (11) | 398 | `deterministic` |
| **Nodes:** `Value` (232), `Feature` (186), `Option` (176), `Component` (85), `Method` (80), `Library` (65), `Event` (38), `Mode` (29) | 891 | `llm` |
| **Edges:** `MENTIONS` (434), `LINKS_TO` (347), `MEMBER_OF` (256), `IN_SECTION` (110), `NEXT` (95) | 1,242 | `deterministic` |
| **Edges:** `CONFIGURED_BY` (302), `REQUIRES` (283), `PART_OF` (274), `DEFAULT_IS` (126), `ALTERNATIVE_TO` (88), `INCOMPATIBLE_WITH` (61), `REPLACED_BY` (24), `IGNORES` (16) | 1,174 | `llm` |
| **Edges:** `MENTIONED_IN` (1,481), `RELATED` (972) | 2,453 | `derived` |

- **Tỉ lệ triple bị loại (trên 1,209 triple thô do LLM sinh):** sai ontology / thiếu trường **2.07%** (25), sai evidence **0.83%** (10), giữ lại **97.1%** (1,174).
- **3 triple hữu ích nhất:**
  1. `view3d -[INCOMPATIBLE_WITH]-> map mode` `[graph-nexus-features-3d-view]` — *"Map mode is always 2D: `view3d` is ignored while a map is shown."* (trả lời thẳng `q10`).
  2. `PDF export -[REQUIRES]-> PDFKit` `[graph-nexus-about-security]` — *"Using PDF chart export requires importing PDFKit ... as third-party plugins."* (kết hợp với trang `pdf-export` để lộ mâu thuẫn `q11`).
  3. `map mode -[INCOMPATIBLE_WITH]-> combo().open` `[graph-nexus-basics-map-mode]` — *"Open combos are closed when transitioning..."* (kết nối trực tiếp cho `q09`).
- **1 triple sai lọt qua bộ lọc & lý do lọt:** `extents (Option) -[IGNORES]-> map mode (Mode)` `[graph-nexus-basics-map-mode]` (đảo ngược chủ–vị: thực chất *map mode bỏ qua option `extents`*) và `view3d -[DEFAULT_IS]-> false` `[graph-nexus-features-3d-view]` có trích dẫn lại lấy từ dòng bảng của option **`fog`** (*"`| fog | false | Fade with depth`"*). Cả hai đều lọt qua bộ lọc vì `relation` hợp lệ và chuỗi `evidence` thực sự xuất hiện trên trang (`evidence_ok()` chỉ kiểm tra khớp chuỗi/từ vựng mà không kiểm tra quan hệ ngữ nghĩa hay đúng chiều giữa `head`–`tail` với câu trích dẫn).

## 6. GraphRAG

- **`q11` (mâu thuẫn PDF export) — subgraph so với top-6 của `flat`:**
  - `graph` seed bằng `ent:pdf export`, `ent:nexus`, `ent:party` + 3 trang BM25 (`third-party-libraries`, `about-security`, `basics-architecture`) → mở rộng 2-hop (`HUB_DEGREE=40`) thu được subgraph **185 node / 385 cạnh**. Top-6 trang gắn đoạn văn gồm đủ cả **3/3 gold pages** (`graph-nexus-features-pdf-export`, `graph-nexus-integrations-third-party-libraries`, `graph-nexus-about-security`) cùng `basics-architecture`, `graph-nexus-api`, `using-graph-nexus-with-webpack` (tổng 15 trang xuất hiện trong 40 facts).
  - So với `flat` (top-6 chunk `heading`): cả hai đều chạm đủ 3/3 gold pages trên `q11`, nhưng đáng chú ý là `graph` vẫn nghiêng về vế "cần PDFKit" vì (a) ở bước trích 12 triple trên `pdf-export` không sinh triple cho câu `"Dependencies: None"`, và (b) câu hỏi dùng từ `"third-party library"` (không có từ `"dependencies"`) nên chunk BM25 cao nhất của trang `pdf-export` bị chọn là `PDF Export > Introduction` thay vì `PDF Export > Dependencies`.
- **Thí nghiệm bỏ hub cut-off (`HUB_DEGREE = ∞`):**
  - Subgraph phình to hơn **2.2×–3.2×**: trên `q11` tăng từ **185 node / 385 cạnh → 432 node / 1,244 cạnh**; trên `q10` tăng từ **382 node / 851 cạnh → 822 node / 2,401 cạnh** (chiếm gần 2/3 toàn bộ đồ thị 1,289 node) vì BFS đi xuyên qua các hub bậc cao như `page:graph-nexus-api`, `page:site`, `ent:nexus`.
  - Chất lượng câu trả lời không hề tăng (nhờ bộ lọc `_edge_score` + `MAX_FACTS=40` chặn bớt nhiễu ở đầu ra), nhưng chi phí duyệt đồ thị và lượng cạnh nhiễu đưa vào xếp hạng tăng vọt. Vì vậy `HUB_DEGREE=40` cần thiết để giữ subgraph cục bộ, sạch và nhanh.

## 7. Benchmark

Dán bảng chính từ `out/benchmark.md`:

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|

1. Hệ thống thắng ở từng loại câu, và vì sao (1–2 câu cụ thể làm dẫn chứng): …
2. Recall có giải thích được accuracy không? Trường hợp recall cao mà vẫn sai: …
3. Điểm hoà vốn của wiki / graph (cách tính và kết quả): …
4. Kiểm tra tay 5 câu: đồng ý với judge …/5. Thiên lệch có thể có khi judge cùng model với generator: …

Giới hạn của kết quả (cỡ mẫu, số lần chạy, giá token có thật hay placeholder): …

## 8. Khuyến nghị

> *"Với một bộ tài liệu SDK thật của công ty, tôi sẽ chọn … vì …"*

(3–5 câu, dựa trên số liệu ở mục 7.)

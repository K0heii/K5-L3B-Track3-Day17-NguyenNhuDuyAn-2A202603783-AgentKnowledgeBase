# Báo cáo Lab Day 17 — Agent Knowledge Base

**Họ tên:** Nguyễn Như Duy An · **MSSV:** 2A202603783  
**Provider / model:** `LLM_PROVIDER=openai` (OpenRouter), `MODEL_STRONG=openai/gpt-4.1`, `MODEL_FAST=openai/gpt-4.1-mini`

## 0. Đọc repo (mục 0.1)

1. **Benchmark công bằng & cách cộng token đa luồng:**  
   Tất cả các hệ thống (trừ `closed_book`) đều dùng chung hàm `generate()` trong `kb/flat_rag.py` với cùng system prompt `ANSWER_SYSTEM`, cùng client `chat()`, model `MODEL_STRONG` và `max_tokens=500`. Thứ duy nhất thay đổi là phần `context` đầu vào. Cache `out/cache/llm_cache.jsonl` lưu lại cả latency gốc (`sec`) để phát lại khi cache hit, còn phần gọi LLM-as-judge được `reset_usage()` tách riêng nên không tính nhầm vào chi phí của hệ thống.  
   Khi chạy song song trong `imap()`/`pmap()`, mỗi worker thread giữ một bộ đếm `Usage` riêng bằng `threading.local()`. Xong từng item, khối `finally` lấy `child = reset_usage()` rồi cộng về bộ đếm `parent` của thread chính thông qua `_merge(parent, child)` bên trong `_lock`.

2. **Metadata của trang trong `data/raw/`:**  
   Mỗi trang có 7 trường header: `url`, `title`, `section`, `prev`, `next`, `links`, `symbols` (đọc qua `read_page()` sẽ gắn thêm `slug` và `markdown`).
   - `links`, `next`: dùng ở Part 3 (`tool_follow_links` trong `kb/agentic_rag.py`) và Part 5 (`deterministic_layer` tạo cạnh `LINKS_TO`, `NEXT`).
   - `symbols`: các API anchor (`api.html#Chart_expand` -> `Chart.expand`), dùng ở Part 5 để tạo node `sym:` / `obj:` cùng cạnh `MENTIONS`, `MEMBER_OF`, rồi nối tiếp thành cạnh `RELATED` ở lớp `derived` và dùng làm seed trong Part 6.
   - `prev`: có trong front-matter nhưng lớp đồ thị chỉ lấy cạnh `NEXT`.

3. **Các loại câu hỏi trong `questions.json` & dự đoán:**  
   Bộ 25 câu chia thành 6 nhóm: `single_hop` (13), `multi_hop` (4), `cross_component` (3), `aggregation` (2), `unanswerable` (2), `conflict` (1).  
   Dự đoán ban đầu: `flat` RAG sẽ gặp khó ở `multi_hop` (`q06`, `q17`, `q18`, `q23`), `cross_component` (`q09`, `q10`, `q14`), `conflict` (`q11` vì dễ chỉ lôi ra 1 vế) và phần nào ở `aggregation` (`q07`, `q21`) nếu ý nằm rải ở nhiều chunk.

## 1. Khám phá corpus

| Section | Số trang | Section | Số trang |
|---|---:|---|---:|
| `timeline-js` | 24 | `best-practices` | 7 |
| `timeline-react` | 21 | `integrations` | 6 |
| `examples` | 13 | `about` | 5 |
| `features` | 12 | `graph-nexus` | 3 |
| `installing` | 10 | `site` | 1 |
| `basics` | 8 | Tổng | 110 |

- Trang dài nhất / ngắn nhất: `graph-nexus-timeline-js-api` (41,246 ký tự) / `examples-teammessages` (105 ký tự).
- Số cặp gần trùng (khác section, shingle 5 từ, Jaccard >= 0.5): 16 cặp, toàn bộ là `timeline-js` và `timeline-react` (`handling-time` 0.98, `time-zones` 0.97, `entities` 0.85, `api` 0.74...).
- Top symbol xuất hiện ở nhiều trang nhất: `Chart.load` (12), `Chart.layout` (10), `Chart.foreground` (8), `Chart.merge` (6), `Chart.expand` (6), `Graph.neighbours` (6), `Chart.options` (6), `Chart.setProperties` (6).

**Nhận xét:** Có 3 điểm trong bộ tài liệu này dễ làm chunk-level retrieval bị kém. Thứ nhất là 16 cặp trang `timeline-js`/`timeline-react` gần như giống hệt nhau nên dễ chiếm hết slot trong top-k. Thứ hai là độ dài trang rất chênh lệch (trang API hơn 41K ký tự dễ bị cắt cụt ngữ cảnh), trong khi nhiều câu hỏi đòi hỏi ghép thông tin từ 2–3 trang khác nhau (như `combos` + `map-mode`). Thứ ba là có mâu thuẫn nằm ở hai trang khác hẳn nhau (trang `pdf-export` bảo không cần thư viện ngoài, còn trang `about-security` và `third-party-libraries` lại ghi cần PDFKit), nên tìm 1 lượt theo từ khóa rất dễ sót một vế.

## 2. Chunking, BM25, flat RAG

Chạy trên 110 trang, `fixed` tạo 499 chunk (median 1,200 ký tự) còn `heading` tạo 808 chunk (median 386 ký tự). Tính gold-page recall trong top-6 trên cả 23 câu có gold: `fixed` đạt 92.0% (19/23 đủ hết gold), `heading` đạt 93.5% (20/23 đủ hết gold). Bảng chi tiết 7 câu tiêu biểu:

| Câu hỏi | Gold page | `fixed` top-6 có gold? | `heading` top-6 có gold? |
|---|---|---|---|
| `q01` (WebGL support) | `integrations-webgl` | Có (1/1) | Có (1/1) |
| `q06` (self links + centrality) | `features-self-links`, `features-graph-centrality` | Có (2/2) | Có (2/2) |
| `q09` (combos + map mode) | `basics-map-mode`, `basics-combos` | Thiếu (1/2: thiếu `combos`) | Thiếu (1/2: thiếu `combos`) |
| `q10` (3D view + map mode) | `features-3d-view`, `basics-map-mode` | Thiếu (1/2: thiếu `map-mode`) | Thiếu (1/2: thiếu `map-mode`) |
| `q11` (PDF export conflict) | `features-pdf-export`, `about-security`, `integrations-third-party-libraries` | Thiếu (2/3: mất `pdf-export`) | Có (3/3) |
| `q18` (deprecation notice) | `about-deprecation-process`, `installing-upgrading` | Thiếu (1/2: thiếu `upgrading`) | Thiếu (1/2: thiếu `upgrading`) |
| `q23` (combos performance) | `about-performance`, `basics-combos`, `basics-layout-basics` | Có (3/3) | Có (3/3) |

- **Breadcrumb giúp gì cho BM25:** Gắn tiền tố `Title > H2 > H3` giúp các mục ngắn vẫn còn ngữ cảnh chủ thể. Ví dụ ở `q11`, mục `PDF Export > Dependencies` chỉ có 2 câu ngắn không nhắc lại tên trang; nhờ breadcrumb mà `heading` kéo được trang `pdf-export` vào top-6, còn `fixed` cắt thành khúc 1,200 ký tự dính nhiều mục khác nên bị phạt độ dài BM25 và rớt mất trang này.
- **Tokenizer tách `camelCase` và dấu chấm:** Các tên hàm trong tài liệu như `GraphNexus.webGLSupport()` hay `selfLinks` được tách thành cả cụm gốc lẫn từng từ con (`graphnexus`, `web`, `gl`, `support`, `self`, `links`). Nhờ vậy câu hỏi dùng ngôn ngữ tự nhiên ("WebGL support", "self links") vẫn khớp tốt với tài liệu viết theo tên API.

## 3. Agentic loop

| Câu | Số bước | Chuỗi hành động | Dừng vì |
|---|---|---|---|
| `q01` (dừng bước 1) | 1 | `answer()` | Judge báo `sufficient=True` ngay sau `tool_search` ban đầu |
| Câu thử đọc thêm trang (`graph-nexus-about-security` + obfuscation)* | 2 | `open_page(graph-nexus-about-security)[+1]` -> `answer()` | Đủ ngữ cảnh sau khi mở thêm toàn trang |
| `q24` (unanswerable) | 2 | `search(Nexus commercial license cost developer seat)[+2]` -> `search(commercial Nexus license cost per developer seat)[+0]` | Bị kẹt (`added=0`, `sufficient=False`), generator từ chối trả lời |

*\*Ghi chú:* Khi chạy trên 25 câu benchmark với `gpt-4.1-mini` làm judge, không có câu nào tự gọi `follow_links` (23/25 câu dừng ở bước 1, chỉ `q24` và `q25` lặp sang bước 2). Nguyên nhân là top-4 BM25 vốn đã khá trúng nên model nhỏ dễ chốt `sufficient=True` sớm ngay cả lúc thiếu ý phụ (như `q11` dừng ở bước 1 chỉ với `third-party-libraries` + `about-security`, bỏ qua `pdf-export`, hay `q18` không tìm tiếp chu kỳ phát hành năm ở `installing-upgrading`).

**So sánh chi phí với `flat` (trung bình 25 câu):**  
`flat` tốn 1.00 call, 1,000 token vào / 65 token ra (0.00252 USD/câu). `agentic` tốn 2.08 calls (+1.08), 1,689 token vào (+68.9%) / 86 token ra (+32.3%), nhưng tiền lại chỉ 0.00234 USD/câu (nhẹ hơn `flat` một chút) vì bước đầu `agentic` chỉ nhét top-4 chunk vào `gpt-4.1` thay vì top-6, còn lượt judge chạy trên `gpt-4.1-mini` rẻ hơn 5 lần. Với câu không trả lời được như `q24`, `agentic` vẫn tốn hơn rõ: 3 calls, 2,989 token vào (0.00282 vs 0.00188 USD).

## 4. Compiled wiki

- **Dòng `CONFLICT:` tìm được trong `data/wiki/export.md` (trích từ `data/wiki/_lint.md`):**
  > `CONFLICT: [graph-nexus-features-pdf-export] states PDF export requires no extra dependencies, the PDF writer is built-in; [graph-nexus-integrations-third-party-libraries] says PDFKit and SVG-to-PDFKit are optionally used for PDF export. INTERPRETATION: Export works without third-party dependencies, but can use them for broader features or compatibility.`
- **Kiểm tra trên trang gốc:** Mâu thuẫn là thật, thậm chí mạnh hơn cách wiki tự diễn giải ("optionally"). Trang `graph-nexus-features-pdf-export` viết *"None. The PDF writer is built into Nexus, so there is nothing extra to install, import or load"*, trong khi `graph-nexus-integrations-third-party-libraries` viết *"Two optional features require additional libraries: ... PDF export uses PDFKit and can also use SVG-to-PDFKit"* và `graph-nexus-about-security` viết *"Using PDF chart export requires importing PDFKit and optionally SVG-to-PDFKit as third-party plugins"*. Ngoài ra wiki còn bắt thêm một mâu thuẫn thật ở `versions-upgrading` giữa `about-alpha-beta-features` và `timeline-js-alpha-beta-features` về việc hỗ trợ tính năng Alpha trên production. Tổng kết: 22 trang chủ đề, 16 trang gần trùng bị loại, 8 dòng lint.
- **Chi phí index wiki (`out/index_costs.json`):** 132 calls (110 fast + 22 strong), 197,412 token vào / 52,171 token ra, 597.5s, 0.4307 USD.

## 5. Knowledge graph

Đồ thị đầy đủ 110 trang có 1,289 node và 4,869 cạnh (`deterministic`: 1,242, `llm`: 1,174, `derived`: 2,453). Chi phí build lớp LLM (`out/index_costs.json`): 110 calls, 116,859 token vào / 82,544 token ra, 552.2s, 0.8941 USD.

| Loại node / quan hệ | Số lượng | Lớp |
|---|---:|---|
| Nodes: `Symbol` (266), `Page` (110), `Section` (11), `Object` (11) | 398 | `deterministic` |
| Nodes: `Value` (232), `Feature` (186), `Option` (176), `Component` (85), `Method` (80), `Library` (65), `Event` (38), `Mode` (29) | 891 | `llm` |
| Edges: `MENTIONS` (434), `LINKS_TO` (347), `MEMBER_OF` (256), `IN_SECTION` (110), `NEXT` (95) | 1,242 | `deterministic` |
| Edges: `CONFIGURED_BY` (302), `REQUIRES` (283), `PART_OF` (274), `DEFAULT_IS` (126), `ALTERNATIVE_TO` (88), `INCOMPATIBLE_WITH` (61), `REPLACED_BY` (24), `IGNORES` (16) | 1,174 | `llm` |
| Edges: `MENTIONED_IN` (1,481), `RELATED` (972) | 2,453 | `derived` |

- **Tỉ lệ triple bị lọc (trên 1,209 triple thô LLM trả về):** sai ontology / thiếu trường 2.07% (25), sai evidence 0.83% (10), giữ lại 97.1% (1,174).
- **3 triple hữu ích:**
  1. `view3d -[INCOMPATIBLE_WITH]-> map mode` `[graph-nexus-features-3d-view]` — *"Map mode is always 2D: `view3d` is ignored while a map is shown."* (trả lời thẳng `q10`).
  2. `PDF export -[REQUIRES]-> PDFKit` `[graph-nexus-about-security]` — *"Using PDF chart export requires importing PDFKit ... as third-party plugins."* (phục vụ `q11`).
  3. `map mode -[INCOMPATIBLE_WITH]-> combo().open` `[graph-nexus-basics-map-mode]` — *"Open combos are closed when transitioning..."* (phục vụ `q09`).
- **Triple sai lọt bộ lọc & lý do:** `extents -[IGNORES]-> map mode` `[graph-nexus-basics-map-mode]` bị ngược chiều (đúng ra là map mode bỏ qua `extents`), và `view3d -[DEFAULT_IS]-> false` `[graph-nexus-features-3d-view]` lại trích evidence từ dòng bảng của option `fog` (*"| fog | false | Fade with depth"*). Hai lỗi này lọt lưới vì `relation` hợp lệ và chuỗi trích dẫn có mặt thật trên trang — `evidence_ok()` chỉ kiểm tra khớp chuỗi/từ chứ không kiểm tra ngữ nghĩa hay đúng chiều của triple.

## 6. GraphRAG

- **`q11` (mâu thuẫn PDF export) — subgraph vs top-6 của `flat`:**  
  `graph` seed từ `ent:pdf export`, `ent:nexus`, `ent:party` và 3 trang BM25 (`third-party-libraries`, `about-security`, `basics-architecture`). Mở rộng 2-hop với `HUB_DEGREE=40` ra subgraph 185 node / 385 cạnh. Top-6 trang gắn đoạn văn có đủ 3/3 gold pages (`pdf-export`, `third-party-libraries`, `about-security`) cùng `basics-architecture`, `graph-nexus-api`, `using-graph-nexus-with-webpack` (tổng 15 trang xuất hiện trong 40 facts).  
  Dù cả `graph` và `flat` đều đưa đủ 3 gold pages vào ngữ cảnh, `graph` vẫn chỉ trả lời theo phía PDFKit vì trang `pdf-export` không sinh triple cho mục `Dependencies: None` (bị giới hạn 12 triple/trang), còn khi chọn 1 chunk BM25 tốt nhất cho `pdf-export` thì câu hỏi không có từ `"dependencies"` nên rơi vào chunk `Introduction` thay vì `Dependencies`.
- **Thử bỏ hub cut-off (`HUB_DEGREE = ∞`):**  
  Subgraph phình to hơn 2–3 lần: `q11` tăng từ 185 node / 385 cạnh lên 432 node / 1,244 cạnh; `q10` tăng từ 382 node / 851 cạnh lên 822 node / 2,401 cạnh (gần 2/3 đồ thị) do BFS tràn qua các hub như `page:graph-nexus-api`, `page:site`, `ent:nexus`. Câu trả lời không tốt hơn mà chỉ tăng lượng cạnh nhiễu và thời gian duyệt, nên giữ `HUB_DEGREE=40` là hợp lý.

## 7. Benchmark

Bảng tổng hợp từ `out/benchmark.md` (25 câu, `MODEL_STRONG=openai/gpt-4.1`, `MODEL_FAST=openai/gpt-4.1-mini`, giá OpenRouter `strong 2/8`, `fast 0.4/1.6` USD / 1M token):

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| `closed_book` | 34% | 0% | 1.76 | 1.0 | 52 / 80 | 0.0007 | 0 |
| `flat` | **96%** | 93% | 2.10 | 1.0 | 1000 / 65 | 0.0025 | 0 |
| `agentic` | **96%** | 92% | 3.12 | 2.1 | 1689 / 86 | 0.0023 | 0 |
| `wiki` | 80% | 98% | 1.51 | 1.0 | 2329 / 51 | 0.0051 | 0 |
| `graph` | 90% | 90% | 3.02 | 1.0 | 2560 / 64 | 0.0056 | 0 |
| `hybrid` | 88% | 93% | 3.44 | 1.0 | 2596 / 58 | 0.0057 | 0 |

Chi phí index một lần: `wiki` = 0.4307 USD (132 calls), `graph` = 0.8941 USD (110 calls). Accuracy theo loại câu: `single_hop` (13): `flat`/`agentic` 100%, `graph` 92%, `wiki`/`hybrid` 88%; `multi_hop` (4): 5 hệ RAG đều 100%; `cross_component` (3): `flat`/`agentic` 100%, `graph`/`hybrid` 83%, `wiki` 33%; `aggregation` (2): `flat`/`agentic`/`graph`/`hybrid` 75%, `wiki` 50%; `conflict` (1): cả 6 hệ 50%; `unanswerable` (2): 5 hệ RAG 100%, `closed_book` 0%.

1. **Hệ thống nào thắng ở từng loại câu:**  
   `flat` và `agentic` đứng đầu (96%), thắng ở `single_hop` và `cross_component` (100%) vì trên corpus nhỏ (110 trang), BM25 kết hợp `heading_chunks` và tách `camelCase` đã kéo trúng đoạn văn rất tốt. `agentic` hòa `flat` vì đa số câu dừng ngay bước 1.  
   Riêng ở `q07` (`aggregation`), `wiki` là hệ duy nhất đạt 1.0 (còn `flat`/`agentic`/`graph`/`hybrid` chỉ 0.5 vì sót `betweenness`) nhờ gom sẵn các fact centrality từ hai trang. Ngược lại `wiki` rớt mạnh ở `q09`, `q10`, `q15`, `q21` (0.0) do quá trình tóm tắt làm rơi mất chi tiết cụ thể. Ở `q11` (`conflict`), cả 5 hệ RAG đều dừng ở 0.5 vì hoặc chọn một phía (PDFKit), hoặc làm nhẹ mâu thuẫn (`wiki`).

2. **Recall có giải thích được accuracy không:**  
   Không hoàn toàn. `wiki` có gold-page recall cao nhất (98%) nhưng accuracy thấp nhất nhóm RAG (80%): các trang wiki vẫn trích `[slug]` nguồn nên recall = 1.0, nhưng chi tiết trả lời đã bị cắt khi tóm tắt nên model báo không có thông tin (`q09`, `q15`, `q21`). Ở `q03`, `graph` và `hybrid` cũng đạt recall 1.0 nhưng điểm 0.0 vì `textualize()` chỉ lấy 1 chunk BM25 cho trang `layout-basics` và chọn nhầm mục. Ngược lại ở `q18`, `flat` chỉ có recall 0.5 nhưng vẫn được chấm 1.0.

3. **Điểm hoà vốn của `wiki` và `graph`:**  
   Tính theo công thức `cost_index / (cost_flat - cost_sys)`: `flat` tốn 0.0025 USD/câu (1,000 token vào), còn `wiki` tốn 0.0051 USD/câu (2,329 token vào) và `graph`/`hybrid` tốn 0.0056–0.0057 USD/câu (2,560–2,596 token vào). Do ngữ cảnh của `wiki` và `graph` dài hơn `flat` hơn 2 lần, mỗi câu hỏi không những không tiết kiệm mà còn đắt hơn 0.0026–0.0032 USD. Vì thế chi phí index 0.4307 USD (`wiki`) và 0.8941 USD (`graph`) **không bao giờ hoà vốn** bằng tiết kiệm token lúc truy vấn.

4. **Kiểm tra tay 5 câu của LLM-as-judge & thiên lệch:**  
   Đối chiếu 5 lượt cụ thể: `wiki q11` (judge 0.5, đồng ý), `wiki q07` (judge 1.0, đồng ý), `graph q03` (judge 0.0, đồng ý), `closed_book q19` (judge 1.0, không đồng ý — nên 0.5 vì chỉ đoán chung chung về TypeScript/ESM, không nhắc bản `6.10`, wildcard import hay `graph-nexus.d.ts`), `flat q18` (judge 1.0, không đồng ý — nên 0.5 vì thiếu ý *"major versions released roughly once a year"*). Tỉ lệ đồng ý: **3/5 (60%)**.  
   Dùng chung `gpt-4.1` cho cả generator và judge dễ gây thiên lệch dễ dãi với chính câu trả lời mượt mà do mình viết ra (self-preference / verbosity bias, theo Zheng et al. 2023 và Panickssery et al. 2024).

5. **Bootstrap 95% CI (1,000 lần lấy mẫu lại trên 25 câu, seed=42):**  
   `flat - closed_book`: +62.0pp, CI `[+48.0, +76.0]` (có ý nghĩa); `flat - wiki`: +16.0pp, CI `[+2.0, +34.0]` (có ý nghĩa). Tuy nhiên `flat - graph` (+6.0pp, CI `[0.0, +16.0]`) và `flat - hybrid` (+8.0pp, CI `[0.0, +20.0]`) đều chạm 0, nên với cỡ mẫu n=25 chưa đủ bằng chứng thống kê để kết luận `flat` chắc chắn hơn `graph`/`hybrid` (chênh lệch cần tầm >= 12–16pp mới tách khỏi 0).

**Giới hạn:** Bộ test nhỏ (25 câu, `conflict` chỉ 1 câu, `aggregation` và `unanswerable` mỗi loại 2 câu), chạy 1 lượt duy nhất, judge cùng model với generator, và giá tính theo bảng giá OpenRouter lúc chạy (chưa tính chi phí xây lại index khi tài liệu thay đổi).

## 8. Khuyến nghị

> *"Với một bộ tài liệu SDK thật của công ty (~100–500 trang), tôi sẽ chọn `flat` RAG dùng `heading_chunks` + BM25 tách `camelCase`/API, và chạy thêm bước lint mâu thuẫn kiểu `wiki` trong CI tài liệu thay vì dùng `wiki` hay `graph` để trả lời trực tiếp."*

Từ số liệu ở mục 7, `flat` đạt 96% accuracy, latency 2.10s, tốn 0.0025 USD/câu và không mất chi phí index — vừa hơn `wiki` rõ rệt (+16pp, CI `[+2, +34]`) vừa rẻ hơn `graph`/`hybrid` hơn 2.2 lần mỗi truy vấn mà không phải bỏ trước 0.89 USD build đồ thị. Chỉ nên đầu tư sang `agentic` (chỉnh prompt judge chặt hơn) hoặc `graph` khi tài liệu phình lên hàng nghìn trang nhiều liên kết chéo làm BM25 top-6 giảm recall. Riêng cơ chế biên dịch kiểm lỗi `CONFLICT:` của `wiki` lại rất hữu ích nếu chạy định kỳ cho đội viết docs vì nó phát hiện được mâu thuẫn thật (`pdf-export` và Alpha support).

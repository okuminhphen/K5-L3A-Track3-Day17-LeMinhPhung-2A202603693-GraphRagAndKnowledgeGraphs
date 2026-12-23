# Báo cáo Lab Day 17 — Agent Knowledge Base

**Họ tên:** Lê Minh Phụng · **MSSV:** 2A202603693 · **Provider / model:** `LLM_PROVIDER=openai`, `MODEL_STRONG=gpt-4o`, `MODEL_FAST=gpt-4o-mini`

## 0. Đọc repo (mục 0.1)

1. **Công bằng benchmark & cộng token đa luồng (`kb/llm.py`):** Mọi hệ thống đều dùng chung `llm.chat()`, cùng `MODEL_STRONG` (`gpt-4o`), cùng `generate()` và `ANSWER_SYSTEM` trong `flat_rag.py`; chỉ khác phần `context` đưa vào generator. Khi chạy song song qua `llm.imap()`/`pmap()`, mỗi worker dùng bộ đếm `threading.local()` riêng, rồi trong khối `finally` được khóa bằng `_lock` và gộp qua `_merge(parent, child)` vào bộ đếm `Usage` của luồng gọi. Cache hit vẫn cộng lại `sec` gốc để giữ nguyên độ trễ so sánh.
2. **Metadata của mỗi trang `data/raw/` (`kb/crawl.py`):** Frontmatter gồm `url`, `title`, `section`, `prev`, `next`, `links`, `symbols` (cộng `slug` từ tên tệp và `markdown`). `prev/next` và `links` được dùng cho tool `follow_links` (Part 3) và cạnh `NEXT`/`LINKS_TO` ở lớp deterministic của đồ thị (Part 5); `symbols` tạo node `sym:`/`obj:` và cạnh `MENTIONS`/`MEMBER_OF` (Part 5) rồi sinh `RELATED` ở lớp derived.
3. **Các loại câu hỏi trong `data/questions.json`:** Tổng 25 câu gồm `single_hop` (13), `multi_hop` (4), `cross_component` (3), `aggregation` (2), `unanswerable` (2), `conflict` (1). Dự đoán ban đầu: flat RAG dễ thua ở `conflict` (q11 — cần đối chiếu nhiều trang mâu thuẫn), `multi_hop` (q06, q17, q18, q23 — cần ghép mảnh từ 2–3 trang) và `aggregation` (q07 — cần gom đủ mọi độ đo centrality).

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
- **Số cặp gần trùng (Jaccard ≥ 0.5 khác section):** 16 cặp (chủ yếu giữa `timeline-react-*` và `timeline-js-*`).
- **Top symbol xuất hiện nhiều trang nhất:** `Chart.load` (12), `Chart.layout` (10), `Chart.foreground` (8), `Chart.expand` / `Chart.merge` / `Chart.options` / `Chart.setProperties` / `Graph.neighbours` (6).
- **Nhận xét:** Có 16 cặp trang gần trùng giữa `timeline-js` và `timeline-react` dễ chiếm hết slot top-k của chunk retrieval bằng nội dung lặp. Bên cạnh đó, một số chủ đề bị rải nhiều trang (như `selfLinks` + `centrality`, hay `map-mode` + `3d-view`) và thậm chí mâu thuẫn giữa trang tính năng (`pdf-export`) với trang bảo mật/tích hợp (`security`, `third-party-libraries`), khiến top-k chunk đơn lẻ dễ bỏ sót một phía.

## 2. Chunking, BM25, flat RAG

So sánh `fixed_chunks` vs `heading_chunks` trên toàn bộ 23 câu có gold page (top-6 BM25): **`fixed` = 92.0%** vs **`heading` = 93.5%**.

| Câu hỏi | Loại | Gold pages | `fixed` top-6 | `heading` top-6 |
|---|---|---|---:|---:|
| q01 | single_hop | `graph-nexus-integrations-webgl` | 1/1 | 1/1 |
| q04 | single_hop | `basics-combos`, `basics-layout-basics` | 2/2 | 2/2 |
| q06 | multi_hop | `features-self-links`, `features-graph-centrality` | 2/2 | 2/2 |
| q10 | cross_component | `features-3d-view`, `basics-map-mode` | 1/2 | 1/2 |
| q11 | conflict | `features-pdf-export`, `about-security`, `integrations-third-party-libraries` | 2/3 | **3/3** |
| q17 | multi_hop | `features-aggregate-links`, `about-alpha-beta-features` | 2/2 | 2/2 |
| q18 | multi_hop | `about-deprecation-process`, `installing-upgrading` | 1/2 | 1/2 |
| q23 | multi_hop | `about-performance`, `basics-combos`, `basics-layout-basics` | 3/3 | 3/3 |

- **Vai trò của breadcrumb & tokenizer:** Gắn breadcrumb (`Title > H2 > H3`) vào đầu mỗi chunk giúp đoạn văn con giữ được tên tính năng/trang gốc để BM25 khớp được cả tiêu đề lẫn nội dung (nhờ đó ở q11 `heading` kéo đủ 3/3 gold pages thay vì 2/3). Tokenizer tách dấu chấm và `camelCase` (`GraphNexus.webGLSupport` → `graphnexus`, `web`, `gl`, `support`) giúp truy vấn ngôn ngữ tự nhiên ("check WebGL support") khớp trực tiếp với tên hàm API.

## 3. Agentic loop

| Câu | Số bước | Chuỗi hành động | Dừng vì |
|---|---:|---|---|
| q01 (dừng bước 1) | 1 | `answer()` | `sufficient=True` ngay sau lượt search ban đầu |
| q12 (nhiều bước) | 2 | `search("PDF export fonts and character support for Chinese Arabic")` → `answer()` | `sufficient=True` sau khi bổ sung bằng chứng |
| q07 (aggregation) | 2 | `search("centrality measures that ignore link direction")` → lặp lại cùng query | Bị kẹt (không có chunk mới được thêm) |
| q24 (unanswerable) | 3 | `search("commercial Nexus license cost...")` → `search("...pricing")` → `search("...cost...")` | Bị kẹt (`sufficient=False`), generator từ chối trả lời |

- **Chi phí so với flat:** Trung bình `agentic` gọi **2.24 lời gọi LLM/câu** (hiển thị `2.2` trong bảng: `1.24` lượt judge `fast` + `1.0` lượt generator `strong`; 20 câu = 2, 4 câu = 3, 1 câu = 4; so với 1.0 của `flat`), tổng token vào/ra **1846/89** (so với **1000/62**), độ trễ tăng gần gấp đôi (**2.96s** vs **1.52s**). Tuy nhiên chi phí/câu thực tế của `agentic` (**\$0.0026**) lại thấp hơn `flat` (**\$0.0031**) vì vòng judge dùng `gpt-4o-mini` rất rẻ (\$0.15/1M in) còn `tool_search` khởi đầu với `k=4` thay vì `k=6`.
- **Ghi chú về `follow_links` / `open_page`:** Trong toàn bộ 25 câu, `gpt-4o-mini` **không kích hoạt `follow_links` hay `open_page` lần nào** — model chỉ chọn `search` hoặc `answer` (dẫn tới lặp query ở q07 và q24 rồi dừng do bị kẹt).

## 4. Compiled wiki

- **Dòng `CONFLICT:` tìm được trong `data/wiki/_lint.md` (15 dòng, trích nguyên văn 2 dòng tiêu biểu về PDF):**
  - `export`: `CONFLICT: Nexus does not require additional dependencies for PDF export [graph-nexus] vs PDF export requiring PDFKit and possibly SVG-to-PDFKit [graph-nexus-about-security].`
  - `dependencies-security`: `CONFLICT: PDF export is stated to need no dependency [graph-nexus-best-practices-troubleshooting] vs it requires integrating third-party plugins (PDFKit) [graph-nexus-integrations-third-party-libraries].`
- **Kiểm tra trên trang gốc:** Xác nhận mâu thuẫn có thật, **nhưng phát hiện lỗi gán sai nguồn ở wiki:** hai dòng `_lint.md` trên gán câu *"PDF export needs no dependency"* cho `[graph-nexus]` và `[graph-nexus-best-practices-troubleshooting]`, trong khi kiểm tra file gốc cho thấy **cả hai trang này đều không nhắc dependency của PDF** (do `gpt-4o-mini` chép lại câu ví dụ trong prompt `NOTES_SYSTEM` vào `out/page_notes.json`). Nguồn gốc thật sự đối lập nhau là [graph-nexus-features-pdf-export.md](data/raw/graph-nexus-features-pdf-export.md) mục `## Dependencies` (*"None. The PDF writer is built into Nexus, so there is nothing extra to install, import or load with a script tag."*) vs [graph-nexus-about-security.md](data/raw/graph-nexus-about-security.md) dòng 27 (*"Using PDF chart export requires importing PDFKit and optionally SVG-to-PDFKit as third-party plugins."*), [graph-nexus-integrations-third-party-libraries.md](data/raw/graph-nexus-integrations-third-party-libraries.md) và [graph-nexus-installing-upgrading.md](data/raw/graph-nexus-installing-upgrading.md).
- **Chi phí index wiki (`out/index_costs.json`):** 132 lời gọi (110 fast + 22 strong), **200,060** token vào / **33,422** token ra, 496.6s LLM time, tổng **\$0.3271**.

## 5. Knowledge graph

Tổng đồ thị: **1,182 nodes**, **4,806 edges** (110 lời gọi `gpt-4o`, 116,127 in / 66,003 out, **\$0.9503**).

| Lớp | Loại quan hệ / nhóm node chính | Số lượng cạnh |
|---|---|---:|
| `deterministic` (1,242 cạnh) | `MENTIONS` (434), `LINKS_TO` (347), `MEMBER_OF` (256), `IN_SECTION` (110), `NEXT` (95) | 1,242 |
| `llm` (1,060 cạnh) | `CONFIGURED_BY` (360), `PART_OF` (341), `REQUIRES` (143), `DEFAULT_IS` (109), `INCOMPATIBLE_WITH` (36), `ALTERNATIVE_TO` (34), `IGNORES` (19), `REPLACED_BY` (18) | 1,060 |
| `derived` (2,504 cạnh) | `MENTIONED_IN` (1,372), `RELATED` (1,132) | 2,504 |

*Phân bố node theo loại:* `Symbol` (266), `Feature` (196), `Option` (187), `Value` (130), `Page` (110), `Method` (105), `Component` (67), `Library` (52), `Event` (32), `Mode` (15), `Section` (11), `Object` (11).

- **Tỉ lệ triple bị loại (từ 1,085 triple thô):** sai ontology (`relation` không hợp lệ) **1.4%** (15/1085), sai `evidence` **0.9%** (10/1085), giữ lại **1,060** triple (97.7%).
- **3 triple hữu ích nhất:**
  1. `map mode -[INCOMPATIBLE_WITH]-> 3D view` (`graph-nexus-features-3d-view`, trả lời trực tiếp q10).
  2. `PDF export -[REQUIRES]-> PDFKit` (`graph-nexus-about-security`, nối trực tiếp với mâu thuẫn q11).
  3. `selfLinks -[DEFAULT_IS]-> false` (`graph-nexus-features-self-links`, trả lời trực tiếp q05).
- **1 triple sai lọt qua bộ lọc:** `getEntityPosition -[DEFAULT_IS]-> beta` (`graph-nexus-timeline-js-api`) với `evidence`: *"Gets an object describing the position of an entity."* — Sai vì `beta` là nhãn độ ổn định của API, không phải giá trị mặc định, và chữ `beta` không hề nằm trong `evidence`; vẫn lọt qua vì `evidence_ok()` chỉ kiểm câu trích có xuất hiện trên trang (hoặc trùng ≥ 70% từ) chứ không kiểm ngữ nghĩa quan hệ hay sự khớp của `head`/`tail` với `evidence`. (Tương tự, `selfLinks -[INCOMPATIBLE_WITH]-> Leaflet` ở `graph-nexus-basics-map-mode` cũng lọt qua dù trang gốc không nhắc `selfLinks`, và `fontFamily -[CONFIGURED_BY]-> fontFamily` là self-loop ở `graph-nexus-timeline-js-font-icons`; riêng `fog -[DEFAULT_IS]-> false` ở `graph-nexus-features-3d-view` thì triple đúng theo bảng gốc nhưng `evidence` lại bỏ sót cột `false`.)

## 6. GraphRAG

- **q11 (mâu thuẫn PDF):** Seed khớp `ent:third-party library`, `ent:pdf export`, `ent:export`, `ent:nexus` + 3 trang BM25. Với `HUB_DEGREE=40`, subgraph có **220 nodes / 530 edges**, top-6 trang chọn vào context gồm `about-accessibility`, `timeline-js-api`, `about-security`, `timeline-js-export`, `basics-architecture`, `features-pdf-export` (có 2/3 gold pages, thiếu `third-party-libraries` vì bị các trang chung có nhiều cạnh chiếm hạng). Trong khi đó `flat` top-6 lấy đủ cả **3/3 gold pages** (`third-party-libraries`, `about-security`, `features-pdf-export`).
- **Bỏ hub cut-off (`HUB_DEGREE = ∞`):** Subgraph của q11 phình từ **220 nodes / 530 edges** lên **557 nodes / 2,026 edges** (gần nửa toàn bộ đồ thị), kéo thêm rất nhiều fact nhiễu từ các hub chung như `ent:nexus`, làm loãng xếp hạng fact và tăng nhiễu cho generator.

## 7. Benchmark

Bảng tổng hợp từ [out/benchmark.md](out/benchmark.md) (25 câu · `gpt-4o` generator & judge · giá thực OpenAI: strong \$2.50/\$10, fast \$0.15/\$0.60 per 1M tokens):

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 28% | 0% | 1.94 | 1.0 | 52 / 71 | 0.0008 | 0 |
| **flat** | **94%** | 93% | 1.52 | 1.0 | 1000 / 62 | 0.0031 | 0 |
| agentic | 92% | 92% | 2.96 | 2.2 | 1846 / 89 | 0.0026 | 0 |
| wiki | 62% | 83% | 1.28 | 1.0 | 990 / 39 | 0.0029 | 0 |
| graph | 80% | 72% | 1.60 | 1.0 | 2586 / 54 | 0.0070 | 0 |
| hybrid | 78% | **96%** | 1.67 | 1.0 | 2778 / 60 | 0.0075 | 0 |

| type | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|
| aggregation (n=2) | 25% | 75% | 100% | 50% | 50% | 50% |
| conflict (n=1) | 50% | 50% | 50% | 100% | 50% | 50% |
| cross_component (n=3) | 0% | 100% | 67% | 83% | 67% | 67% |
| multi_hop (n=4) | 25% | 100% | 100% | 50% | 75% | 75% |
| single_hop (n=13) | 38% | 96% | 96% | 54% | 88% | 85% |
| unanswerable (n=2) | 0% | 100% | 100% | 100% | 100% | 100% |

*Chi phí index một lần & điểm từng câu đầy đủ xem tại [out/benchmark.md](out/benchmark.md) và [out/index_costs.json](out/index_costs.json).*

1. **Hệ thống thắng ở từng loại câu:** `flat` và `agentic` gần như ngang nhau ở `single_hop` (96%), `multi_hop` (100%) và `unanswerable` (100%). `agentic` thắng `aggregation` (100% nhờ q07), còn `wiki` thắng tuyệt đối `conflict` (100% ở q11, nơi cả `flat`, `agentic`, `graph`, `hybrid` đều chỉ đạt 0.5 vì chọn 1 phía). `wiki` thua mạnh ở `single_hop` (54%, ví dụ q01, q04, q19, q22) do quá trình tóm tắt mất chi tiết API cụ thể.
2. **Gold-page recall vs accuracy:** Recall không hoàn toàn giải thích accuracy — có nhiều ca **recall = 1.0 nhưng điểm 0.0–0.5**: ở q11, `flat` và `hybrid` đạt recall 100% nhưng vẫn chỉ được 0.5 vì chọn một phía thay vì nêu mâu thuẫn; ở q14 (`agentic`, `hybrid`) và q06 (`hybrid`), recall = 1.0 nhưng ngữ cảnh chứa đoạn khác của trang hoặc quá nhiều fact nhiễu nên generator trả lời *"The documentation does not cover this."* (0.0).
3. **Điểm hòa vốn (break-even):**
   - `wiki`: chi phí index **\$0.3271**. Tính theo số chưa làm tròn từ `bench_results.jsonl` (`\$0.003116 − \$0.002868 = \$0.000248/câu`) cần **~1,321 câu hỏi** để hòa vốn (nếu tính theo số làm tròn trong bảng `0.0031 − 0.0029 = 0.0002` thì ra ~1,636 câu); tuy nhiên accuracy giảm tới 32 điểm %, nên không kinh tế cho QA tổng quát.
   - `graph` / `hybrid`: chi phí index **\$0.9503**, nhưng chi phí mỗi câu hỏi (**\$0.0070** / **\$0.0075**) lại **đắt hơn `flat` (\$0.0031)** do context dài ~2.6× → **không bao giờ hòa vốn** về chi phí trên corpus này.
4. **Kiểm tra tay 5 câu của judge:** So sánh trên `[flat|q02]`, `[flat|q11]`, `[wiki|q11]`, `[agentic|q14]`, `[hybrid|q06]` cho tỉ lệ đồng ý **4/5 (80%)**. Ca bất đồng là `[flat|q02]`: judge chấm 0.5 với lý do *"extra claims about when to switch not covered in docs"*, trong khi các tình huống *"file system"*, *"AMD switchable graphics on Chrome"* và *"virtual machines"* **đều có** trong `graph-nexus-integrations-webgl.md` (dù chính xác hơn thì trang gốc ghi *"You must run Nexus from a web server"* thay vì khuyên gọi `mode("canvas")` khi chạy từ file system; lý do judge nêu vẫn sai sự thật so với tài liệu). Khi dùng cùng `gpt-4o` làm generator và judge, có rủi ro thiên lệch tự ưu tiên văn phong của chính mình (self-preference) hoặc phạt quá chặt khi câu trả lời dài hơn `expected` ngắn gọn.
5. **Ý nghĩa thống kê (Bootstrap 95% CI, 1,000 lần lấy mẫu lại trên 25 câu):**
   - `flat − agentic`: **+2.0%**, 95% CI `[-8.0%, +14.0%]` (chứa 0 → chưa đủ bằng chứng phân biệt).
   - `flat − graph`: **+14.3%**, 95% CI `[+2.0%, +30.0%]` (có ý nghĩa thống kê).
   - `flat − hybrid`: **+16.0%**, 95% CI `[+4.0%, +28.0%]` (có ý nghĩa thống kê).
   - `flat − wiki`: **+32.5%**, 95% CI `[+16.0%, +50.0%]` (có ý nghĩa thống kê).
   - `graph − wiki`: **+18.6%**, 95% CI `[0.0%, +38.0%]` (chạm 0 → sát ngưỡng có ý nghĩa).
- **Giới hạn:** Cỡ mẫu nhỏ (25 câu, riêng `conflict` chỉ có n=1, `aggregation` n=2), chạy 1 lần mỗi hệ thống (cache lại), và judge dùng cùng model `gpt-4o` với generator.

## 8. Khuyến nghị

> *"Với một bộ tài liệu SDK thật của công ty (~100–500 trang), tôi sẽ chọn **flat RAG với heading chunking + BM25 có tokenizer tách API** làm mặc định, và bổ sung **agentic retrieval (judge dùng model fast)** cho các câu hỏi phức tạp nhiều bước."*

Số liệu cho thấy trên tài liệu kỹ thuật giàu tên hàm API, `flat` đạt accuracy cao nhất (**94%**) với độ trễ thấp (**1.52s**), chi phí chỉ **\$0.0031/câu** và **\$0 chi phí index**; `agentic` đạt tương đương (**92%**) nhưng vượt trội ở câu hỏi tổng hợp (`aggregation` 100%). Ngược lại, `graph` (\$0.95 index, 80% acc) và `hybrid` (78% acc, \$0.0075/câu) không bù được chi phí index lẫn token lúc truy vấn do context dài gây nhiễu. Chỉ nên chạy pipeline `compile_wiki` (\$0.33) định kỳ như công cụ **kiểm lỗi tài liệu (documentation lint)** để phát hiện mâu thuẫn giữa các trang (như lỗi PDFKit ở q11) thay vì dùng làm nguồn trả lời trực tiếp.

# Báo cáo Lab Day 17 - Agent Knowledge Base

**Họ tên:** Đào Đức Sơn · **MSSV:** 2A202604105 · **Provider:** DeepSeek (`openai` interface) · **Strong:** `deepseek-v4-pro` · **Fast:** `deepseek-flash`

## 0. Đọc repo

- Sáu hệ thống dùng cùng bộ 25 câu hỏi, generator và judge. `llm.Usage` theo thread; `imap()` gộp usage vào thread cha qua `_merge()` dưới lock. Benchmark loại chi phí judge khỏi chi phí trả lời.
- Metadata gồm `url`, `title`, `section`, `prev`, `next`, `links`, `symbols`, `slug` và `markdown`. `next`/`links` hỗ trợ điều hướng và cạnh đồ thị; `symbols` tạo node API và cạnh MENTIONS; heading và title hỗ trợ retrieval.
- Các loại câu hỏi: single_hop (13), multi_hop (4), cross_component (3), aggregation (2), unanswerable (2), conflict (1). Dự đoán flat gặp khó ở conflict và aggregation; kết quả bên dưới kiểm tra dự đoán này.

## 1. Khám phá corpus

| Section | Số trang |
|---|---:|
| about | 5 |
| basics | 8 |
| best-practices | 7 |
| examples | 13 |
| features | 12 |
| graph-nexus | 3 |
| installing | 10 |
| integrations | 6 |
| site | 1 |
| timeline-js | 24 |
| timeline-react | 21 |
| Tổng | 110 |

Trang dài nhất `graph-nexus-timeline-js-api` (41.246 ký tự), ngắn nhất `examples-teammessages` (105). Wiki phát hiện 16 trang gần trùng. Symbol phổ biến: `Chart.load` (12 trang), `Chart.layout` (10), `Chart.foreground` (8), `Chart.merge`, `Chart.options`, `Chart.setProperties`, `Chart.expand` (6 mỗi symbol). Các trang Timeline JS và React có nội dung lặp; một API có thể được mô tả ở nhiều trang. Các nguồn cũng có thể mâu thuẫn, khiến top-k chunk bỏ sót một phía.

## 2. Chunking, BM25, flat RAG

| Câu | Gold page | Fixed top-6 | Heading top-6 |
|---|---|---|---|
| q01 | integrations-webgl | Có | Có |
| q03 | basics-layout-basics | Có | Có |
| q11 | features-pdf-export; about-security; integrations-third-party-libraries | 2/3 | 3/3 |
| q13 | timeline-js-migration | Có | Có |
| q19 | installing-upgrading | Có | Có |

Breadcrumb bảo toàn ngữ cảnh của các heading ngắn. Tokenizer tách camelCase và tên API chứa dấu chấm, giúp truy vấn tự nhiên như “WebGL support” khớp với `GraphNexus.webGLSupport()`. Phép đo offline tái hiện fixed BM25 trên 110 trang cho recall 6/7 gold page, so với 7/7 của heading trên năm câu chọn.

## 3. Agentic loop

| Câu thử | Số bước | Chuỗi hành động | Kết quả |
|---|---:|---|---|
| WebGL support | 1 | answer | Đủ bằng chứng, 421 context tokens |
| 3D view + map mode | 1 | answer | Trả lời đúng, 518 tokens |
| Timeline integration | 2 | search → answer | Đủ bằng chứng, 1.251 tokens |
| q24 (giá giấy phép) | 3 | search → search → search | Thiếu thông tin, từ chối đúng, 1.142 tokens |
| q11 (PDF export) | 1 | answer | Judge kết thúc sớm, bỏ sót mâu thuẫn |

Các trace thực tế chưa xuất hiện `follow_links`; controller ưu tiên search. q11 cho thấy sufficient=True vẫn có thể bỏ sót nguồn đối lập. Agentic dùng trung bình 2,3 LLM calls so với 1,0 của flat, tăng 1,3 calls/câu. Token vào tăng từ 1.018 lên 2.119, token ra từ 67 lên 109. Latency tăng từ 2,53 s lên 4,32 s, accuracy tăng 2 điểm phần trăm.

## 4. Compiled wiki

Wiki gồm 21 topic, 16 trang gần trùng và 36 dòng conflict. Ví dụ trong `_lint.md`: CONFLICT: PDF export requires importing PDFKit and optionally SVG-to-PDFKit plugins [graph-nexus-about-security] [graph-nexus-integrations-third-party-libraries] vs PDF export in Nexus needs no additional dependencies [graph-nexus] and exporting in PDF format requires no additional dependencies [graph-nexus-timeline-react-export] and the PDF exporter is built into Nexus, requiring no additional installation [graph-nexus-features-pdf-export]. Trang security xác nhận yêu cầu PDFKit và SVG-to-PDFKit tùy chọn; trang PDF export mô tả exporter tích hợp. Wiki đạt điểm 1 ở q11 do trình bày cả hai phía.

Chi phí index ghi nhận: 21 calls, 65.211 token vào, 33.242 token ra, 420,1 giây, $0,2177. Đây là số liệu lượt compile hiện có; page notes từ lượt trước đã được tái sử dụng, nên chưa bao gồm toàn bộ chi phí tagging ban đầu.

## 5. Knowledge graph

979 node, 3.847 cạnh. Node: Symbol 266, Feature 149, Value 117, Option 114, Page 110, Method 73, Library 43, Mode 35, Event 26, Component 24, Section 11, Object 11. Cạnh theo lớp:

| Lớp | Số cạnh | Quan hệ chính |
|---|---:|---|
| Deterministic | 1.401 | MENTIONS 434, MEMBER_OF 415, LINKS_TO 347, IN_SECTION 110, NEXT 95 |
| LLM | 783 | REQUIRES 217, CONFIGURED_BY 181, PART_OF 144, ALTERNATIVE_TO 78, DEFAULT_IS 69, IGNORES 41, INCOMPATIBLE_WITH 32, REPLACED_BY 21 |
| Derived | 1.663 | MENTIONED_IN 1.029, RELATED 634 |

Ba triple hữu ích: `map mode -REQUIRES-> Leaflet`, `PDF export -REQUIRES-> PDFKit` (about-security), `3D view -CONFIGURED_BY-> view3d` (features-3d-view). Một triple đáng nghi là `PDF export -REQUIRES-> SVG-to-PDFKit` vì evidence ghi rõ “optionally”; bộ lọc kiểm tra sự tồn tại của evidence, chưa xác minh ngữ nghĩa quan hệ. Tỉ lệ triple bị loại chưa đo được vì file chỉ lưu triple hợp lệ. Index graph: 110 calls, 114.951 token vào / 55.741 token ra, $0,3725.

## 6. GraphRAG

q11: context graph dùng `features-pdf-export`, `features-chart-export`, `api-signatures`, `basics-architecture`, `about-security`, `installing-importing-graph-nexus` (2/3 gold). Flat có 3/3 gold nhưng cả hai vẫn chọn phía yêu cầu PDFKit và đạt 0,5.

| Hub cut-off | Nodes | Edges | Context tokens | Kết quả |
|---|---:|---:|---:|---|
| 40 (mặc định) | 189 | 446 | 2.394 | Chỉ nêu phía PDFKit |
| 999999 (vô hiệu) | 307 | 872 | 2.394 | Cùng câu trả lời |

Tắt cut-off làm tăng 62,4% node và 95,5% cạnh, nhưng giới hạn số fact và passage khiến context cuối vẫn giống nhau. Cut-off giảm chi phí duyệt đồ thị mà không làm giảm chất lượng câu trả lời trong thử nghiệm này.

## 7. Benchmark

| System | Accuracy | Recall | Latency (s) | Calls | Tokens in/out | Cost/q (USD) | Errors |
|---|---:|---:|---:|---:|---:|---:|---:|
| closed_book | 26% | 0% | 2,99 | 1,0 | 44/82 | 0,0004 | 0 |
| flat | 90% | 93% | 2,53 | 1,0 | 1018/67 | 0,0016 | 0 |
| agentic | 92% | 92% | 4,32 | 2,3 | 2119/109 | 0,0018 | 0 |
| wiki | 60% | 100% | 2,70 | 1,0 | 2110/57 | 0,0030 | 0 |
| graph | 82% | 80% | 2,32 | 1,0 | 2401/65 | 0,0034 | 0 |
| hybrid | 90% | 93% | 2,35 | 1,0 | 2547/68 | 0,0036 | 0 |

- Agentic tốt nhất ở single-hop (92%). Flat, agentic và hybrid đều đạt 100% ở multi-hop và cross-component, 75% ở aggregation. Wiki tốt nhất ở conflict (100%, q11). Tất cả hệ thống có retrieval đạt 100% ở unanswerable. Graph cải thiện q13 (1 so với flat 0,5) nhưng thất bại ở q03 và q14 (0).
- Recall cao không đảm bảo accuracy: wiki có 100% recall nhưng 60% accuracy; flat q11 có 3/3 gold nhưng bỏ qua mâu thuẫn.
- Điểm hòa vốn so với flat: N = chi phí index / (cost_flat − cost_indexed). Wiki, graph và hybrid đều đắt hơn flat mỗi câu, vì vậy không có điểm hòa vốn theo chi phí token đo được.
- Kiểm tra tay 5 kết quả flat: q01 (1), q03 (1), q11 (0,5), q19 (1), q24 (1). Đồng ý judge 4/5. q19 nêu đúng thay đổi UMD/ESM và hai cách sửa theo đáp án gốc, nhưng judge chấm 0 với lý do nhầm rằng câu hỏi không có trong tài liệu. Judge có thể ưu tiên cách diễn đạt của chính model hoặc chấm thiếu nhất quán.
- Giới hạn: chỉ 25 câu, một lượt đo, cùng model sinh và chấm, giá peak trong cấu hình là ước tính (không tính hiệu ứng cache/giá off-peak). Kết quả wiki dùng page notes từ lượt index trước. Agentic hơn flat chỉ 0,5 điểm trên tổng 25 câu, chưa đủ để kết luận chắc chắn. Khoảng bootstrap theo cặp 95% dự kiến khoảng 0–6 điểm phần trăm (hai hệ thống chỉ khác nhau ở q19), bao gồm 0.

## 8. Khuyến nghị

Với tài liệu SDK doanh nghiệp, tôi chọn Flat RAG làm mặc định vì accuracy 90%, recall 93%, latency 2,53 giây và chi phí thấp nhất trong các hệ thống retrieval. Agentic phù hợp khi câu hỏi thiếu bằng chứng, dù tăng 1,3 calls mỗi câu. Wiki hữu ích khi phát hiện mâu thuẫn tài liệu; graph hoặc hybrid phù hợp khi cần truy xuất quan hệ rõ ràng, nhưng cần đánh giá thêm trên tập câu hỏi lớn hơn.

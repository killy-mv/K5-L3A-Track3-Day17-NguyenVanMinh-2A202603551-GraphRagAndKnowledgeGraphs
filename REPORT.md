# Báo cáo Lab Day 17 — Agent Knowledge Base

**Họ tên:** Nguyễn Văn Minh · **MSSV:** 2A202603551 · **Provider / model:** `LLM_PROVIDER=openai` (Gemini), CP7 generator/controller/judge: `gemini-3.5-flash-lite` (override khi chạy; cấu hình mặc định strong: `gemini-3.6-flash`)

## 0. Đọc repo

Benchmark dùng chung llm.chat, model, output budget và câu hỏi; Usage theo thread, imap gộp dưới khóa, cache giữ token/latency gốc. Metadata url/title/section/prev/next/links/symbols hỗ trợ follow_links và các cạnh NEXT, LINKS_TO, IN_SECTION, MENTIONS, MEMBER_OF. 25 câu: single-hop 13, multi-hop 4, cross-component 3, aggregation 2, conflict 1, unanswerable 2. Giả thuyết: Flat bất lợi khi bằng chứng phân tán hoặc mâu thuẫn.

## 1. Corpus

110 trang, 11 section: about 5, basics 8, best-practices 7, examples 13, features 12, graph-nexus 3, installing 10, integrations 6, site 1, timeline-js 24, timeline-react 21. Dài nhất timeline-js-api (41.246 ký tự), ngắn nhất examples-teammessages (105). Top symbol theo số trang: Chart.load 12, Chart.layout 10, Chart.foreground 8, Chart.options/Graph.neighbours/Chart.expand/Chart.setProperties/Chart.merge 6. Jaccard shingle 5, ngưỡng 0,5, khác section: 16 cặp gần trùng JS/React (32 trang); handling-time 97,84%, time-zones 96,71%. Trùng lặp chiếm top-k, dễ nhầm framework; symbol lặp và trang dài làm bằng chứng phân tán.

## 2. Chunking và retrieval

BM25, top-6 trên 23 câu có gold; 499 fixed chunks, 811 heading chunks; Hit@6 cùng 100%, macro recall 92,03% vs 93,48%. Embedding tắt. Breadcrumb thêm chủ đề; tokenizer tách camelCase/dotted API. Code fence nguyên vẹn có thể vượt ngưỡng mềm.

| Câu | Fixed (gold) | Heading (gold) |
|---|---:|---:|
| q01 | 1/1 | 1/1 |
| q04 | 2/2 | 2/2 |
| q09 | 1/2 | 1/2 |
| q10 | 1/2 | 1/2 |
| q11 | 2/3 | 3/3 |
| q18 | 1/2 | 1/2 |
| q23 | 3/3 | 3/3 |

## 3. Agentic loop

Trace thực: q01: answer (1 bước, sufficient); navigation_diagnostic: follow_links(graph-nexus-basics-map-mode) → answer (2, sufficient, câu bổ sung ngoài benchmark); q24: search(pricing commercial license cost per developer seat) → search(commercial license price per developer seat) (2, stuck, từ chối đúng). Trên 6 câu ghép cặp: Agentic 13 calls, 10.505/331 token in/out; Flat 6 calls, 6.311/128. Judge có thể dừng sớm ở q11. Output bị cắt ở thử nghiệm trước; tăng budget chung lên 2048 trước CP7. Log cục bộ out/cp3_traces.json.

## 4. Compiled wiki

110 notes, 22 topics, 16 duplicate mappings, 14 dòng CONFLICT (không phải 14 mâu thuẫn độc lập). export.md ghi writer tích hợp, không dependency [graph-nexus-features-pdf-export] vs PDFKit/SVG-to-PDFKit [graph-nexus-integrations-third-party-libraries]. Kiểm nguồn gốc: about-security yêu cầu import PDFKit; features-pdf-export nói không cần import. Giữ cả hai phía. Index: 133 calls (111 enrich + 22 compile), 190697/43499 token, 1496,2s, $0,3662 theo giá tier. Enrich dùng Lite; 20 topics dùng Gemini 3.6 Flash, troubleshooting và versions-upgrading dùng Lite vì 503. Chi tiết out/index_costs.json.

## 5. Knowledge graph

Không LLM: 398 nodes/1398 edges; đầy đủ: 663/2466. Node: Symbol 266, Page 110, Option 81, Feature 62, Value 35, Method 32, Library 25, Component 19, Section 11, Object 11, Event 7, Mode 4. Cạnh deterministic 1242 (MENTIONS 434, LINKS_TO 347, MEMBER_OF 256, IN_SECTION 110, NEXT 95); derived 867 (MENTIONED_IN 507, RELATED 360); LLM 357 (CONFIGURED_BY 104, PART_OF 102, REQUIRES 75, DEFAULT_IS 41, INCOMPATIBLE_WITH 11, IGNORES 9, ALTERNATIVE_TO 9, REPLACED_BY 6).

358 ứng viên, 357 qua validation, ontology sai 0%, evidence sai 0,28%. Ba triple hữu ích: PDF chart export REQUIRES PDFKit (about-security); map mode INCOMPATIBLE_WITH view3d (features-3d-view); extents DEFAULT_IS view (features-pdf-export). Triple sai lọt: map mode DEFAULT_IS network mode (basics-map-mode), nguồn “Nexus starts in network mode by default.” Chủ thể phải là Nexus/chart mode. Quote có thật không bảo đảm entailment. Index Lite: 110 calls, 146334/27512 token, 2288,4s, $0,5678 theo giá strong tier cấu hình, không phải hóa đơn.

## 6. GraphRAG

Seed khớp nhãn dài trước, nguyên từ, thêm top-3 BM25; BFS hai chiều 2 hop, bỏ cạnh cấu trúc, hub degree >40 không mở rộng trừ seed; tối đa 40 facts và 6 passage theo số fact dẫn nguồn, tie-break BM25. Recall gồm nguồn fact và passage.

| q11 | Nodes/edges | Trang tới | Gold context | Token context |
|---|---:|---:|---:|---:|
| Flat | — | 6 | 3/3 | 875 |
| Graph | 181/435 | 65 | 2/3 | 2448 |
| Không cut-off | 259/655 | 93 | 2/3 | 2448 |

Graph tới cả 3 gold nhưng loại features-pdf-export khi chọn context. Flat top-6: integrations-third-party-libraries, about-security, basics-architecture, graph-nexus, features-chart-export, features-pdf-export. Cả Flat/Graph chỉ nêu phía PDFKit; bỏ hub thêm 78 nodes/220 edges/28 trang, context và answer không đổi. q10 Graph đúng: map mode 2D, view3d bị bỏ qua. Log out/cp6_diagnostic.json.

## 7. Benchmark

Đủ 150/150 lượt (6 × 25), không có row lỗi; một lỗi kết nối đã được khôi phục từ checkpoint. Test offline 20/20. Bảng tự sinh từ `out/benchmark.md`:

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 30% | 0% | 21.07 | 1.0 | 41 / 70 | 0.0000 | 0 |
| flat | 94% | 93% | 19.61 | 1.0 | 1051 / 64 | 0.0001 | 0 |
| agentic | 98% | 92% | 45.36 | 2.2 | 1931 / 90 | 0.0002 | 0 |
| wiki | 70% | 87% | 20.43 | 1.0 | 2214 / 50 | 0.0002 | 0 |
| graph | 70% | 82% | 21.15 | 1.0 | 2470 / 41 | 0.0003 | 0 |
| hybrid | 80% | 94% | 21.22 | 1.0 | 2600 / 51 | 0.0003 | 0 |

Accuracy theo loại:

| type | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|
| aggregation (n=2) | 0% | 50% | 100% | 0% | 50% | 50% |
| conflict (n=1) | 0% | 50% | 50% | 100% | 100% | 50% |
| cross_component (n=3) | 50% | 100% | 100% | 50% | 67% | 100% |
| multi_hop (n=4) | 50% | 100% | 100% | 88% | 50% | 75% |
| single_hop (n=13) | 23% | 100% | 100% | 73% | 73% | 81% |
| unanswerable (n=2) | 50% | 100% | 100% | 100% | 100% | 100% |

- Agentic thắng aggregation (q07: truy xuất thêm giúp tìm đủ betweenness, PageRank và eigencentrality; Flat từ chối dù recall 100%). Flat/Agentic cùng đạt 100% single-hop, multi-hop, cross-component; Hybrid cũng đạt 100% cross-component. Wiki nhận ra mâu thuẫn q11 và dẫn cả hai phía. Graph được judge cho 1 ở q11 nhưng thực tế chọn một phía; không coi đây là chiến thắng thực. Tất cả hệ thống có retrieval đạt 100% unanswerable. Closed book chỉ 30%, có nguy cơ bịa API.
- Recall không đủ để giải thích accuracy: Hybrid recall 94% nhưng accuracy 80%; Graph q12 recall 100% nhưng từ chối vì đoạn/fact không cung cấp đủ font và Unicode. Flat q11 lấy đủ 3 trang nhưng chunk PDF chỉ là phần Introduction, thiếu bằng chứng writer tích hợp. Hybrid q18 thêm nguồn giúp từ score 0 lên 1 theo judge (dù vẫn thiếu chi tiết chu kỳ major release).
- Hòa vốn so với Flat: N = C_index / (C_flat − C_system) nếu mẫu số dương. Chi phí/câu chưa làm tròn: Flat $0,000138; Agentic $0,0002392; Wiki $0,000246; Graph $0,0002672; Hybrid $0,0002852. Wiki/Graph/Hybrid đều đắt hơn Flat, do đó không có điểm hòa vốn theo chi phí hỏi, kể cả chưa tính index $0,3662/$0,5678. Giá query dùng placeholder $0,1/$0,5 mỗi triệu token vào/ra, index dùng giá tier tại thời điểm build; không phải hóa đơn. Kết luận không hòa vốn giữ nguyên nếu dùng chung đơn giá cho mọi query.
- Kiểm tra định tính 5 câu (đối chiếu answer/reference, không sửa điểm gốc):

| Câu/system | Judge | Đối chiếu | Lý do |
|---|---:|---:|---|
| q01/flat | 1 | 1 | Đúng webGLSupport() |
| q07/agentic | 1 | 1 | Đủ 3 centrality |
| q11/graph | 1 | 0,5 | Chỉ chọn phía cần PDFKit |
| q12/graph | 0 | 0 | Từ chối dù có đáp án |
| q24/hybrid | 1 | 1 | Từ chối đúng |

Người học đã kiểm tra tay đủ 5 câu, xác nhận các điểm lần lượt 1, 1, 0,5, 0, 1 như bảng trên. Tỷ lệ đồng ý với judge: 4/5 (80%). Judge cùng model có nguy cơ tự ưu tiên, thiên lệch độ dài và bỏ qua thiếu ý; q11/graph là lỗi chấm cụ thể. Giữ score gốc để tái lập; nếu chỉ hiệu chỉnh q11 thì Graph còn 68%, không thay đổi kết luận.

- Bootstrap ghép cặp 25 câu, 1000 mẫu có hoàn lại, seed 17, CI 95% hiệu accuracy so với Flat (điểm %): closed_book −64 [−78,−48]; Agentic +4 [0,+12]; Wiki −24 [−42,−8]; Graph −24 [−42,−8]; Hybrid −14 [−28,−2]. Agentic chưa có bằng chứng vượt Flat ở mức 95% vì CI chứa 0. Nhóm ít câu (conflict chỉ 1), một lần chạy, corpus giả lập; không suy rộng quá mức. Latency gồm thời gian chờ giãn cách API 21s và cache replay, không phải độ trễ production thuần; judge cost loại khỏi query cost. Index sử dụng model hỗn hợp ở wiki và Lite ở graph; không phải thí nghiệm đồng nhất model index.

## 8. Khuyến nghị

Với tài liệu SDK tương tự, chọn Flat RAG mặc định: 94% accuracy, ít token và chỉ một lời gọi/câu. Dùng Agentic khi thiếu bằng chứng hoặc cần aggregation, vì đạt 98% nhưng tốn nhiều lời gọi hơn và CI chưa khẳng định ưu thế. Wiki hữu ích để rà soát mâu thuẫn, chưa đáng làm index riêng chỉ để tiết kiệm chi phí. Graph/Hybrid cần cải thiện chọn passage, entity resolution và kiểm tra entailment trước khi triển khai. Duy trì đánh giá độc lập để phát hiện lỗi judge.

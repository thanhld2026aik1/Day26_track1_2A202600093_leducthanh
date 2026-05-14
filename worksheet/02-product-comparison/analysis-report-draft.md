# Lab 2 Analysis Report Draft — ChatGPT Search vs Perplexity

## Thông tin nhóm

- Ngành: A — Tìm kiếm
- Sản phẩm A: ChatGPT Search
- Sản phẩm B: Perplexity
- Người phụ trách ChatGPT Search: 2A202600093 — Lê Đức Thanh
- Người phụ trách Perplexity: 2A202600022 — Đặng Quang Minh

## Nhiệm vụ thử nghiệm chung

So sánh ChatGPT, Claude, và Gemini cho nhu cầu viết email công việc của sinh viên/thực tập sinh bằng tiếng Việt và tiếng Anh. Hai sản phẩm cùng nhận một prompt, yêu cầu tạo bảng so sánh, nêu điểm mạnh/yếu, dẫn nguồn và đưa ra khuyến nghị cuối cùng.

---

## S1 — Product Moment

| Mục | ChatGPT Search | Perplexity |
|---|---|---|
| Entry point | Giao diện chat chính, có nút "Tra cứu thông tin" | Giao diện search/chat, có tab Answer / Links / Images |
| Bằng chứng | `product-A-1-entry.png`, `product-A-2-input.png` | `product-B-1-entry.jpg`, `product-B-2-input.jpg` |
| Product moment | Người dùng nhập prompt dài và nhận câu trả lời dạng bảng + khuyến nghị | Người dùng nhập prompt dài và nhận answer có citation + tab Links |

## S2 — Workflow Evidence

| Mục | ChatGPT Search | Perplexity |
|---|---|---|
| Trước | Giao diện sạch, dễ nhập prompt | Giao diện thiên về tìm kiếm, có sidebar và tab nguồn |
| Trong | Có quá trình search/suy nghĩ khoảng 47 giây | Sinh answer có citation, nhưng bị popup giới hạn free preview |
| Sau | Bảng so sánh dễ đọc, có khuyến nghị rõ | Có bảng, nguồn rõ, nhưng nhiều citation và popup làm rối |
| Friction chính | Chậm, phải cuộn, vẫn cần kiểm chứng nguồn | Popup che nội dung, citation dày, nguồn có báo/blog tổng hợp |

## S3 — Output & Trust

| Tiêu chí | ChatGPT Search | Perplexity |
|---|---|---|
| Trả lời đúng prompt | Có | Có |
| Có bảng so sánh | Có | Có |
| Có điểm mạnh/yếu | Có | Có |
| Có nguồn | Có citation từ OpenAI, Anthropic, Google | Có citation trong bài và tab Links |
| Độ dễ kiểm chứng | Khá tốt, nhưng nguồn nằm trong citation/panel hoạt động | Rất tốt nhờ tab Links rõ |
| Khuyến nghị cuối | Chọn ChatGPT cho sinh viên/thực tập sinh viết email hằng ngày | Cũng khuyến nghị ChatGPT cho nhu cầu này |

## S4 — Business Signal

| Mục | ChatGPT Search | Perplexity |
|---|---|---|
| Gói dùng khi test | ChatGPT Plus | Free/basic search |
| Pricing evidence | `product-A-5-pricing.png` | `product-B-5-pricing.png` |
| Giới hạn | Chưa thấy giới hạn trong ảnh test | Có popup "Free preview limit reached" |
| Cost-Capability-Speed | Năng lực cao, trả lời có cấu trúc, nhưng mất khoảng 47 giây | Nguồn mạnh, kiểm chứng nhanh, nhưng gói miễn phí gây nhiễu trải nghiệm |

## S5 — Product Judgment

### S5.1 Verdict

| Sản phẩm | Verdict | Lý do |
|---|---|---|
| ChatGPT Search | Strong | Output dễ đọc, hoàn thành đúng yêu cầu, có bảng, có nguồn và khuyến nghị thực tế |
| Perplexity | Strong | Rất phù hợp tác vụ tìm kiếm có dẫn nguồn, tab Links giúp kiểm chứng nhanh |

### S5.6 Niche Down + AI Feature Map

| Sản phẩm | Niche | User Value | User Alignment | Business Value |
|---|---|---|---|---|
| ChatGPT Search | Chat + search cho người dùng muốn tổng hợp và ra quyết định trong một hội thoại | Cao: đọc dễ, khuyến nghị rõ | Cao: hợp với người cần viết email và chỉnh tone | Cao: Plus/Pro/Go tạo pricing ladder |
| Perplexity | AI search có citation và nguồn nổi bật | Cao: kiểm chứng nhanh | Trung bình-cao: hợp với người ưu tiên nguồn hơn văn phong | Cao: Pro/Max bán theo năng lực search nâng cao |

### S5.7 Spark → Loop → System

| Sản phẩm | Giai đoạn | Nhận xét |
|---|---|---|
| ChatGPT Search | System | Search được tích hợp vào ChatGPT, người dùng có thể tiếp tục hội thoại, chỉnh output và dùng cho nhiều workflow khác |
| Perplexity | Loop/System | Rất mạnh ở vòng lặp search → citation → follow-up, nhưng trải nghiệm free bị giới hạn làm giảm độ mượt |

### S5.8 Liên hệ Lab 1 case

Bài học từ Lab 1: sản phẩm AI cần có bằng chứng thật về workflow, chất lượng output và moat; nếu chỉ làm một tính năng ngang bằng horizontal AI thì dễ bị thay thế. Trong Lab 2, Perplexity có niche rõ ở citation và tab Links, còn ChatGPT Search có lợi thế horizontal platform: cùng một giao diện có thể tìm kiếm, viết, chỉnh sửa và tiếp tục hội thoại. Rủi ro disruption lớn hơn nằm ở Perplexity nếu ChatGPT/Gemini tiếp tục cải thiện citation và giao diện nguồn.

## Kết luận ngắn

Với nhiệm vụ tìm kiếm thông tin để chọn công cụ viết email công việc, cả ChatGPT Search và Perplexity đều đạt mức Strong. ChatGPT Search thắng về trải nghiệm đọc và khả năng biến kết quả thành khuyến nghị dễ dùng. Perplexity thắng về khả năng làm nổi bật nguồn và kiểm chứng nhanh. Nếu người dùng là sinh viên/thực tập sinh cần viết email hằng ngày, nhóm chọn ChatGPT Search là lựa chọn thực tế hơn; nếu ưu tiên rà nguồn nhanh, Perplexity là lựa chọn mạnh.


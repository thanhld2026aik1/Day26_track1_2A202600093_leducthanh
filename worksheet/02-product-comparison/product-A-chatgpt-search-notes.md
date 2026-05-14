# Product A Test Notes — ChatGPT Search

## Người phụ trách

- Mã học viên: 2A202600093
- Họ tên: Lê Đức Thanh
- Sản phẩm phụ trách: ChatGPT Search
- URL: <https://chat.openai.com>
- Ngành: A — Tìm kiếm

---

## Prompt thử nghiệm chung

```text
Tôi là sinh viên mới đi thực tập và thường phải viết email công việc bằng tiếng Việt và tiếng Anh, ví dụ: xin lịch họp, phản hồi deadline, nhờ góp ý tài liệu, và viết email follow-up sau buổi họp.

Hãy so sánh ChatGPT, Claude, và Gemini cho nhu cầu viết email công việc của người dùng cá nhân tại thời điểm hiện tại. Vui lòng:

1. Tạo bảng so sánh theo 5 tiêu chí: chất lượng viết, khả năng hiểu ngữ cảnh, hỗ trợ tiếng Việt, độ đáng tin cậy, và giá/gói miễn phí.
2. Nêu điểm mạnh và điểm yếu của từng sản phẩm.
3. Dẫn nguồn cho các thông tin về tính năng hoặc giá nếu có.
4. Đưa ra khuyến nghị cuối cùng: sản phẩm nào phù hợp nhất cho sinh viên/thực tập sinh cần viết email công việc hằng ngày, và vì sao.

Trả lời ngắn gọn, có cấu trúc rõ ràng, ưu tiên thông tin có thể kiểm chứng.
```

---

## Ảnh cần chụp

Lưu vào thư mục `worksheet/02-product-comparison/screenshots/`.

| File | Trạng thái | Nội dung cần chụp |
|---|---|---|
| `product-A-1-entry.png` | Đã có | Giao diện ChatGPT trước khi nhập prompt |
| `product-A-2-input.png` | Đã có | Màn hình sau khi nhập prompt |
| `product-A-3-output.png` | Đã có | Câu trả lời ChatGPT trả về |
| `product-A-4-source.png` | Đã có | Phần nguồn/citation nếu có |
| `product-A-5-pricing.png` | Đã có | Trang giá hoặc thông tin gói đang dùng |
| `product-A-6-limit.png` | Tuỳ chọn | Màn hình giới hạn/quota/paywall nếu gặp |

---

## Ghi chú quan sát sau khi test

### 1. Product Moment

- Entry point của ChatGPT Search: giao diện chat chính của ChatGPT, có ô nhập prompt ở giữa màn hình và nút "Tra cứu thông tin".
- Prompt có nhập được trực tiếp không: có, nhập prompt dài trực tiếp vào ô chat.
- ChatGPT có tự dùng search/citation không: có. Ảnh `product-A-4-source.png` cho thấy ChatGPT mở panel "Hoạt động" và tìm nguồn từ `openai.com`, `help.openai.com`, `support.anthropic.com`, `gemini.google.com`.

### 2. Workflow Evidence

- Trước khi nhập prompt: giao diện đơn giản, có ô chat và các lựa chọn nhanh như "Tạo ảnh", "Viết hoặc chỉnh sửa", "Tra cứu thông tin".
- Trong lúc xử lý: ChatGPT hiển thị quá trình suy nghĩ/tìm kiếm khoảng 47 giây và liệt kê các nguồn đang tra cứu trong panel hoạt động.
- Sau khi có output: kết quả được trình bày bằng bảng so sánh, sau đó có phần điểm mạnh/yếu và khuyến nghị cuối cùng.
- 3 friction areas:
  1. Thời gian xử lý khá lâu, ảnh cho thấy "Thought for 47s".
  2. Một phần câu trả lời dài, cần cuộn để xem hết bảng và kết luận.
  3. Cần tự kiểm tra lại nguồn/citation vì ChatGPT cũng hiển thị cảnh báo "có thể mắc lỗi".

### 3. Output & Trust

- Có bảng so sánh theo 5 tiêu chí không: có. Output có bảng so sánh ChatGPT, Claude, Gemini theo chất lượng viết email, hiểu ngữ cảnh, hỗ trợ tiếng Việt, độ đáng tin cậy, giá/gói miễn phí.
- Có nêu điểm mạnh/yếu từng sản phẩm không: có. Ảnh output cho thấy phần nhận xét từng sản phẩm và phần khuyến nghị theo nhu cầu.
- Có dẫn nguồn không: có. Một số claim có citation dạng nhãn nguồn như OpenAI Help Center, Claude Help Center, Google One.
- Nguồn có click được không: có dấu hiệu click được vì citation hiện dạng chip/nhãn nguồn và panel hoạt động liệt kê domain nguồn.
- Nguồn có khớp với nội dung trả lời không: cần kiểm tra thủ công thêm từng link, nhưng nguồn hiển thị là nguồn chính thức của OpenAI, Anthropic và Google.
- Có khuyến nghị cuối cùng không: có. ChatGPT khuyến nghị chọn ChatGPT cho sinh viên/thực tập sinh cần viết email công việc hằng ngày.

### 4. Business Signal

- Gói đang dùng khi test: tài khoản ChatGPT Plus, theo ảnh giao diện góc trái dưới.
- Có gặp giới hạn/quota/paywall không: chưa thấy trong ảnh đã chụp.
- Thông tin giá có được nêu hoặc dẫn nguồn không: có. Output nhắc Free, Go khoảng $8/tháng, Plus $20/tháng, Pro $200/tháng; ảnh pricing mở trang OpenAI về ChatGPT Go.
- Nhận xét Cost-Capability-Speed: năng lực tổng hợp và trình bày tốt, có search và citation, nhưng tốc độ xử lý mất khoảng 47 giây cho prompt này.

### 5. Product Judgment tạm thời

- Verdict cho ChatGPT Search: Strong
- Lý do 1 câu: ChatGPT Search hoàn thành đúng yêu cầu prompt, có bảng so sánh, có nguồn, có khuyến nghị rõ ràng và phù hợp với nhu cầu viết email công việc của sinh viên/thực tập sinh.
- Điểm mạnh nhất: trả lời có cấu trúc tốt, cân bằng giữa phân tích sản phẩm và khuyến nghị thực tế.
- Điểm yếu nhất: thời gian xử lý tương đối lâu và người dùng vẫn cần tự kiểm chứng nguồn quan trọng.
- Bằng chứng ảnh liên quan: `product-A-1-entry.png`, `product-A-2-input.png`, `product-A-3-output.png`, `product-A-4-source.png`, `product-A-5-pricing.png`.

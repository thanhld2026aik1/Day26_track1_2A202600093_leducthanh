# Product B Test Notes — Perplexity

## Người phụ trách

- Mã học viên: 2A202600022
- Họ tên: Đặng Quang Minh
- Sản phẩm phụ trách: Perplexity
- URL: <https://www.perplexity.ai>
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

## Ảnh đã có

Lưu tại thư mục `worksheet/02-product-comparison/screenshots/`.

| File | Trạng thái | Nội dung |
|---|---|---|
| `product-B-1-entry.jpg` | Đã có | Giao diện Perplexity trước khi nhập prompt |
| `product-B-2-input.jpg` | Đã có | Màn hình sau khi nhập prompt |
| `product-B-3-output.png` | Đã có | Câu trả lời Perplexity trả về |
| `product-B-4-source.png` | Đã có | Tab Links / danh sách nguồn |
| `product-B-5-pricing.png` | Đã có | Trang giá Perplexity Pro / Max |
| `product-B-6-limit.png` | Không bắt buộc | Nếu cần, có thể chụp riêng popup giới hạn; hiện popup đã xuất hiện trong output |

---

## Ghi chú quan sát sau khi test

### 1. Product Moment

- Entry point của Perplexity: giao diện search/chat của Perplexity, có khu vực nhập prompt và tab Answer / Links / Images.
- Prompt có nhập được trực tiếp không: có, Perplexity nhận cùng prompt thử nghiệm chung.
- Perplexity có dùng search/citation không: có. Output có citation ngay trong bài và tab Links liệt kê nguồn.

### 2. Workflow Evidence

- Trước khi nhập prompt: giao diện thiên về tìm kiếm, sidebar có New, Spaces, Artifacts, History.
- Trong lúc xử lý: Perplexity tạo câu trả lời dạng answer có citation, đồng thời gom nguồn vào tab Links.
- Sau khi có output: kết quả gồm tóm tắt trực tiếp, bảng so sánh, điểm mạnh/yếu, nguồn và khuyến nghị cuối cùng.
- 3 friction areas:
  1. Popup "Free preview limit reached. Now using basic search." xuất hiện nhiều lần và che một phần nội dung.
  2. Câu trả lời có nhiều citation nhỏ, nhìn dày và hơi rối khi đọc nhanh.
  3. Một số nguồn là báo/blog tổng hợp, không phải nguồn gốc chính thức.

### 3. Output & Trust

- Có bảng so sánh theo 5 tiêu chí không: có. Output có bảng so sánh ChatGPT, Claude, Gemini theo chất lượng viết, hiểu ngữ cảnh, hỗ trợ tiếng Việt, độ đáng tin cậy và giá/gói.
- Có nêu điểm mạnh/yếu từng sản phẩm không: có. Output có mục điểm mạnh và điểm yếu cho ChatGPT, Claude, Gemini.
- Có dẫn nguồn không: có. Perplexity hiển thị citation trong bài và có tab Links.
- Nguồn có click được không: có. Ảnh `product-B-4-source.png` cho thấy danh sách nguồn dạng link rõ ràng.
- Nguồn có khớp với nội dung trả lời không: nhìn chung phù hợp với chủ đề, nhưng cần lưu ý một số nguồn là bài tổng hợp chứ không phải trang chính thức của sản phẩm.
- Có khuyến nghị cuối cùng không: có. Output khuyến nghị ưu tiên ChatGPT cho sinh viên/thực tập sinh viết email công việc hằng ngày.

### 4. Business Signal

- Gói đang dùng khi test: gói miễn phí hoặc basic search, vì ảnh output hiển thị "Free preview limit reached".
- Có gặp giới hạn/quota/paywall không: có. Popup giới hạn free preview xuất hiện và gợi ý Upgrade.
- Thông tin giá có được nêu hoặc dẫn nguồn không: có. Ảnh pricing cho thấy Perplexity Pro khoảng $17/tháng khi billed annually và Perplexity Max khoảng $167/tháng khi billed annually.
- Nhận xét Cost-Capability-Speed: phù hợp với tác vụ tìm kiếm có nguồn, nhưng giới hạn gói miễn phí ảnh hưởng trải nghiệm và làm màn hình bị che.

### 5. Product Judgment tạm thời

- Verdict cho Perplexity: Strong
- Lý do 1 câu: Perplexity hoàn thành đúng yêu cầu tìm kiếm có dẫn nguồn, có bảng so sánh, có tab Links rõ và dễ kiểm chứng nhanh.
- Điểm mạnh nhất: nguồn nổi bật, tab Links rõ ràng, phù hợp khi cần kiểm tra nhanh nguồn tham khảo.
- Điểm yếu nhất: trải nghiệm đọc bị ảnh hưởng bởi popup giới hạn và nhiều citation nhỏ; một số nguồn không phải nguồn gốc chính thức.
- Bằng chứng ảnh liên quan: `product-B-1-entry.jpg`, `product-B-2-input.jpg`, `product-B-3-output.png`, `product-B-4-source.png`, `product-B-5-pricing.png`.

---

## So sánh nhanh với ChatGPT Search

- Perplexity hơn ChatGPT Search ở phần trình bày nguồn: tab Links rõ ràng, danh sách nguồn tách riêng, dễ rà nhanh.
- Perplexity kém ChatGPT Search ở trải nghiệm đọc: output dày citation và popup giới hạn che nội dung.
- ChatGPT Search trình bày mượt hơn, dễ đọc hơn và ít nhiễu giao diện hơn trong ảnh thử nghiệm.
- Với nhiệm vụ viết email công việc, cả hai đều khuyến nghị ChatGPT là lựa chọn phù hợp nhất cho sinh viên/thực tập sinh.


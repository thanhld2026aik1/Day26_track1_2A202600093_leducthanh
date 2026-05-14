---
artifact: group-members — Danh sách thành viên nhóm Lab 2
bai-tap: 2 — Phân tích sản phẩm AI (nhóm)
phase: Khai báo nhóm
nop-cuoi: Có — bắt buộc (nộp kèm analysis-report.pdf)
---

# Thành viên nhóm Lab 2

Lab 2 làm theo nhóm 2 học viên. Mỗi học viên có 1 repo riêng (`Day26-MãHọcViên`), nhưng nội dung Lab 2 (slide deck + screenshots + research notes) là sản phẩm chung — mỗi học viên copy bản chung về repo cá nhân của mình.

File này khai báo 2 thành viên trong nhóm + phân công thực hiện.

---

## Danh sách thành viên

| # | Mã học viên | Họ tên đầy đủ | Phân công chính |
|---|---|---|---|
| 1 | 2A202600093 | Lê Đức Thanh | Phụ trách thử nghiệm ChatGPT Search |
| 2 | 2A202600022 | Đặng Quang Minh | Phụ trách thử nghiệm Perplexity |

---

## Nhiệm vụ thử nghiệm chung

Cả nhóm dùng cùng một prompt trên ChatGPT Search và Perplexity để đánh giá khả năng tìm kiếm, tổng hợp, dẫn nguồn và hỗ trợ ra quyết định.

Prompt thử nghiệm chung:

"Tôi là sinh viên mới đi thực tập và thường phải viết email công việc bằng tiếng Việt và tiếng Anh, ví dụ: xin lịch họp, phản hồi deadline, nhờ góp ý tài liệu, và viết email follow-up sau buổi họp.

Hãy so sánh ChatGPT, Claude, và Gemini cho nhu cầu viết email công việc của người dùng cá nhân tại thời điểm hiện tại. Vui lòng:

1. Tạo bảng so sánh theo 5 tiêu chí: chất lượng viết, khả năng hiểu ngữ cảnh, hỗ trợ tiếng Việt, độ đáng tin cậy, và giá/gói miễn phí.
2. Nêu điểm mạnh và điểm yếu của từng sản phẩm.
3. Dẫn nguồn cho các thông tin về tính năng hoặc giá nếu có.
4. Đưa ra khuyến nghị cuối cùng: sản phẩm nào phù hợp nhất cho sinh viên/thực tập sinh cần viết email công việc hằng ngày, và vì sao.

Trả lời ngắn gọn, có cấu trúc rõ ràng, ưu tiên thông tin có thể kiểm chứng."

**Ngành chọn**: A — Tìm kiếm

**Sản phẩm A**: ChatGPT Search — <https://chat.openai.com>

**Sản phẩm B**: Perplexity — <https://www.perplexity.ai>

---

## Phân chia screenshot

- Sản phẩm A → 2A202600093 phụ trách chụp
- Sản phẩm B → 2A202600022 phụ trách chụp

---

## Ghi chú

- Mỗi thành viên copy folder `02-product-comparison/` (đã hoàn thiện) vào repo cá nhân của mình.
- Slide deck `analysis-report.pdf` và `analysis-report-link.md` (nếu có) là sản phẩm chung — 2 thành viên cùng tên trong credits của slide deck.
- File `group-members.md` này phải giống nhau ở cả 2 repo cá nhân (cùng nội dung, cùng 2 mã học viên).

---

## Cấu trúc Analysis Report — S5 mở rộng

Slide deck Analysis Report có 5 mục bắt buộc (S1 → S5). Mục S5 (Product Judgment) được mở rộng thành 8 mục con để bám sát 5 chiều phân tích định lượng (user base, tăng trưởng, doanh thu, moat, data flywheel) đã làm ở Lab 1 Phần B.

- **S5.1 Verdict** — mỗi sản phẩm xếp loại Strong / Promising / Weak / At Risk, kèm lý do 1 câu.
- **S5.2 User base + tăng trưởng** — số liệu công khai (MAU, DAU, paid users, growth rate) cho cả 2 sản phẩm + nguồn.
- **S5.3 Doanh thu / pricing power** — mức giá so với value cung cấp; ARR/MRR nếu công khai; pricing strategy (freemium, premium, enterprise).
- **S5.4 Moat phân tích** — đánh giá 5 loại moat (data / network / switching cost / brand / distribution) cho từng sản phẩm; moat nào mạnh, moat nào dễ bị copy.
- **S5.5 Data flywheel + feedback loop** — hành động người dùng nào feed lại model; loop có compounding không; sản phẩm có thu thập feedback systematically.
- **S5.6 Niche Down + AI Feature Map** — sản phẩm có niche rõ không; map User Value / User Alignment / Business Value cho từng sản phẩm.
- **S5.7 Spark → Loop → System** — mỗi sản phẩm đang ở giai đoạn nào; dự báo 12 tháng tới.
- **S5.8 Liên hệ Lab 1 case** — 2 sản phẩm có rủi ro disruption-style tương tự case Lab 1 không; bài học rút từ Lab 1 áp dụng được gì?

Nhóm bắt buộc xong S5.1, S5.6, S5.7, S5.8 (giữ nguyên yêu cầu cốt lõi như bản gốc). S5.2–S5.5 là phần mở rộng cho yêu cầu phân tích sâu — nhóm khá phải hoàn thành đủ; nhóm Đạt có thể chấp nhận ghi "không có nguồn công khai" cho 1-2 số liệu, miễn có ghi rõ.

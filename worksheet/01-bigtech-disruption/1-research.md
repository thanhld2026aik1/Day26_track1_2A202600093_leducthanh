---
artifact: 1 — Tự nghiên cứu case
bai-tap: 1 — Tìm 1 case bị ảnh hưởng bởi big tech AI (cá nhân)
phase: Chọn case + tìm số liệu + nguồn
student: 2A202600093 — Lê Đức Thanh
case: AI Dungeon / Latitude
created_at: 2026-05-14
status: draft v1
---

# 1 — Tự nghiên cứu: AI Dungeon bị Big Tech AI tạo áp lực chiến lược

## Mục tiêu của file

File này dùng cho Lab 1 Day 26. Mục tiêu là chọn một sản phẩm/công ty bị ảnh hưởng nặng sau khi Big Tech AI ra mắt năng lực tương tự, sau đó thu thập số liệu thật làm nền cho bước phân tích `2-analysis.md`.

**Case được chọn:** AI Dungeon / Latitude  
**Ngành:** Game AI / AI-native RPG / Text adventure  
**Big Tech AI tạo áp lực:** ChatGPT / OpenAI general-purpose LLM  
**Góc phân tích chính:** ChatGPT biến năng lực “AI storyteller / Dungeon Master” từ một sản phẩm game chuyên biệt thành một năng lực phổ thông của nền tảng AI lớn.

> Ghi chú trung thực: AI Dungeon không phải case niêm yết như Chegg nên không có báo cáo doanh thu/quý hoặc cổ phiếu để chứng minh sụp đổ tài chính. Vì vậy file này dùng **proxy evidence**: traction trước ChatGPT, quy mô phân phối của ChatGPT, thay đổi kênh Steam, thay đổi sản phẩm sang Voyage, rủi ro phụ thuộc model/provider, và so sánh pricing. Không nên viết rằng “ChatGPT đã giết chết AI Dungeon”; nên viết rằng “ChatGPT tạo áp lực chiến lược nặng và commoditize core capability của AI Dungeon”.

---

## Bước 0 — Chọn case

- **Tên case:** AI Dungeon / Latitude
- **Big tech AI tạo áp lực:** ChatGPT của OpenAI
- **Lý do chọn:**
  1. AI Dungeon là game AI-native, có core value trực tiếp dựa trên LLM: AI kể chuyện, phản hồi hành động người chơi, đóng vai trò storyteller / Dungeon Master.
  2. Trước ChatGPT, AI Dungeon từng có traction mạnh: TechCrunch ghi nhận 1.5 triệu monthly active users vào năm 2021 và Latitude gọi vốn seed 3.3 triệu USD.
  3. Sau ChatGPT, năng lực kể chuyện, nhập vai, tạo nhân vật, tạo quest, mô phỏng Dungeon Master không còn là lợi thế độc quyền của AI Dungeon mà trở thành use case phổ thông của general-purpose LLM.
  4. Case này phù hợp với lĩnh vực Game và cho phép phân tích tốt theo Four Fits, Niche Down, AI Feature Map và Moat.

---

## Phần A — Các nhóm số liệu cần tìm

### Nhóm 1 — Quy mô trước & sau

AI Dungeon không công bố doanh thu hoặc số người dùng hiện tại đầy đủ như công ty niêm yết. Các số liệu khả dụng gồm:

- **Trước ChatGPT:** 1.5 triệu monthly active users năm 2021; Latitude gọi vốn seed 3.3 triệu USD.
- **Sau ChatGPT:** không có số liệu user/revenue public rõ ràng. Dùng proxy: AI Dungeon retired khỏi Steam đầu 2024; Latitude chuyển hướng sang Voyage, một nền tảng AI-powered RPG rộng hơn AI Dungeon.
- **Hiện tại:** AI Dungeon vẫn hoạt động, định vị là “AI-native RPG and text-adventure generator”; không thể kết luận sản phẩm đã chết.

### Nhóm 2 — Mốc thời gian Big Tech AI ra tính năng tương tự

- **ChatGPT ra mắt:** 30/11/2022.
- **Năng lực trùng lặp:** viết truyện, roleplay, mô phỏng nhân vật, tạo nhiệm vụ, phản hồi theo hội thoại, đóng vai trò storyteller / Dungeon Master nếu người dùng prompt đúng.
- **Quy mô phân phối:** OpenAI DevDay 2025 ghi nhận 800M+ weekly ChatGPT users và 4M developers đã build với OpenAI.

### Nhóm 3 — Phản ứng của AI Dungeon / Latitude

- **AI Dungeon vẫn hoạt động** nhưng kênh Steam đã được retired đầu 2024.
- **Latitude ra Voyage năm 2026:** nền tảng AI-driven RPG cho phép người dùng thiết kế thế giới game, setting, region, city, landmark, quest, villain, abilities, leveling, combat challenge.
- **Ý nghĩa:** Latitude đang đi từ “AI storyteller đơn lẻ” sang “AI-powered RPG platform / World Engine” có game mechanics, world state, progression và persistence. Đây là hướng Niche Down đúng hơn để tránh bị ChatGPT generic hấp thụ.

### Nhóm 4 — Đối thủ AI thay thế

- **Đối thủ Big Tech:** ChatGPT — có free tier và Plus $20/month; làm được nhiều tác vụ ngoài storytelling.
- **Đối thủ mô hình rộng:** Claude, Gemini — cũng có khả năng viết truyện, roleplay, tạo thế giới và mô phỏng hội thoại.
- **Đối thủ AI storytelling/game khác:** Hidden Door, NovelAI, các AI RPG/storytelling tools khác. Tuy nhiên trong Lab 1, đối thủ trọng tâm vẫn là ChatGPT vì đây là Big Tech / platform AI có distribution cực lớn.

---

## Phần B — Bảng tổng hợp số liệu

### Bảng số liệu case AI Dungeon / Latitude

| # | Số liệu | Giá trị | Ngày / Thời kỳ | Nguồn (URL) | Đã kiểm chứng? |
|---|---|---:|---|---|---|
| S-01 | AI Dungeon — mô tả sản phẩm | AI-native RPG / text-adventure generator; AI phản hồi input và tạo thế giới phiêu lưu | 2026 | AI Dungeon official: https://aidungeon.com/ ; Google Play: https://play.google.com/store/apps/details?id=com.aidungeon | Có |
| S-02 | Traction trước ChatGPT | 1.5 triệu monthly active users | 02/2021 | TechCrunch: https://techcrunch.com/2021/02/04/latitude-seed-funding/ | Có |
| S-03 | Funding trước ChatGPT | Latitude gọi vốn seed 3.3 triệu USD | 02/2021 | TechCrunch: https://techcrunch.com/2021/02/04/latitude-seed-funding/ | Có |
| S-04 | ChatGPT ra mắt | OpenAI giới thiệu ChatGPT | 30/11/2022 | OpenAI: https://openai.com/index/chatgpt/ | Có |
| S-05 | Quy mô phân phối ChatGPT | 800M+ weekly ChatGPT users; 4M developers built with OpenAI | 10/2025 | OpenAI DevDay 2025: https://openai.com/devday/ | Có |
| S-06 | Giá AI Dungeon | Wanderer: Free; Champion: $14.99/month; Legend: $29.99/month; Mythic: $49.99/month | 2026 | AI Dungeon Help: https://help.aidungeon.com/memberships-benefits | Có |
| S-07 | Giá ChatGPT Plus | $20/month | 2026 | OpenAI Help: https://help.openai.com/en/articles/6950777-what-is-chatgpt-plus | Có |
| S-08 | Channel shift / Steam | AI Dungeon retired khỏi Steam; không còn downloadable cho người chơi mới qua Steam | 03/2024 | Steam News: https://store.steampowered.com/news/app/1519310/view/4139442565112398687 ; AI Dungeon Help: https://help.aidungeon.com/faq/what-happened-to-the-travelers-tier | Có |
| S-09 | Vendor / trust & safety dependency | AI Dungeon từng phải xử lý vấn đề filter/moderation do yêu cầu trust & safety liên quan OpenAI; cho thấy rủi ro phụ thuộc model/provider | 2021 | AI Dungeon Help: https://help.aidungeon.com/faq/openai-and-filters ; Wired: https://www.wired.com/story/ai-fueled-dungeon-game-got-much-darker/ | Có |
| S-10 | Phản ứng chiến lược mới của Latitude | Latitude unveil Voyage — AI-powered RPG platform cho phép tạo world, NPC interaction, mechanics, progression, persistence | 21/04/2026 | TechCrunch: https://techcrunch.com/2026/04/21/voyage-is-an-ai-rpg-platform-for-creating-custom-gaming-worlds-with-ai-generated-npc-interactions/ | Có |
| S-11 | Thời gian từ ChatGPT đến Voyage | Khoảng 41 tháng từ ChatGPT ra mắt đến khi Latitude công bố Voyage | 11/2022 → 04/2026 | Tính từ S-04 và S-10 | Có |
| S-12 | Core overlap | ChatGPT có thể thực hiện cùng job ở mức cơ bản: storyteller, roleplay, Dungeon Master, tạo quest, tạo nhân vật, mô phỏng hội thoại | Sau 11/2022 | OpenAI ChatGPT product page: https://openai.com/index/chatgpt/ ; kiểm chứng bằng field test ở Lab 2 nếu cần | Một phần — cần field test |

---

## Phần C — Kiểm chứng nguồn

### Checklist kiểm chứng

- [x] Mỗi số liệu có URL nguồn cụ thể.
- [x] URL nguồn chính mở được.
- [x] Nội dung URL khớp với số liệu chính: 1.5M MAU, 3.3M USD seed, ChatGPT launch date, 800M+ weekly users, AI Dungeon pricing, ChatGPT Plus pricing, Steam retired, Voyage launch.
- [x] Các số liệu quan trọng đã ưu tiên nguồn gốc hoặc báo lớn: OpenAI, AI Dungeon Help, Steam, TechCrunch, Wired.
- [x] Các điểm chưa có số liệu trực tiếp được đánh dấu là proxy hoặc “cần field test”.

### Độ mạnh của nguồn theo từng nhóm

| Nhóm | Độ mạnh | Nhận xét |
|---|---|---|
| AI Dungeon traction trước ChatGPT | Mạnh | TechCrunch có số 1.5M MAU và 3.3M USD seed. |
| ChatGPT launch và scale | Mạnh | OpenAI official xác nhận ngày ra mắt và 800M+ weekly users tại DevDay 2025. |
| Pricing comparison | Mạnh | AI Dungeon Help và OpenAI Help là nguồn chính thức. |
| Steam retired | Mạnh | Steam News và AI Dungeon Help xác nhận. |
| Tác động tài chính trực tiếp sau ChatGPT | Yếu | Không có báo cáo revenue/user decline public. Cần tránh kết luận quá mức. |
| Voyage như phản ứng chiến lược | Khá mạnh | TechCrunch 2026 mô tả Voyage là AI-powered RPG platform của Latitude. |

### Cảnh báo về cách dùng case

Không nên viết:

> “ChatGPT đã làm AI Dungeon sụp đổ.”

Nên viết:

> “ChatGPT tạo áp lực chiến lược lên AI Dungeon bằng cách biến AI storytelling thành năng lực phổ thông của general-purpose LLM. Điều này làm AI Dungeon phải đào sâu vào game-specific workflow, memory, world state, mechanics và community moat.”

---

## Phần D — Phát hiện ban đầu

- **Phát hiện 1:** AI Dungeon từng có traction rất tốt trước ChatGPT: 1.5M monthly active users và 3.3M USD seed funding vào năm 2021. Điều này chứng minh đây không phải sản phẩm nhỏ vô nghĩa, mà từng có tín hiệu PMF trong AI-native gaming.

- **Phát hiện 2:** ChatGPT ra mắt ngày 30/11/2022 và đến DevDay 2025 đã đạt 800M+ weekly users. Đây là sức ép phân phối cực lớn: người chơi có thể thử roleplay/storytelling ngay trong một nền tảng AI phổ thông mà họ đã dùng cho nhiều việc khác.

- **Phát hiện 3:** Core capability của AI Dungeon — AI kể chuyện tương tác, phản hồi hành động, tạo diễn biến mở — bị ChatGPT commoditize ở mức cơ bản. Vì vậy AI Dungeon không thể chỉ phòng thủ bằng model access hoặc prompt loop.

- **Phát hiện 4:** Việc AI Dungeon retired khỏi Steam đầu 2024 là proxy cho channel shift, nhưng không đủ để kết luận doanh thu hoặc user sụt do ChatGPT. Đây là bằng chứng hỗ trợ, không phải bằng chứng kết luận.

- **Phát hiện 5:** Latitude công bố Voyage năm 2026 cho thấy hướng phản ứng hợp lý: chuyển từ một AI storyteller đơn lẻ sang AI-powered RPG platform có world engine, game mechanics, progression, persistence và NPC memory. Đây là cách đi từ “AI feature” sang “game system”.

- **Phát hiện 6:** Pricing tạo áp lực value-for-money: AI Dungeon Champion là $14.99/month, Legend $29.99/month, Mythic $49.99/month; ChatGPT Plus là $20/month và làm được nhiều tác vụ ngoài storytelling. AI Dungeon phải chứng minh game-specific value đủ mạnh để người dùng trả riêng.

---

## Phần E — Câu hỏi mở cho `2-analysis.md`

- **Câu hỏi 1:** Trước ChatGPT, AI Dungeon dựa trên giả định chiến lược nào: model access, novelty, infinite story, hay community content?

- **Câu hỏi 2:** Kỳ vọng người chơi thay đổi thế nào sau ChatGPT? Họ còn muốn “một app AI storytelling riêng” hay muốn “một AI platform có thể làm luôn Dungeon Master khi cần”?

- **Câu hỏi 3:** Trong Four Fits, fit nào chịu áp lực đầu tiên: Product-Market Fit, Product-Channel Fit, Business Model Fit hay Market Model Fit?

- **Câu hỏi 4:** AI Dungeon cần Niche Down theo hướng nào để không bị ChatGPT hấp thụ: world state memory, game mechanics, RPG system, community scenarios, creator economy, multiplayer, hay licensed worlds?

- **Câu hỏi 5:** Voyage có phải là phản ứng chiến lược đúng của Latitude không? Nó có tạo moat thật không, hay chỉ là một lớp AI wrapper mới có game UI đẹp hơn?

- **Câu hỏi 6:** Bằng chứng nào cần bổ sung ở Lab 2 hoặc field test để chứng minh ChatGPT thật sự thay thế được bao nhiêu phần trải nghiệm AI Dungeon?

---

## Preliminary strategic thesis

AI Dungeon là case phù hợp để phân tích trong lĩnh vực game vì nó cho thấy một rủi ro đặc trưng của AI product: **core capability từng là sản phẩm riêng có thể bị Big Tech AI biến thành một tính năng phổ thông**. Trước ChatGPT, AI Dungeon thắng nhờ trải nghiệm AI storytelling mở, hiếm và mới. Sau ChatGPT, storytelling/roleplay/Dungeon Master trở thành job mà một general-purpose AI có thể thực hiện ở mức đủ tốt cho nhiều người dùng.

Vì vậy, AI Dungeon không nên được phân tích như một sản phẩm đã chết, mà như một sản phẩm bị ép phải nâng cấp từ **AI storyteller app** thành **AI-native RPG system**. Moat tương lai không nằm ở việc “AI viết tiếp câu chuyện”, mà nằm ở world state, memory, game mechanics, progression, persistence, multiplayer, creator economy và community data loop.


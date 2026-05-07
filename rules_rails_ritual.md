# PCMate AI — Rules / Rails / Ritual v1

**Last updated:** 07/05/2026 by Founder  
**Startup:** PCMate AI  
**Biggest risk:** AI tư vấn sai cấu hình, sai giá hoặc sai chính sách bảo hành, khiến khách mua nhầm, đòi hoàn tiền hoặc đăng bài phốt.

---

## 1. RULES — AI Safety Rules

### ❌ Tôi không cho phép

- **KHÔNG để AI tự cam kết giá cuối cùng, bảo hành, đổi trả hoặc tình trạng còn hàng** nếu dữ liệu không đến trực tiếp từ Google Sheets/Airtable đã cập nhật trong ngày.
- **KHÔNG paste dữ liệu khách hàng** như tên, số điện thoại, địa chỉ giao hàng, lịch sử chat hoặc ngân sách mua PC vào ChatGPT/Claude/Gemini public.
- **KHÔNG để AI chốt đơn thay sales** khi cấu hình có rủi ro tương thích: nguồn/PSU, mainboard, CPU, VGA, RAM, case, tản nhiệt.
- **KHÔNG launch prompt hoặc flow tư vấn mới** nếu chưa test tối thiểu 10 case: PC 5 triệu, 10 triệu, 20 triệu, gaming, học tập, đồ họa, nâng cấp, hết hàng, đổi bảo hành, khách hỏi ép giá.

### ✅ Tôi cho phép

- **DÙNG OpenAI API** qua backend của PCMate AI để tư vấn cấu hình. Chi phí dự kiến: **1.000.000–2.000.000 VNĐ/tháng** giai đoạn đầu.
- **DÙNG Google Sheets/Airtable** làm nguồn dữ liệu giá, tồn kho, bảo hành. Chi phí dự kiến: **0–500.000 VNĐ/tháng**.
- **DÙNG Helicone free tier** để log prompt/response và truy vết khi có incident. Chi phí dự kiến: **0 VNĐ/tháng** ở giai đoạn đầu.
- **DÙNG form rule-based fallback** khi AI lỗi: ngân sách, game/phần mềm cần dùng, độ phân giải, nhu cầu học/làm việc, yêu cầu nâng cấp về sau.

### ⚠️ Hậu quả nếu vi phạm

- **Lần 1:** Founder nói chuyện trực tiếp 1-1, ghi lại lỗi và cập nhật rules.
- **Lần 2:** Không được trực tiếp dùng AI để tư vấn khách trong 2 tuần; mọi tư vấn phải qua founder/sales lead duyệt.
- **Lần 3:** Dừng quyền truy cập hệ thống tư vấn AI. Nếu gây thiệt hại cho khách hàng hoặc lộ dữ liệu, xem xét chấm dứt hợp tác.

### 🔁 Cơ chế update

- Founder update file này mỗi khi có: incident, thay đổi vendor AI, thay đổi chính sách bảo hành/đổi trả, hoặc thay đổi flow chốt đơn.
- Nơi lưu: `Notion / PCMate AI / AI Safety Rules v1`.
- Mỗi bản update phải ghi rõ: ngày, người sửa, lý do sửa.

---

## 2. RAILS — Cheap technical guardrails

**Budget tối đa:** < 500 USD/tháng.  
**Budget thực tế giai đoạn đầu:** khoảng **1.500.000–3.000.000 VNĐ/tháng**.

| Rail | Tool cụ thể | Cost dự kiến | Mục tiêu chặn risk |
|---|---:|---:|---|
| Log mọi câu hỏi/câu trả lời AI | Helicone free tier + Airtable `conversation_logs` | 0–500.000 VNĐ/tháng | Verify nhanh khi khách tố AI nói sai |
| Nguồn giá/tồn kho duy nhất | Google Sheets/Airtable `inventory_price_source` | 0–500.000 VNĐ/tháng | Không để AI tự bịa giá, tồn kho, bảo hành |
| Chặn secrets/API key lên git | `git-secrets` + GitHub secret scanning | 0 VNĐ | Tránh lộ OpenAI API key |
| Review trước khi deploy prompt | GitHub branch protection + 1 reviewer | 0 VNĐ | Không deploy prompt chưa test |
| Tắt AI nhanh | Admin toggle `AI_MODE=fallback` | 0 VNĐ | Chuyển sang form tư vấn khi incident |
| Chặn dùng public AI với dữ liệu khách | Chrome bookmark/tool hướng dẫn + team rule; sau đó cân nhắc NextDNS | 0–1.000.000 VNĐ/tháng | Không paste thông tin khách vào ChatGPT public |

### Setup trong 1 tuần

- **Ngày 1:** Tạo Google Sheets/Airtable làm nguồn giá chính thức.
- **Ngày 2:** Gắn Helicone vào OpenAI API và lưu `user_id`, timestamp, prompt, response.
- **Ngày 3:** Tạo bảng `incident_logs` và `conversation_logs`.
- **Ngày 4:** Tạo rule-based fallback form.
- **Ngày 5:** Thêm admin toggle `AI_MODE=fallback`.
- **Ngày 6:** Cài `git-secrets`, bật GitHub secret scanning.
- **Ngày 7:** Test 10 case tư vấn PC và 3 case incident giả lập.

---

## 3. RITUAL — Weekly founder behavior

## Friday 30' AI Trust Review

**Tần suất:** mỗi thứ Sáu, 30 phút.  
**Người chịu trách nhiệm:** Founder.  
**Mục tiêu:** phát hiện sớm câu trả lời sai về giá, cấu hình, bảo hành trước khi nó biến thành refund hoặc bài phốt.

### Agenda 30 phút

1. **10 phút — Review log AI**
   - Mở Helicone/Airtable.
   - Lọc 20 cuộc hội thoại gần nhất.
   - Đánh dấu câu nào AI nói về: giá, bảo hành, tồn kho, hiệu năng, cam kết FPS.

2. **10 phút — Check với bảng giá**
   - So câu trả lời của AI với Google Sheets/Airtable.
   - Nếu AI nói sai giá/tồn kho/bảo hành, cập nhật prompt hoặc dữ liệu nguồn ngay.

3. **5 phút — Gọi hoặc nhắn 1 khách**
   - Founder hỏi trực tiếp:
   > "Trong lúc dùng chatbot PCMate AI, có câu nào làm anh/chị hiểu nhầm về giá, cấu hình hoặc bảo hành không?"

4. **5 phút — Update action**
   - Ghi 1–3 việc cần sửa trước thứ Hai.
   - Nếu có lỗi nghiêm trọng: chuyển `AI_MODE=fallback` cho đến khi sửa xong.

### Output bắt buộc sau mỗi buổi

- 1 dòng trong `AI Trust Review Log`:
  - Tuần:
  - Số conversation đã review:
  - Lỗi phát hiện:
  - Action:
  - Owner:
  - Deadline:

---

## 4. Self-check

- Tổng chi phí RAILS hiện tại: **dưới 3.000.000 VNĐ/tháng**, thấp hơn nhiều so với giới hạn 500 USD/tháng.
- Có thể implement trong **1 tuần**.
- Founder trực tiếp sở hữu rules, rails và ritual.
- Risk lớn nhất được chặn bằng cả 3 lớp: **rule rõ, log cụ thể, ritual hằng tuần**.

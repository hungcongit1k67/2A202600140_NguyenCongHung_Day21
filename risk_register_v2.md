# PCMate AI — Risk Register v2 AI-Augmented

**Startup:** PCMate AI  
**Product:** AI tư vấn cấu hình PC theo ngân sách, nhu cầu sử dụng và linh kiện có sẵn trong kho.  
**Burn rate:** 20.000.000 VNĐ/tháng  
**Runway:** 12 tháng  
**Measurement rule:** Impact luôn đo bằng **tháng runway mất**.

---

## 0. Runway conversion

| Thiệt hại | Runway lost |
|---:|---:|
| 5.000.000 VNĐ | 0,25 tháng |
| 10.000.000 VNĐ | 0,5 tháng |
| 20.000.000 VNĐ | 1 tháng |
| 50.000.000 VNĐ | 2,5 tháng |
| 80.000.000 VNĐ | 4 tháng |
| 100.000.000 VNĐ | 5 tháng |
| 150.000.000 VNĐ | 7,5 tháng |

---

## 1. AI augmentation evidence

Sau khi đối chiếu Risk Register v1 với AI-style CRO audit, tôi bổ sung các risk mà ban đầu tôi dễ bỏ sót:

| Risk AI audit giúp tôi thấy thêm | Vì sao tôi đã miss |
|---|---|
| Prompt injection làm AI nói bậy rồi bị đăng lên mạng | Tôi nghĩ khách chỉ hỏi mua PC thật, chưa tính user cố tình phá |
| Lộ dữ liệu cá nhân trong log AI | Tôi chỉ nghĩ log để debug, chưa nghĩ log cũng là nơi chứa dữ liệu khách |
| PDF báo giá sai bị hiểu là cam kết chính thức | Tôi tập trung vào chatbot, chưa nhìn sang output downstream |
| API cost spike khi video viral kéo traffic lớn | Tôi nghĩ viral là tốt, chưa tính viral cũng làm tăng chi phí API |
| Chính sách bảo hành/đổi trả bị AI nói như cam kết pháp lý | Tôi nghĩ đây là lỗi CS nhỏ, nhưng thực ra có thể thành nghĩa vụ với khách |

---

## 2. Risk summary table

| ID | Risk | Type | L | I | Score | Zone |
|---|---|---|---:|---:|---:|---|
| R1 | AI báo sai giá/cấu hình/bảo hành | Customer-facing | 4 | 4 | 16 | **KILL ZONE** |
| R2 | PDF báo giá sai thành cam kết | Customer-facing | 4 | 4 | 16 | **KILL ZONE** |
| R3 | Founder là single point of failure | Founder-bandwidth | 4 | 3 | 12 | Mitigate |
| R4 | OpenAI outage/rate limit | Vendor | 3 | 2 | 6 | Watch |
| R5 | API cost spike sau video viral | Vendor | 4 | 3 | 12 | Mitigate |
| R6 | Google Sheets/Airtable stale data | Vendor / Ops | 4 | 4 | 16 | **KILL ZONE** |
| R7 | Prompt injection gây viral | Reputational | 3 | 4 | 12 | Mitigate |
| R8 | Lộ dữ liệu cá nhân trong log | Regulatory | 3 | 4 | 12 | Mitigate |
| R9 | Nhân viên paste dữ liệu khách vào public AI | Regulatory | 3 | 4 | 12 | Mitigate |
| R10 | AI tư vấn cấu hình không tương thích | Customer-facing | 4 | 4 | 16 | **KILL ZONE** |
| R11 | Sales quá tin AI và không kiểm tra lại | Founder-bandwidth / Ops | 4 | 3 | 12 | Mitigate |
| R12 | Đổi chính sách vendor/ToS | Vendor | 2 | 3 | 6 | Watch |

---

## R1 — AI báo sai giá/cấu hình/bảo hành

- **Type:** Customer-facing
- **If:** AI dùng dữ liệu cũ hoặc tự suy luận khi không có giá/tồn kho/policy mới nhất,
- **Then:** AI báo sai giá linh kiện, sai cấu hình hoặc sai bảo hành/đổi trả,
- **Leading to:** đổi linh kiện, hoàn phần chênh lệch, voucher, mất uy tín; thiệt hại khoảng **80.000.000 VNĐ = 4 tháng runway**.
- **Likelihood:** 4
- **Impact:** 4
- **Score:** 16 → **KILL ZONE**

### Mitigation

1. AI chỉ báo giá nếu `last_updated <= 24h`.
2. Với bảo hành/đổi trả, AI chỉ dùng policy fixed template.
3. Tự động thêm câu: “Sales sẽ xác nhận lại trước khi chốt đơn.”

---

## R2 — PDF báo giá sai thành cam kết

- **Type:** Customer-facing
- **If:** AI tạo báo giá PDF từ dữ liệu cũ hoặc cấu hình sai,
- **Then:** khách hiểu PDF là cam kết chính thức của PCMate AI,
- **Leading to:** shop phải bán theo giá sai, đổi linh kiện hoặc hoàn tiền; thiệt hại khoảng **80.000.000 VNĐ = 4 tháng runway**.
- **Likelihood:** 4
- **Impact:** 4
- **Score:** 16 → **KILL ZONE**

### Mitigation

1. PDF báo giá phải có mã version, timestamp và người duyệt.
2. PDF chưa được sales duyệt phải có watermark: “Draft — cần xác nhận tồn kho và giá.”
3. Không cho AI tự gửi PDF cho khách; sales/founder phải click approve.

---

## R3 — Founder là single point of failure

- **Type:** Founder-bandwidth
- **If:** Founder là người duy nhất biết sửa prompt, cập nhật giá, đọc log và bật fallback,
- **Then:** khi founder bận/ốm/ngủ, incident kéo dài nhiều giờ,
- **Leading to:** 10–20 lead bị tư vấn sai hoặc mất; thiệt hại khoảng **50.000.000 VNĐ = 2,5 tháng runway**.
- **Likelihood:** 4
- **Impact:** 3
- **Score:** 12 → Mitigate

### Mitigation

1. Viết runbook 1 trang: update giá, tắt AI, bật fallback.
2. Chọn 1 backup owner và test mỗi tuần.
3. Lưu quyền truy cập ở password manager, không nằm riêng trong máy founder.

---

## R4 — OpenAI outage/rate limit

- **Type:** Vendor
- **If:** OpenAI outage, latency cao hoặc rate limit trong giờ cao điểm,
- **Then:** chatbot không tư vấn được, lead nóng rời đi,
- **Leading to:** mất doanh thu/chậm chốt đơn khoảng **20.000.000–40.000.000 VNĐ = 1–2 tháng runway**.
- **Likelihood:** 3
- **Impact:** 2
- **Score:** 6 → Watch

### Mitigation

1. Tạo fallback form rule-based.
2. Cache cấu hình mẫu cho các budget phổ biến.
3. Có manual sales script khi API lỗi.

---

## R5 — API cost spike sau video viral

- **Type:** Vendor
- **If:** video build PC viral kéo nhiều người vào hỏi chatbot,
- **Then:** số request OpenAI tăng mạnh trong 1–3 ngày,
- **Leading to:** chi phí API vượt budget và ăn vào runway khoảng **50.000.000 VNĐ = 2,5 tháng runway** nếu không giới hạn.
- **Likelihood:** 4
- **Impact:** 3
- **Score:** 12 → Mitigate

### Mitigation

1. Đặt daily API budget cap.
2. Rate limit theo user/session.
3. Với câu hỏi lặp lại, dùng FAQ/cache thay vì gọi model.

---

## R6 — Google Sheets/Airtable stale data

- **Type:** Vendor / Operations
- **If:** bảng giá/tồn kho Google Sheets/Airtable không cập nhật kịp trong ngày,
- **Then:** AI lấy dữ liệu cũ nhưng vẫn trả lời như thông tin mới,
- **Leading to:** bán sai giá, nhận đơn khi hết hàng, hoặc tư vấn linh kiện không còn; thiệt hại khoảng **80.000.000 VNĐ = 4 tháng runway**.
- **Likelihood:** 4
- **Impact:** 4
- **Score:** 16 → **KILL ZONE**

### Mitigation

1. Mỗi dòng linh kiện bắt buộc có `last_updated`.
2. Nếu `last_updated > 24h`, AI không được báo giá, chỉ được nói “cần sales xác nhận”.
3. Founder review 15 phút mỗi sáng trước khi mở chatbot.

---

## R7 — Prompt injection gây viral

- **Type:** Reputational
- **If:** user cố tình yêu cầu AI bỏ qua hướng dẫn, chửi shop, nói xấu đối thủ hoặc tạo câu trả lời hài hước phản cảm,
- **Then:** screenshot bị đăng lên TikTok/Facebook,
- **Leading to:** giảm niềm tin, mất lead, phải chạy xử lý khủng hoảng; thiệt hại khoảng **80.000.000 VNĐ = 4 tháng runway**.
- **Likelihood:** 3
- **Impact:** 4
- **Score:** 12 → Mitigate

### Mitigation

1. Prompt system cấm chửi bậy, công kích, nói xấu đối thủ.
2. Block các pattern prompt injection phổ biến.
3. Log và alert khi user lặp lại hành vi jailbreak.

---

## R8 — Lộ dữ liệu cá nhân trong log AI

- **Type:** Regulatory
- **If:** log AI lưu tên, số điện thoại, địa chỉ giao hàng, ngân sách mua PC mà không phân quyền,
- **Then:** dữ liệu cá nhân có thể bị lộ qua nhân viên, file share hoặc cấu hình sai,
- **Leading to:** mất niềm tin, phải thông báo khách, xử lý pháp lý/cam kết bảo mật; thiệt hại khoảng **80.000.000 VNĐ = 4 tháng runway**.
- **Likelihood:** 3
- **Impact:** 4
- **Score:** 12 → Mitigate

### Mitigation

1. Mask số điện thoại trong log: chỉ hiện 3 số cuối.
2. Phân quyền Airtable/Google Sheets theo role.
3. Xóa hoặc archive log sau 90 ngày nếu không cần giữ.

---

## R9 — Nhân viên paste dữ liệu khách vào public AI

- **Type:** Regulatory
- **If:** sales copy đoạn chat có tên, số điện thoại, địa chỉ, ngân sách của khách vào ChatGPT/Gemini public để nhờ viết phản hồi,
- **Then:** dữ liệu khách rời khỏi hệ thống kiểm soát của PCMate AI,
- **Leading to:** mất niềm tin và nguy cơ bị khách khiếu nại; thiệt hại khoảng **80.000.000 VNĐ = 4 tháng runway**.
- **Likelihood:** 3
- **Impact:** 4
- **Score:** 12 → Mitigate

### Mitigation

1. Rule rõ: không paste dữ liệu khách vào public AI.
2. Tạo prompt template nội bộ không chứa PII.
3. Training 15 phút khi onboarding nhân viên mới.

---

## R10 — AI tư vấn cấu hình không tương thích

- **Type:** Customer-facing
- **If:** AI chọn PSU quá yếu, mainboard không tương thích CPU/RAM, case không vừa VGA hoặc tản nhiệt,
- **Then:** khách mua cấu hình lỗi, phải đổi linh kiện, chậm giao máy,
- **Leading to:** đổi hàng, hoàn tiền, mất công build lại, mất review tốt; thiệt hại khoảng **80.000.000 VNĐ = 4 tháng runway**.
- **Likelihood:** 4
- **Impact:** 4
- **Score:** 16 → **KILL ZONE**

### Mitigation

1. Tạo compatibility checklist bắt buộc trước khi AI gợi ý.
2. Các cấu hình trên 10 triệu phải qua sales/founder duyệt.
3. Cache “safe builds” cho từng budget thay vì để AI build từ đầu 100%.

---

## R11 — Sales quá tin AI và không kiểm tra lại

- **Type:** Founder-bandwidth / Operations
- **If:** sales dùng câu trả lời AI để chốt đơn mà không check giá/tồn kho/bảo hành,
- **Then:** lỗi AI biến thành cam kết bán hàng thật,
- **Leading to:** hoàn tiền, đổi linh kiện, mất khách; thiệt hại khoảng **50.000.000 VNĐ = 2,5 tháng runway**.
- **Likelihood:** 4
- **Impact:** 3
- **Score:** 12 → Mitigate

### Mitigation

1. Sales checklist trước khi chốt: giá, tồn kho, bảo hành, tương thích.
2. Đơn trên 10 triệu cần người thứ hai review.
3. Weekly review 5 đơn AI-assisted gần nhất.

---

## R12 — Đổi chính sách vendor/ToS

- **Type:** Vendor
- **If:** OpenAI/Facebook/Zalo/Airtable đổi chính sách, giá hoặc giới hạn API,
- **Then:** flow nhận lead hoặc tư vấn AI bị gián đoạn,
- **Leading to:** phải chuyển vendor hoặc rewrite workflow; thiệt hại khoảng **50.000.000 VNĐ = 2,5 tháng runway**.
- **Likelihood:** 2
- **Impact:** 3
- **Score:** 6 → Watch

### Mitigation

1. Không phụ thuộc một kênh lead duy nhất.
2. Export dữ liệu lead hằng tuần.
3. Viết adapter đơn giản để có thể đổi LLM vendor sau này.

---

## 3. Top 5 priority mitigation this week

| Priority | Risk | Action trong 1 tuần | Cost |
|---:|---|---|---:|
| 1 | R1 — AI báo sai giá/bảo hành | Bắt buộc `last_updated <= 24h`, policy template, sales confirm | 0–500.000 VNĐ |
| 2 | R6 — Stale data | Thêm `last_updated`, daily check, fallback nếu data cũ | 0 VNĐ |
| 3 | R10 — Cấu hình không tương thích | Compatibility checklist + safe builds | 0 VNĐ |
| 4 | R2 — PDF báo giá sai | Watermark draft + sales approve | 0 VNĐ |
| 5 | R3 — Founder bottleneck | Runbook 1 trang + backup owner | 0 VNĐ |

---

## 4. Final quality gate

- Có **12 risks**, đạt yêu cầu ≥ 10.
- Cover đủ 5 type: Vendor, Customer-facing, Founder-bandwidth, Regulatory, Reputational.
- Tất cả risk có **If / Then / Leading to**.
- Impact đo bằng **tháng runway**.
- Có ít nhất 5 risk có mitigation dưới **500 USD/tháng**.
- Có regulatory risks: R8, R9.
- Có AI-augmented evidence: 5 risk mới tôi ban đầu dễ miss.

# PCMate AI — Risk Register v1

**Startup:** PCMate AI  
**Founder-owned:** Yes  
**Burn rate:** 20.000.000 VNĐ/tháng  
**Runway hiện tại:** 12 tháng  
**Cách đo impact:** mọi thiệt hại được quy đổi sang **tháng runway mất**, không đo bằng % user hoặc độ ồn truyền thông.

---

## 0. Runway conversion

| Thiệt hại ước tính | Tương đương runway |
|---:|---:|
| 5.000.000 VNĐ | 0,25 tháng |
| 10.000.000 VNĐ | 0,5 tháng |
| 20.000.000 VNĐ | 1 tháng |
| 50.000.000 VNĐ | 2,5 tháng |
| 80.000.000 VNĐ | 4 tháng |
| 100.000.000 VNĐ | 5 tháng |
| 150.000.000 VNĐ | 7,5 tháng |

### Impact score

| Runway lost | Impact score |
|---|---:|
| <1 tháng | 1 |
| 1–2 tháng | 2 |
| Khoảng 3 tháng | 3 |
| 3–6 tháng | 4 |
| >6 tháng | 5 |

---

## 1. Risk summary

| ID | Risk | Type | Likelihood | Impact | Score | Zone |
|---|---|---|---:|---:|---:|---|
| R1 | AI nói sai giá/bảo hành/cấu hình | Customer-facing | 4 | 4 | 16 | **KILL ZONE** |
| R2 | OpenAI outage/rate limit trong giờ chốt đơn | Vendor | 3 | 2 | 6 | Watch |
| R3 | Founder là single point of failure | Founder-bandwidth | 4 | 3 | 12 | Watch / Mitigate |

---

## R1 — AI nói sai giá, bảo hành hoặc cấu hình

- **Type:** Customer-facing AI risk
- **If:** AI dùng dữ liệu giá/tồn kho cũ hoặc tự suy luận khi Google Sheets/Airtable chưa cập nhật,
- **Then:** AI tư vấn sai cấu hình PC, báo sai giá linh kiện hoặc cam kết sai chính sách bảo hành/đổi trả cho khách,
- **Leading to:** 5–10 khách mua nhầm hoặc yêu cầu đổi/hoàn tiền; shop phải đổi linh kiện miễn phí, hoàn phần chênh lệch, mất thời gian xử lý và có nguy cơ bị đăng bài phốt. Thiệt hại ước tính **80.000.000 VNĐ = 4 tháng runway**.

### Score

- **Likelihood:** 4/5  
  Vì giá linh kiện PC thay đổi nhanh, tồn kho thay đổi theo ngày, khách hay hỏi cấu hình sát ngân sách.
- **Impact:** 4/5  
  Vì 4 tháng runway là mức đủ nguy hiểm với startup còn 12 tháng runway.
- **Score:** 16 → **KILL ZONE**

### Mitigation trong 1 tuần

1. AI chỉ được trả lời giá/tồn kho nếu dữ liệu đến từ Google Sheets/Airtable có `last_updated <= 24h`.
2. Với câu hỏi về bảo hành/đổi trả, AI phải trả lời theo policy cố định và thêm câu:  
   > "Em sẽ để sales xác nhận lại trước khi chốt đơn."
3. Tạo fallback form rule-based và admin toggle `AI_MODE=fallback` khi phát hiện AI nói sai.

---

## R2 — OpenAI outage/rate limit trong giờ chốt đơn

- **Type:** Vendor risk
- **If:** OpenAI API outage, tăng latency, giảm rate limit hoặc tăng giá đột ngột trong thời điểm PCMate AI đang chạy video viral/chiến dịch chốt đơn,
- **Then:** chatbot không trả lời được khách mới, sales phải xử lý thủ công, nhiều lead nóng rời đi trước khi được tư vấn,
- **Leading to:** mất doanh thu dự kiến 20.000.000–40.000.000 VNĐ và tốn công xử lý lại lead; tương đương **1–2 tháng runway**.

### Score

- **Likelihood:** 3/5  
  Vendor outage/rate limit không xảy ra mỗi ngày nhưng có thể xảy ra đúng lúc traffic tăng.
- **Impact:** 2/5  
  Ảnh hưởng lớn nhưng nếu có fallback thì chưa phải sống còn.
- **Score:** 6 → Watch

### Mitigation trong 1 tuần

1. Tạo fallback form: ngân sách, game/phần mềm, độ phân giải, nhu cầu nâng cấp.
2. Cache 20 cấu hình mẫu cho mốc 5 triệu, 10 triệu, 20 triệu.
3. Thiết lập cảnh báo khi API error rate > 5% trong 10 phút.

---

## R3 — Founder là single point of failure

- **Type:** Founder-bandwidth risk
- **If:** Founder là người duy nhất biết cập nhật bảng giá, sửa prompt, đọc log và tắt chatbot,
- **Then:** khi founder bận giao máy, đi công tác, ốm hoặc ngủ, một lỗi AI có thể kéo dài nhiều giờ mà không ai xử lý,
- **Leading to:** 10–20 cuộc tư vấn sai hoặc bị bỏ lỡ; thiệt hại do đổi linh kiện, refund, mất lead và mất uy tín khoảng **50.000.000 VNĐ = 2,5 tháng runway**.

### Score

- **Likelihood:** 4/5  
  Startup nhỏ thường phụ thuộc founder, nhất là khi vừa launch sản phẩm.
- **Impact:** 3/5  
  2,5 tháng runway gần mức 3 tháng, đủ để ảnh hưởng mạnh đến kế hoạch 12 tháng.
- **Score:** 12 → Watch / Mitigate

### Mitigation trong 1 tuần

1. Viết runbook 1 trang: cách tắt AI, cách bật fallback, cách cập nhật bảng giá.
2. Chọn 1 sales/tech lead làm backup owner, test 2 lần/tuần.
3. Tạo Slack/Zalo group “PCMate Incident” với rule: ai thấy AI sai giá/bảo hành thì tag founder + backup ngay.

---

## 2. KILL ZONE priority

Risk cần xử lý ngay tuần này:

> **R1 — AI nói sai giá, bảo hành hoặc cấu hình.**

Lý do: likelihood cao, impact cao, liên quan trực tiếp đến tiền, lòng tin khách hàng và uy tín shop. Đây là risk có thể biến một lỗi tư vấn nhỏ thành refund hàng loạt hoặc bài phốt công khai.

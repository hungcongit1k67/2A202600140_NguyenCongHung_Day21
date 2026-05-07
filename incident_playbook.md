# PCMate AI — Founder Always-On-Call Incident Playbook

**Scenario:** 9h30 sáng. Một khách hàng đăng screenshot lên Facebook/TikTok:  
> "AI của PCMate tư vấn sai cấu hình/sai giá/sai bảo hành."  
Bài viết có 200 lượt chia sẻ/bình luận trong 30 phút và bắt đầu có dấu hiệu viral.

**Founder owner:** Founder PCMate AI  
**Nguyên tắc:** 30 phút đầu quyết định narrative. Tôi không tranh cãi. Tôi verify, chặn lan rộng, nói thật và sửa nhanh.

---

## 0–5 phút: VERIFY — Đây có thật là AI của mình không?

### Tôi mở ngay

1. **Helicone dashboard:** `https://app.helicone.ai`
   - Filter theo thời gian screenshot.
   - Tìm `user_id`, `session_id`, prompt, response.
2. **Airtable/Google Sheets `conversation_logs`**
   - Check timestamp, kênh: website/Facebook/Zalo.
   - So response AI với bảng giá/tồn kho/policy đang lưu.
3. **Facebook/Zalo conversation history**
   - Đối chiếu tên khách, thời gian, nội dung chat.

### Kết luận trong 5 phút

- Nếu screenshot là thật: chuyển sang Stop the bleeding.
- Nếu chưa đủ bằng chứng: vẫn tạm thời giảm rủi ro bằng fallback, không công kích khách.
- Nếu là fake/photoshop: lưu bằng chứng, phản hồi ngắn, lịch sự, không kéo dài tranh cãi công khai.

---

## 5–15 phút: STOP THE BLEEDING — Tôi tắt cái gì?

### Default decision: Soft kill

Tôi chuyển ngay:

```text
AI_MODE=fallback
```

Từ chatbot AI sang **form rule-based tư vấn PC**:

- Ngân sách:
- Game/phần mềm cần dùng:
- Độ phân giải màn hình:
- Nhu cầu học/làm việc:
- Có cần nâng cấp về sau không:
- Số điện thoại/Zalo để sales xác nhận:

### Vì sao chọn Soft kill?

- Không tắt toàn bộ kênh bán hàng.
- Khách vẫn để lại lead.
- AI không tiếp tục tạo câu trả lời sai.
- Sales có thể tư vấn thủ công dựa trên form.

### Khi nào dùng option khác?

| Option | Khi dùng |
|---|---|
| Hard kill | AI tiếp tục nói sai hàng loạt hoặc không xác định được nguyên nhân |
| Block 1 user | Chỉ 1 user cố tình prompt injection, các user khác an toàn |
| Tighten prompt | Lỗi nhỏ, nguyên nhân rõ, có thể sửa prompt và test lại trong 15 phút |
| Soft kill | Default khi có public complaint hoặc chưa chắc phạm vi ảnh hưởng |

---

## 15–30 phút: COMMUNICATE — Ai cần biết?

## 1. Nhắn trực tiếp khách bị ảnh hưởng

**Kênh:** Zalo/Facebook DM/email.  
**Voice:** founder personal, dùng “em”, không dùng văn phong corporate.

```text
Chào anh/chị [Tên khách],

Em là Founder của PCMate AI. Em vừa thấy vấn đề trong phần tư vấn AI hôm nay.

Việc xảy ra: AI đã tư vấn sai về [giá/cấu hình/bảo hành] trong đoạn chat của anh/chị. Phần đó là sai và trách nhiệm thuộc về bên em.

Em đang làm gì: Em đã chuyển chatbot sang chế độ tư vấn form để AI không tiếp tục trả lời sai. Em cũng đang review log cuộc trò chuyện và bảng giá/tồn kho liên quan.

Em sửa thế nào: Nếu lỗi này làm anh/chị mua nhầm hoặc bị thiệt hại, em sẽ hỗ trợ đổi linh kiện miễn phí hoặc hoàn phần chênh lệch trong hôm nay. Em cũng gửi thêm voucher [200.000–500.000 VNĐ] cho đơn sau.

Em xin phép gọi trực tiếp cho anh/chị trong 24h để xử lý đến cùng: [SĐT founder].

-- [Tên Founder]
Founder, PCMate AI
```

---

## 2. Báo team nội bộ

**Kênh:** Zalo/Slack group `PCMate Incident`

```text
Có incident AI tư vấn sai. Tôi đang xử lý.

Action ngay:
1. AI_MODE đã chuyển sang fallback.
2. Sales không dùng câu trả lời AI để chốt đơn cho đến khi tôi báo lại.
3. Ai gặp khách hỏi về vụ này thì chuyển thẳng cho tôi.

Update tiếp theo trong 60 phút.
```

---

## 3. Public response dưới 280 ký tự

```text
Mình là Founder PCMate AI. Mình vừa thấy phản ánh chatbot tư vấn sai. Mình đã tạm chuyển AI sang form tư vấn để kiểm tra log và xử lý trực tiếp với khách bị ảnh hưởng. Sẽ cập nhật lại trong 24h.
```

---

## 4. Investor update sau 24h

Chỉ gửi sau khi đã contain incident.

```text
Subject: PCMate AI incident update — contained within 24h

Hi [Investor],

Yesterday, PCMate AI had a customer-facing AI incident: chatbot gave incorrect advice about [price/config/warranty].

What I did:
- Verified via Helicone/Airtable logs.
- Switched AI_MODE to fallback within 15 minutes.
- Contacted affected customer directly.
- Offered compensation: exchange/refund difference + voucher.
- Added guardrail: AI can only quote price if inventory source updated within 24h.

Current status:
- Incident contained.
- No repeated cases found after log review.
- Root cause: [stale inventory / weak prompt / missing warranty rule].
- Next action: [specific fix].

-- [Founder]
```

---

## 30 phút–24h: Post-incident actions

1. Review toàn bộ conversation logs trong 7 ngày gần nhất.
2. Tìm các câu AI đã nói về giá, tồn kho, bảo hành, đổi trả.
3. Nếu có khách khác bị ảnh hưởng, chủ động nhắn trước.
4. Cập nhật prompt: AI không được cam kết giá/bảo hành nếu không có nguồn.
5. Cập nhật Google Sheets/Airtable schema:
   - `price`
   - `stock_status`
   - `warranty_policy`
   - `last_updated`
6. Ghi postmortem 1 trang:
   - What happened?
   - Why did it happen?
   - What did I change?
   - How will I know it will not repeat?

---

## 3-AM test

Nếu tôi đang mệt lúc 3h sáng, tôi chỉ cần làm 3 việc:

1. **Verify:** mở Helicone + Airtable logs.
2. **Stop:** chuyển `AI_MODE=fallback`.
3. **Communicate:** gửi đúng template cho khách + team + public.

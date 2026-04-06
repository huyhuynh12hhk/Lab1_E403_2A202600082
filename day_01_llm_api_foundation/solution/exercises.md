# Ngày 1 — Bài Tập & Phản Ánh
## Nền Tảng LLM API | Phiếu Thực Hành

**Thời lượng:** 1:30 giờ  
**Cấu trúc:** Lập trình cốt lõi (60 phút) → Bài tập mở rộng (30 phút)

---

## Phần 1 — Lập Trình Cốt Lõi (0:00–1:00)

Chạy các ví dụ trong Google Colab tại: https://colab.research.google.com/drive/172zCiXpLr1FEXMRCAbmZoqTrKiSkUERm?usp=sharing

Triển khai tất cả TODO trong `template.py`. Chạy `pytest tests/` để kiểm tra tiến độ.

**Điểm kiểm tra:** Sau khi hoàn thành 4 nhiệm vụ, chạy:
```bash
python template.py
```
Bạn sẽ thấy output so sánh phản hồi của GPT-4o và GPT-4o-mini.

---

## Phần 2 — Bài Tập Mở Rộng (1:00–1:30)

### Bài tập 2.1 — Độ Nhạy Của Temperature
Gọi `call_openai` với các giá trị temperature 0.0, 0.5, 1.0 và 1.5 sử dụng prompt **"Hãy kể cho tôi một sự thật thú vị về Việt Nam."**

**Bạn nhận thấy quy luật gì qua bốn phản hồi?** (2–3 câu)
> Ở temperature 0.0, mô hình luôn trả lời gần như giống hệt nhau — ngắn gọn, chính xác, ít biến thể. Khi temperature tăng lên 0.5–1.0, câu trả lời trở nên phong phú hơn về từ ngữ và cách diễn đạt nhưng vẫn giữ được nội dung cốt lõi. Ở temperature 1.5, phản hồi có thể xuất hiện những từ bất ngờ, đôi khi không liên quan, thậm chí sai thực tế — độ sáng tạo tăng nhưng độ tin cậy giảm rõ rệt.

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> Nên đặt temperature ở mức **0.2–0.3**. Chatbot hỗ trợ khách hàng cần trả lời nhất quán, chính xác và dễ dự đoán — tránh đưa ra thông tin sai hoặc câu trả lời lan man. Mức temperature thấp đảm bảo mô hình bám sát sự thật và chính sách dịch vụ, đồng thời vẫn đủ tự nhiên để không nghe như robot.

---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> Tổng token mỗi ngày = 10.000 × 3 × 350 = **10.500.000 token**.
> Chi phí GPT-4o: (10.500.000 / 1.000) × $0.010 = **$105/ngày**.
> Chi phí GPT-4o-mini: (10.500.000 / 1.000) × $0.0006 = **$6.30/ngày**.
> GPT-4o đắt hơn khoảng **16.7 lần** so với GPT-4o-mini cho cùng workload.

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> **GPT-4o xứng đáng:** Phân tích hợp đồng pháp lý hoặc báo cáo y tế — những tác vụ đòi hỏi lập luận sâu, độ chính xác cao và có hậu quả nghiêm trọng nếu sai. Chất lượng vượt trội của GPT-4o giảm thiểu rủi ro đáng kể.
> **GPT-4o-mini phù hợp hơn:** Tóm tắt email, phân loại feedback của người dùng, hoặc trả lời FAQ — các tác vụ đơn giản, lặp lại với khối lượng lớn, nơi tốc độ và chi phí quan trọng hơn là độ tinh tế của ngôn ngữ.

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> Streaming quan trọng nhất khi mô hình cần sinh ra các phản hồi dài (ví dụ: chatbot hội thoại, viết bài, giải thích code) vì người dùng nhận được token ngay lập tức thay vì chờ đợi toàn bộ phản hồi — điều này cải thiện cảm nhận về tốc độ đáng kể, đặc biệt khi độ trễ thực tế là vài giây. Ngược lại, non-streaming phù hợp hơn khi kết quả cần được xử lý hoàn chỉnh trước khi hiển thị — ví dụ: phân loại nhãn, trích xuất JSON có cấu trúc, hoặc pipeline tự động nơi output là đầu vào cho bước tiếp theo và không có người dùng nào đang chờ xem từng token.


## Danh Sách Kiểm Tra Nộp Bài
- [x] Tất cả tests pass: `pytest tests/ -v`
- [x] `call_openai` đã triển khai và kiểm thử
- [x] `call_openai_mini` đã triển khai và kiểm thử
- [x] `compare_models` đã triển khai và kiểm thử
- [x] `streaming_chatbot` đã triển khai và kiểm thử
- [x] `retry_with_backoff` đã triển khai và kiểm thử
- [x] `batch_compare` đã triển khai và kiểm thử
- [x] `format_comparison_table` đã triển khai và kiểm thử
- [x] `exercises.md` đã điền đầy đủ
- [x] Sao chép bài làm vào folder `solution` và đặt tên theo quy định 

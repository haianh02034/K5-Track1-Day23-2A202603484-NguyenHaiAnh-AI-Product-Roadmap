# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn hoặc nhóm làm, và đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/08-nhiem-vu-5-va-nop-bai.md#ai-log).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Gom đầu vào & xác định phạm vi sản phẩm (NV0) | Đề xuất ánh xạ chủ đề HR/tuyển dụng từ repo Day 22 sang mục tiêu Sao Bắc Đẩu và 3 chỉ số đầu vào | Kiểm tra lại repo Day 22, tách bạch các mục đã có (bằng chứng, tuân thủ) và mục chưa có (CS9, bộ đề chuẩn 300 CV) để không bịa số liệu | Đã rà soát link repo Day 22 và giữ đúng trạng thái `Chưa` cho CS9 và bộ đề chuẩn |
| Viết giả thuyết & đánh giá rủi ro bị nuốt (NV1–NV2) | Gợi ý viết lại các việc thành giả thuyết có ngưỡng số và phân tích việc nào dễ bị mô hình nền/ATS thay thế | Tự chấm hệ số RICE, hạ Sẵn sàng đánh giá xuống ≤ 0,3 vì chưa có bộ đề, và tự quyết Chọn (`Tự làm` / `Mua` / `Chờ` / `Không làm`) | Chạy `tinh_diem.py --ghi` để tính điểm, kiểm tra lại lý do đổi thứ hạng và hạn cứng |
| Thiết kế 4 mức tự động, lộ trình 3 tầng & slide (NV3–NV5) | Phản biện cỡ mẫu cổng theo quy tắc ba (500/1.000/3.000 ca), kiểm tra điều kiện dừng NẾU–VÀO–THÌ và định dạng slide PDF | Đối chiếu số liệu chi phí ước lượng ở bảng C, rà soát không ghi ngày ở tầng Sau này và kiểm tra mỗi ô slide ≤ 60 chữ | Chạy `kiem_nop_bai.py` để xác nhận toàn bộ các mục đạt `Sẵn sàng nộp` |

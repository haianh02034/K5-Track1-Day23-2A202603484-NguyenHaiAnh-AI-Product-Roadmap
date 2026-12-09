# 4 · Lịch rà soát và khám nghiệm trước

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md#lịch-rà-soát). Mỗi lần rà soát ghi rõ: **nhìn chỉ số nào, ra quyết định gì, ai quyết**.

## A · Lịch rà soát

Trên lớp điền 3 dòng Ngày 30, 60, 90. Bốn dòng theo sự kiện và mục B hoàn thiện ở nhà, trước hạn nộp.

| Khi nào | Nhìn chỉ số nào, ngưỡng bao nhiêu | Quyết định có thể | Ai quyết |
|---|---|---|---|
| Ngày 30 | Độ đồng thuận bộ đề 300 CV (≥ 90%) và tỷ lệ ẩn danh PII (100%) | Bật chạy thử Mức 0 cho nhóm HR, hoặc lùi lịch nếu bộ đề chưa đạt 90% | Trưởng nhóm Sản phẩm và Trưởng nhóm Tuyển dụng |
| Ngày 60 | Thời gian duyệt (≤ 3 phút/CV), tỷ lệ loại oan (< 5%) trên ≥ 500 CV, 0 rò rỉ PII | Mở cổng lên Mức 1 (40% duyệt), hoặc dừng ở Mức 0 để sửa tiêu chí và prompt | Trưởng nhóm Tuyển dụng |
| Ngày 90 | Biên lợi nhuận Mức 1 (đạt 68% ≥ 60%), tỷ lệ HR sửa (< 10%) và tiến độ API ATS | Đi tiếp sang tầng Tiếp theo (Mức 2 + Việc #4), sửa luồng duyệt, hoặc dừng mở rộng | Trưởng nhóm Sản phẩm và Giám đốc Nhân sự |
| Có mô hình mới, hoặc mô hình đang dùng bị báo ngừng | Chạy lại bộ đề chuẩn 300 CV: tỷ lệ loại oan (< 5%), sai số ẩn danh (0%) và chi phí/CV (≤ 500 đ) | Chuyển sang mô hình mới nếu chất lượng ≥ bản cũ và chi phí không tăng; giữ bản cũ nếu lệch | Kỹ sư AI và Trưởng nhóm Sản phẩm |
| Giá mô hình thay đổi | Chi phí mô hình/CV (hiện 500 đ) và biên lợi nhuận ở Mức 1 (ngưỡng ≥ 60%) | Nếu biên < 60%, chuyển sang mô hình nhỏ hơn cho bước tóm tắt hoặc đẩy nhanh điều kiện lên Mức 2 | Trưởng nhóm Sản phẩm |
| Đối thủ hoặc nền tảng lớn ra tính năng tương tự | Số tính năng bị nền tảng ATS tích hợp sẵn và độ khác biệt quy trình nội bộ | Ngưng tự xây phần chung (như thư từ chối Việc #5) để chuyển sang Mua; tập trung vào bộ đề và kiểm soát thiên lệch riêng | Trưởng nhóm Sản phẩm |
| Quy định mới hoặc hạn tuân thủ | Danh mục lĩnh vực rủi ro cao (QĐ 33/2026 cập nhật) và yêu cầu Luật TTNT Điều 9, 11 về gắn nhãn & PII | Thêm biện pháp kiểm soát, cập nhật kế hoạch tuân thủ và đặt hạn tuân thủ thành mốc cứng | Pháp chế và Giám đốc Nhân sự |

## B · Khám nghiệm trước (ở nhà)

Giả định 12 tháng sau dự án đã thất bại. Mỗi người tự viết lý do, rồi chọn 3 lý do đáng lo nhất. Cột "Xử lý" chọn một: `Điều kiện dừng`, `Việc tầng Bây giờ`, `Rủi ro theo dõi`.

| # | Lý do dự án có thể đã thất bại | Xử lý | Đã đưa vào đâu trong lộ trình |
|---|---|---|---|
| 1 | Chuyên viên HR bấm duyệt đồng ý theo thói quen (thiên lệch tự động) khiến CV sát ngưỡng vẫn bị loại oan mà bảng số liệu tưởng AI đang tốt | Việc tầng Bây giờ | Dòng 6 tầng Bây giờ (quyền HR gạt AI kèm lý do) và điều kiện Mức 3 cài ca sai mẫu trong 2-muc-tu-dong.md |
| 2 | Tỷ lệ loại oan thực tế vượt ≥ 5% hoặc thời gian HR rà soát lại tóm tắt cộng CV gốc lâu hơn đọc tay (> 4 phút/CV) | Điều kiện dừng | Dòng 8 tầng Bây giờ (3-lo-trinh-ba-tang.md): NẾU loại oan ≥ 5% hoặc duyệt > 4 phút/CV VÀO ngày 60 THÌ dừng lên Mức 1 |
| 3 | Quy định pháp luật cập nhật đưa tuyển dụng vào nhóm rủi ro cao bắt buộc kiểm toán độc lập hoặc cấm sàng lọc tự động | Rủi ro theo dõi | Dòng 7 bảng A (4-ra-soat.md): rà soát theo sự kiện khi có quy định mới hoặc hạn tuân thủ |

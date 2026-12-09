# 4 · Bảng Bây giờ / Tiếp theo / Sau này

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md). Mỗi tầng 1–2 việc lấy từ [danh sách việc](1-danh-sach-viec.md) và [các mức tự động](2-muc-tu-dong.md).
>
> - **Bây giờ (0–3 tháng):** cam kết, có ngày giao. Đủ **8/8 dòng**.
> - **Tiếp theo (3–6 tháng):** định hướng. Có giả thuyết, chỉ số và **ngày ra quyết định**; chưa hứa ngày giao.
> - **Sau này (6–12 tháng):** khám phá. Ít chi tiết, **không ghi ngày**; ghi điều kiện để xem lại hoặc bỏ.

| Dòng | Bây giờ (0–3 tháng) | Tiếp theo (3–6 tháng) | Sau này (6–12 tháng) |
|---|---|---|---|
| 1. Việc chính | Xây bộ đề chuẩn 300 CV (Việc #1), ẩn danh PII & gắn cờ sát ngưỡng (Việc #3), tóm tắt CV theo JD ở Mức 0–1 (Việc #2) | Mở rộng sàng lọc CV lên Mức 2 và tự động phân nhóm, gợi ý lịch sơ vấn (Việc #4) | Hướng tới Mức 3 (giám sát ngoại lệ) và mua/tích hợp công cụ soạn thư phản hồi ứng viên (Việc #5) |
| 2. Giả thuyết | Ta tin rằng bộ đề chuẩn 300 CV và tóm tắt CV kèm ẩn danh PII cho HR sẽ giảm thời gian duyệt mà vẫn tránh loại oan ứng viên | Ta tin rằng tự động chuyển nhóm CV đạt chuẩn cao và gợi ý lịch sơ vấn cho HR sẽ tăng tỷ lệ giữ ứng viên phù hợp trong 24 giờ | Ta tin rằng tự động hóa luồng CV thông thường kèm thư phản hồi minh bạch sẽ tối ưu chi phí và trải nghiệm ứng viên |
| 3. Chỉ số và ngưỡng | Độ đồng thuận bộ đề ≥ 90% trên 300 CV trước ngày 30; thời gian duyệt ≤ 3 phút/CV, loại oan < 5%, 100% ẩn danh PII trước ngày 60 | Tỷ lệ HR sửa quyết định AI < 10%, 0 lỗi loại oan nghiêm trọng trên 1.000 CV, 0 lỗi gửi nhầm lịch (xem xét ngày 90) | Tỷ lệ HR chấp nhận kết quả ≥ 90%, điểm đánh giá ứng viên ≥ 4 trên thang 5 và chênh lệch nhân khẩu học < 2% |
| 4. Mức tự động | Từ Mức 0 (Gợi ý, 100% HR duyệt) lên Mức 1 (Hỗ trợ có duyệt, 40% HR duyệt) | Từ Mức 1 (40% duyệt) lên Mức 2 (Tự động một phần, 20% duyệt) | Từ Mức 2 (20% duyệt) lên Mức 3 (Tự động có giám sát, 5% duyệt) |
| 5. Cổng đánh giá | Tỷ lệ loại oan < 5% trên ≥ 500 CV và 0 lỗi rò rỉ PII (lỗi thật < 0,6%), Trưởng nhóm Tuyển dụng xác nhận | Tỷ lệ HR sửa < 10% trên ≥ 500 CV và 0 lỗi loại oan nghiêm trọng trên 1.000 CV (lỗi thật < 0,3%), Trưởng nhóm Sản phẩm & Pháp chế xác nhận | 0 sự cố nghiêm trọng trên 3.000 hồ sơ (lỗi thật < 0,1%) và tỷ lệ HR chấp nhận ≥ 90%, Giám đốc Nhân sự xác nhận |
| 6. Điều kiện cần | Dữ liệu: bộ đề 300 CV; Hạ tầng: hàng chờ duyệt và nhật ký; Tuân thủ: gắn nhãn AI (Luật TTNT Điều 11) & ẩn danh PII; Con người: quyền HR gạt AI | Hoàn thành phân loại rủi ro & kiểm toán thiên lệch trước Mức 2 (Luật TTNT Điều 9); bảng giám sát trôi dữ liệu; API lịch ATS | Cảnh báo tự động khi lệch phân phối, nút dừng khẩn cấp, cài ca sai mẫu chống thiên lệch tự động cho người duyệt |
| 7. Căn cứ kinh tế | Ước lượng (chưa có CS9): giá trị tiết kiệm 10.000 đ/CV; lên Mức 1 giảm chi phí từ 6.800 đ xuống 3.200 đ/CV, biên tăng từ 32% lên 68% (khắc phục 88% mất ứng viên từ Day 22) | Lên Mức 2 giảm chi phí còn 2.000 đ/CV, nâng biên lợi nhuận lên 80% (tăng 12% so với Mức 1) | Ở Mức 3 chi phí giảm còn 1.100 đ/CV (biên 89%); chỉ mở khóa khi sản lượng CV đủ lớn |
| 8. Điều kiện dừng | NẾU tỷ lệ loại oan ≥ 5% hoặc thời gian duyệt > 4 phút/CV VÀO ngày 60 THÌ dừng lên Mức 1, giữ Mức 0 để hiệu chỉnh lại bộ tiêu chí JD và prompt | NẾU tỷ lệ HR sửa ≥ 15% hoặc chênh lệch nhân khẩu học ≥ 2% VÀO ngày 120 THÌ lùi về Mức 1 và khóa tự động mời sơ vấn | Chỉ xem lại khi Mức 2 vận hành ổn định ít nhất một chu kỳ và không có quy định cấm tự động hóa sàng lọc |

- Ngày giao của tầng Bây giờ: ngày 60
- Ngày ra quyết định của tầng Tiếp theo: ngày 90

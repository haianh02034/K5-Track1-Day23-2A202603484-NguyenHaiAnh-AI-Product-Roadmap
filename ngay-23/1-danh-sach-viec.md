# 1–2 · Danh sách việc theo giả thuyết và chấm điểm ưu tiên

> Bảng 1 theo [Nhiệm vụ 1](../docs/04-nhiem-vu-1-gia-thuyet.md), bảng 2 theo [Nhiệm vụ 2](../docs/05-nhiem-vu-2-uu-tien.md). Ít nhất **5 việc**; tối đa 10. Việc không dùng thì để trống cả dòng ở hai bảng. Không xuống dòng và không dùng dấu `|` trong ô.

## Bảng 1 · Giả thuyết (Nhiệm vụ 1)

Mẫu câu: *Ta tin rằng [làm X] cho [ai] sẽ [đạt kết quả Y]. Ta biết mình đúng khi [chỉ số] đạt [ngưỡng] trước [ngày].*

| # | Việc, cho ai | Kết quả muốn đạt | Giả thuyết: Ta tin rằng … sẽ … | Chỉ số, ngưỡng, ngày kiểm chứng |
|---|---|---|---|---|
| 1 | Xây bộ đề chuẩn 300 CV có đáp án đối chiếu cho đội sản phẩm và HR | Có thước đo chuẩn để kiểm chứng tỷ lệ loại oan trước khi cho AI hỗ trợ duyệt | Ta tin rằng xây bộ đề chuẩn 300 CV đa dạng (có ca sát ngưỡng, sai định dạng) cho đội sản phẩm và HR sẽ giúp đo chính xác tỷ lệ loại oan trước khi phát hành. Ta biết mình đúng khi độ đồng thuận giữa 2 chuyên viên HR chấm độc lập đạt ≥ 90% trên 300 CV trước ngày 30. | Độ đồng thuận chấm tay ≥ 90% trên 300 CV, trước ngày 30 |
| 2 | Tóm tắt năng lực CV kèm trích dẫn bằng chứng theo JD cho chuyên viên HR | Rút ngắn thời gian đọc CV của HR mà không bỏ sót ứng viên phù hợp | Ta tin rằng AI tóm tắt CV kèm trích dẫn bằng chứng khớp/chưa khớp JD cho chuyên viên HR sẽ giảm thời gian rà soát mà vẫn tránh loại oan ứng viên. Ta biết mình đúng khi thời gian duyệt giảm ≥ 40% (xuống ≤ 3 phút/CV) và tỷ lệ loại oan < 5% trước ngày 60. | Thời gian duyệt ≤ 3 phút/CV và tỷ lệ loại oan < 5%, trước ngày 60 |
| 3 | Ẩn danh PII (tên, tuổi, giới tính) và gắn cờ CV sát ngưỡng cho HR | Giảm thiên lệch nhân khẩu học và buộc HR xem lại các ca dễ bị loại oan | Ta tin rằng ẩn danh PII trước khi chấm và đẩy riêng nhóm CV sát ngưỡng cho HR rà soát sẽ bảo vệ quyền lợi ứng viên. Ta biết mình đúng khi 100% CV qua hệ thống được ẩn danh PII và chênh lệch điểm giữa các nhóm nhân khẩu học < 2% trước ngày 60. | 100% CV ẩn danh PII và chênh lệch điểm < 2%, trước ngày 60 |
| 4 | Tự động phân nhóm CV đạt chuẩn cao và đề xuất lịch sơ vấn cho HR | Tăng tốc độ phản hồi ứng viên đạt chuẩn rõ ràng trong 24 giờ | Ta tin rằng cho phép AI tự phân nhóm và đề xuất lịch sơ vấn cho CV đạt ngưỡng cao cho HR và ứng viên sẽ tăng tỷ lệ phỏng vấn đúng hạn. Ta biết mình đúng khi tỷ lệ HR phải sửa lại quyết định < 10% và 0 lỗi gửi nhầm trên 500 CV trước ngày 150. | Tỷ lệ HR sửa < 10% và 0 lỗi gửi nhầm trên 500 CV, trước ngày 150 |
| 5 | Soạn thư phản hồi giải thích lý do chưa phù hợp theo kỹ năng cho ứng viên | Giảm cảm giác bị loại thiếu minh bạch (Dignity loss) cho ứng viên | Ta tin rằng gửi thư phản hồi nêu rõ kỹ năng còn thiếu (có HR duyệt) cho ứng viên chưa đạt sẽ cải thiện trải nghiệm ứng viên. Ta biết mình đúng khi điểm hài lòng ứng viên đạt ≥ 4,0/5 và 0 khiếu nại nội dung trên 300 lượt trước ngày 180. | Điểm hài lòng ≥ 4,0/5 và 0 khiếu nại trên 300 lượt, trước ngày 180 |
| 6 | Chấm điểm phỏng vấn video bằng AI qua biểu cảm khuôn mặt và giọng nói cho HR | Tự động hóa đánh giá vòng phỏng vấn sơ bộ | Ta tin rằng chấm điểm biểu cảm và giọng nói qua video AI cho HR sẽ giảm giờ phỏng vấn sơ bộ. Ta biết mình đúng khi độ tương quan với đánh giá HR đạt ≥ 0,8 và 0 sai lệch sinh trắc học trên 1.000 ca trước ngày 270. | Tương quan ≥ 0,8 và 0 sai lệch trên 1.000 ca, trước ngày 270 |
| 7 | | | | |
| 8 | | | | |
| 9 | | | | |
| 10 | | | | |

## Bảng 2 · Chấm điểm ưu tiên (Nhiệm vụ 2)

Cột **Điểm** và **Hạng** để trống: chạy `python3 scripts/tinh_diem.py --ghi` để script điền. Cột **Chọn** ghi một trong: `Tự làm`, `Mua`, `Chờ`, `Không làm`. Chọn `Chờ` thì cột Lý do phải có ngày xem lại.

| # | Độ phủ (1–5) | Tác động (1–5) | Tự tin (0,5 / 0,8 / 1) | Công sức (1–5) | Sẵn sàng dữ liệu (0–1) | Sẵn sàng đánh giá (0–1) | Rủi ro bị nuốt (0–1) | Điểm | Hạng | Chọn | Lý do |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 5 | 4 | 0,8 | 2 | 0,6 | 0,3 | 0,1 | 5,51 | 1 | Tự làm | Việc chìm bắt buộc (NV0 dòng 4 Chưa): không có bộ đề 300 CV thì không đo được cổng lên Mức 1; rủi ro bị nuốt rất thấp (0,1) vì gắn tiêu chí riêng |
| 2 | 5 | 5 | 0,5 | 3 | 0,6 | 0,2 | 0,3 | 2,48 | 3 | Tự làm | Giá trị cốt lõi giảm thời gian duyệt CV cho HR và khắc phục thực trạng 88% mất ứng viên phù hợp (Day 22); tự tin 0,5 vì chưa có CS9 và bộ đề |
| 3 | 5 | 4 | 0,8 | 2 | 0,7 | 0,2 | 0,2 | 5,22 | 2 | Tự làm | Đáp ứng yêu cầu tuân thủ PII và tránh thiên lệch từ Day 22; công sức nhỏ (2), sẵn sàng dữ liệu tốt (0,7) |
| 4 | 4 | 4 | 0,5 | 3 | 0,4 | 0,2 | 0,4 | 1,39 | 4 | Chờ | Cần qua cổng Mức 1 ở việc #2 và tích hợp lịch ATS trước khi tự động hóa; xem lại ngày 90 |
| 5 | 4 | 2 | 0,5 | 2 | 0,5 | 0,2 | 0,8 | 0,81 | 5 | Mua | Rủi ro bị nuốt rất cao (0,8) vì mô hình nền và ATS sẵn có đã viết thư từ chối tốt, không nên tự xây |
| 6 | 2 | 2 | 0,5 | 5 | 0,1 | 0,1 | 0,5 | 0,17 | 6 | Không làm | Rủi ro xâm phạm sinh trắc học (Privacy loss) và thiên lệch cao theo Day 22 (case HireVue); sẵn sàng dữ liệu quá thấp (0,1), công sức lớn (5) |
| 7 | | | | | | | | | | | |
| 8 | | | | | | | | | | | |
| 9 | | | | | | | | | | | |
| 10 | | | | | | | | | | | |

- Vì sao việc hạng 1 đứng đầu: Việc #1 (xây bộ đề chuẩn 300 CV) và việc #3 (ẩn danh PII, gắn cờ sát ngưỡng) đứng đầu nhờ công sức thấp (2), độ phủ toàn bộ hồ sơ (5) và rủi ro bị nuốt rất thấp (0,1–0,2) so với việc chung dễ bị mô hình nền thay thế. Việc #1 được ưu tiên làm trước tiên ở tầng Bây giờ vì là điều kiện tiên quyết để mở cổng đánh giá cho việc #2.

# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.

## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Ẩn danh PII, tóm tắt CV và trích dẫn điểm khớp JD kèm gợi ý xếp loại | HR đọc tóm tắt và CV gốc, tự quyết định duyệt hay loại 100% hồ sơ | Không cần: điểm xuất phát | Dữ liệu: bộ tiêu chí JD chuẩn; Tuân thủ: gắn nhãn nội dung AI ngay từ Mức 0 (Luật TTNT Điều 11) và thông báo xử lý dữ liệu ứng viên | 100% | Chuyên viên tuyển dụng (HR) |
| Mức 1 · Hỗ trợ có duyệt | Tự đánh dấu đạt hoặc chưa đạt sơ bộ cho nhóm CV rõ ràng; đẩy nhóm sát ngưỡng vào hàng chờ | HR duyệt 100% ca sát ngưỡng và kiểm tra mẫu ngẫu nhiên các ca AI đề xuất loại | Tỷ lệ loại oan (false negative) < 5% trên ≥ 500 hồ sơ và 0 lỗi rò rỉ PII (lỗi thật < 0,6%), Trưởng nhóm Tuyển dụng xác nhận | Dữ liệu: bộ đề chuẩn 300 CV đã hiệu chuẩn; Hạ tầng: hàng chờ duyệt và nhật ký từng lượt chấm; Con người: quy trình HR gạt bỏ quyết định AI kèm ghi lý do | 40% | Chuyên viên tuyển dụng (HR) |
| Mức 2 · Tự động một phần | Tự động chuyển nhóm đạt chuẩn rõ ràng sang vòng sau; chuyển lên HR các ca sát ngưỡng hoặc thiếu thông tin | HR xử lý các ca chuyển lên và kiểm tra ngẫu nhiên định kỳ hồ sơ AI đã xử lý | Tỷ lệ HR phải sửa quyết định AI < 10% trên ≥ 500 hồ sơ và 0 lỗi loại oan nghiêm trọng trên 1.000 hồ sơ (lỗi thật < 0,3%), Trưởng nhóm Sản phẩm và Pháp chế xác nhận | Dữ liệu: ≥ 500 ca chuẩn có phản hồi thực tế; Hạ tầng: bảng giám sát trôi dữ liệu; Tuân thủ: hoàn thành phân loại rủi ro và kiểm toán thiên lệch trước Mức 2 (Luật TTNT Điều 9) | 20% | Chuyên viên HR và Trưởng nhóm Tuyển dụng |
| Mức 3 · Tự động có giám sát | Tự động sàng lọc và phân luồng toàn bộ CV thông thường theo ngưỡng đã chốt | HR chỉ xử lý ngoại lệ, khiếu nại ứng viên và theo dõi bảng chỉ số thiên lệch hàng tuần | Tỷ lệ HR chấp nhận kết quả AI ≥ 90%, chênh lệch nhân khẩu học < 2% trên ≥ 1.000 hồ sơ và 0 sự cố nghiêm trọng trên 3.000 hồ sơ (lỗi thật < 0,1%), Giám đốc Nhân sự xác nhận | Hạ tầng: cảnh báo tự động khi lệch phân phối, nút dừng khẩn cấp lùi về Mức 1; Con người: cài ca sai mẫu vào hàng chờ để chống thiên lệch tự động của người duyệt | 5% | Chuyên viên HR trực ngoại lệ |

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

- Chi phí mô hình mỗi việc: 500
- Chi phí hạ tầng, công cụ khác mỗi việc: 300
- Số phút mỗi lần duyệt: 3
- Chi phí một giờ của người duyệt: 120.000
- Doanh thu hoặc giá trị mỗi việc: 10.000
- Nguồn các số trên: Ước lượng của nhóm cho công cụ nội bộ (chưa có file CS9): giá trị mỗi việc tính theo 5 phút HR đọc thủ công ÷ 60 × 120.000 đ/giờ = 10.000 đ/CV; đối chiếu bối cảnh 88% doanh nghiệp từng mất ứng viên phù hợp từ [Repo Day 22](https://github.com/haianh02034/K5-Track1-Day22-2A202603484-NguyenHaiAnh-AI-Ethics-Safety-Responsible-AI-Law)

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 6.800 | 32% |
| Mức 1 | 40% | 3.200 | 68% |
| Mức 2 | 20% | 2.000 | 80% |
| Mức 3 | 5% | 1.100 | 89% |

- Kết luận từ bảng C: Biên lợi nhuận đạt ngưỡng cần thiết (≥ 60%) ngay từ Mức 1 (68%), nên Mức 0 (32%) chỉ dùng ngắn hạn để thu thập dữ liệu; đích vận hành tối ưu trong 6 tháng tới là Mức 1–2 (biên 68%–80%).

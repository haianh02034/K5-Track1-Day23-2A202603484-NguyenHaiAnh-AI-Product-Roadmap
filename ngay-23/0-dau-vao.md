# 0 · Đầu vào, mục tiêu và chỉ số

> Điền theo [Nhiệm vụ 0](../docs/03-nhiem-vu-0-dau-vao.md). Có thì tận dụng, chưa có thì ghi việc cần làm. Cả hai lối đều đủ điểm; dùng số thật từ buổi trước được cộng điểm thưởng.

## A · Nhóm đã có gì

Cột "Có / Chưa" ghi đúng một chữ: `Có` hoặc `Chưa`.

| # | Đầu vào | Có / Chưa | Nếu có: tên file, link hoặc con số dùng lại | Dùng ở đâu, hoặc việc cần làm nếu chưa có |
|---|---|---|---|---|
| 1 | Kinh tế sản phẩm (CS9): chi phí mỗi việc, biên lợi nhuận, kịch bản, điều kiện dừng | Chưa | | Ước lượng chi phí, giá trị mỗi CV và biên theo mức ở NV3 mục B (ghi rõ ước lượng, tự tin 0,5) |
| 2 | Tài liệu yêu cầu sản phẩm, ghi chép phỏng vấn khách | Chưa | | Liệt kê yêu cầu cốt lõi từ phân tích ngành HR / tuyển dụng ở Day 22 (tránh loại oan ứng viên, giữ quyền HR gạt AI) |
| 3 | Bộ bằng chứng: kết quả đánh giá, danh sách rủi ro, báo cáo chạy thử | Có | [Repo Day 22](https://github.com/haianh02034/K5-Track1-Day22-2A202603484-NguyenHaiAnh-AI-Ethics-Safety-Responsible-AI-Law) (`ngay-22/2-industry-snapshot.md`, `6-bang-tong-hop-ban.md`; dẫn chứng HBS: 88% doanh nghiệp từng mất ứng viên phù hợp do ATS/AI lọc CV) | Dùng ở NV1, NV2, NV4 để nhận diện Opportunity loss, Dignity loss, Privacy loss và đặt ngưỡng tránh loại oan |
| 4 | Bộ đề chuẩn, báo cáo đánh giá, cổng phát hành | Chưa | | Đưa việc "Xây bộ đề chuẩn 300 CV có đáp án" thành việc chìm ưu tiên ở tầng Bây giờ (NV1) trước khi lên Mức 1 |
| 5 | Kế hoạch tuân thủ: phân loại rủi ro, dữ liệu cá nhân | Có | [Repo Day 22](https://github.com/haianh02034/K5-Track1-Day22-2A202603484-NguyenHaiAnh-AI-Ethics-Safety-Responsible-AI-Law) (`ngay-22/2-industry-snapshot.md`: theo QĐ 33/2026, tuyển dụng không nằm trong 6 lĩnh vực rủi ro cao nhưng high stakes cao về nghề nghiệp, nhạy cảm PII & sinh trắc học) | Dùng làm điều kiện tuân thủ cho Mức 0–3 ở NV3 (gắn nhãn AI từ Mức 0, ẩn danh PII và kiểm toán thiên lệch trước Mức 2) |
| 6 | Bảng theo dõi chỉ số, luật xử lý ngày 30/60/90 | Chưa | | Dùng lịch rà soát 30/60/90 ngày và theo sự kiện ở Nhiệm vụ 4 (`4-ra-soat.md`) |

## B · Mục tiêu và chỉ số

- Chỉ số Sao Bắc Đẩu: Số hồ sơ ứng viên phù hợp được chuyên viên HR giữ lại phỏng vấn đúng hạn (trong 24 giờ từ lúc nộp) mỗi tuần
- Chỉ số đầu vào 1: Tỷ lệ CV bị AI đánh rớt oan (false negative) trên bộ kiểm thử và kiểm tra ngẫu nhiên (%)
- Chỉ số đầu vào 2: Thời gian trung bình chuyên viên HR rà soát và ra quyết định cho một CV (phút/CV)
- Chỉ số đầu vào 3: Tỷ lệ hồ sơ được ẩn danh thông tin nhạy cảm (PII) và gắn nhãn AI đầy đủ trước khi chấm điểm (%)

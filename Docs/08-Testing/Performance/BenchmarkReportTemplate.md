# Mẫu báo cáo benchmark mạng và tuần tự hóa

Cập nhật mẫu 2027-01-01 · **Proposed** · Mẫu trống, chưa có kết quả. Khi dùng, tạo báo cáo riêng, thay các ô trống và ghi lý do cho mục không áp dụng hoặc không đo được.

[ADR-008](../../10-Decisions/ADR-008-Data-Serialization.md) quy định báo cáo hiệu năng dùng JSON. Các bảng Markdown dưới đây hướng dẫn nội dung cần ghi. Cấu trúc JSON chi tiết chưa được duyệt.

## Nhận diện lần chạy

| Trường | Nội dung |
| --- | --- |
| Mã báo cáo, mã NET, mã LOAD, biến thể và số lần lặp | |
| Ngày kiểm thử (YYYY-MM-DD), thời điểm, múi giờ và người hoặc AI thực hiện | |
| Mục tiêu, giả thuyết, tiêu chí và trạng thái phê duyệt | |
| Trạng thái thực hiện, lý do dừng hoặc bỏ qua | |
| Phiên bản Client, Server, công cụ tạo tải và Git commit của từng bản | |
| Bản đối chứng, báo cáo trước và thay đổi cần so sánh | |
| Nếu đo tuần tự hóa, ghi bài cục bộ hoặc tích hợp, nhóm dữ liệu, phiên bản mẫu và chiều đọc hoặc ghi. Mã NET và LOAD có thể không áp dụng cho bài cục bộ. | |

## Điều kiện tái hiện

| Trường | Cấu hình dự kiến | Thực tế và sai lệch |
| --- | --- | --- |
| Phần cứng từng máy, hệ điều hành và bố trí tiến trình | | |
| Bản build, độ phân giải, FPS giới hạn, cấu hình Server và tick | | |
| Định dạng, thư viện, phiên bản, tùy chọn và phạm vi đo chuyển đổi dữ liệu | | |
| Nếu đánh giá Header, ghi biến thể, kích thước Header và Payload, cách chia các lần đọc TCP và số Client | | |
| Phiên bản Database, cấu hình không bí mật, dữ liệu thử, bộ nhớ đệm | | |
| Mạng, công cụ, vị trí giả lập, RTT, Jitter, loss từng chiều, băng thông | | |
| Số người chơi, hành động, bản đồ, tốc độ tăng tải, hạt giống | | |
| Thời gian làm nóng, đo, phục hồi, số lượt và lịch sự cố | | |
| Phương pháp đo, chu kỳ lấy mẫu, sai số đồng hồ và chi phí giám sát | | |

## Kết quả

Lặp một dòng cho từng chỉ số áp dụng về [mạng](NetworkMetrics.md), [cấu trúc thông điệp](PacketStructureBenchmarkPlan.md) hoặc [tuần tự hóa](SerializationBenchmarkPlan.md), từng chiều hoặc nhóm thông điệp cần tách. Tách tính toán lý thuyết, mô phỏng và kết quả đo thực tế. Tách giai đoạn trước, trong và sau sự cố. Ghi số mẫu quá hạn riêng. Với chỉ số dạng tỷ lệ, ghi cả tử và mẫu. Để “không áp dụng” ở phân vị không có ý nghĩa.

| Chỉ số, đơn vị, nguồn và khoảng đo | Số mẫu hợp lệ / thiếu / quá hạn | Minimum | Average | P50 | P95 | P99 | Maximum | Ghi chú |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| | | | | | | | | |

| Chỉ số và thống kê | Lần trước | Lần này | Chênh lệch tuyệt đối và % | Dao động giữa các lượt, khả năng so sánh |
| --- | --- | --- | --- | --- |
| | | | | |

## Phân tích và quyết định

- Kết quả kiểm tra tính đúng đắn, hành động mất hoặc trùng, phục hồi phiên và trạng thái sau thử nghiệm …
- Hiện tượng, thời điểm, ảnh hưởng và liên kết bằng chứng đã loại thông tin nhạy cảm …
- Nguyên nhân có bằng chứng, giả thuyết cần kiểm tra và giới hạn của phép đo …
- Đề xuất cải thiện, chỉ số kỳ vọng thay đổi và bài cần chạy lại …
- Kết luận so với tiêu chí, nội dung chưa kết luận được …
- Quyết định của chủ dự án, ngày, ADR liên quan nếu có và bước tiếp theo …

Đối chiếu [kế hoạch benchmark](BenchmarkPlan.md) và [kế hoạch tải](LoadTestPlan.md). Không đưa nội dung thông điệp nhạy cảm, dữ liệu người chơi hoặc thông tin đăng nhập vào báo cáo.

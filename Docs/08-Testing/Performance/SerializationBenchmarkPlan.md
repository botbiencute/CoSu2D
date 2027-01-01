# Kế hoạch benchmark tuần tự hóa dữ liệu

Cập nhật 2027-01-02 · **Proposed** · Chưa triển khai hoặc chạy benchmark. Chưa có số đo, ngưỡng đạt hay cam kết sức chứa máy chủ.

## Mục tiêu và phạm vi

Đo MessagePack làm mốc cho giao tiếp game theo [ADR-008](../../10-Decisions/ADR-008-Data-Serialization.md). Xác định chi phí chuyển đổi dữ liệu trên từng thiết bị và mức đóng góp vào độ trễ toàn thao tác. Kế hoạch cho phép so sánh JSON, MessagePack, Protocol Buffers và định dạng nhị phân tự xây dựng (Binary). Chỉ thử phương án thay thế khi có lý do rõ ràng sau khi đo và tối ưu giải pháp hiện tại.

## Bộ dữ liệu đề xuất

Tạo dữ liệu thử riêng, không dùng dữ liệu người chơi thật. Dùng cùng nội dung và kết quả mong đợi cho từng định dạng. Nếu dùng JSON làm nguồn, chuẩn bị dữ liệu đầu vào trước khi bấm giờ. Chỉ tính thời gian đọc JSON khi chính JSON là đối tượng đo.

| Nhóm | Điều kiện cần ghi để tái hiện |
| --- | --- |
| Di chuyển nhỏ, gửi thường xuyên | Số cập nhật, nhịp gửi và thứ tự các mẫu. |
| Chiến đấu | Cùng chuỗi hành động và kết quả thử. |
| Thông tin nhân vật | Cùng tập giá trị và các trường có hoặc thiếu dữ liệu. |
| Danh sách vật phẩm | Số phần tử và lượng dữ liệu trên mỗi phần tử. |
| Đồng bộ nhiều nhân vật và quái vật | Số đối tượng từng loại và số thay đổi trong mỗi lượt. |
| Dữ liệu bản đồ | Cùng dữ liệu bản đồ và phạm vi đồng bộ. |
| Chuỗi tiếng Việt | Cùng nội dung có dấu, kiểm tra đọc lại nguyên vẹn. |
| Thông điệp lớn | Cùng lượng dữ liệu nguồn, ghi riêng kích thước thu được theo định dạng. |
| Dữ liệu không hợp lệ | Mẫu thiếu dữ liệu, sai kiểu, sai giá trị hoặc vượt [giới hạn thử theo ngữ cảnh](../../05-Network/ServerAdminTrialSettings.md). So sánh cùng loại lỗi, báo riêng chi phí từ chối và kiểm tra trạng thái game không đổi. |

## Tách chi phí khi đo

1. **Đo cục bộ.** Trên từng phía, đo riêng thao tác ghi dữ liệu thành dãy byte và đọc dãy byte đã chuẩn bị sẵn. Loại việc tạo mẫu, đọc tệp, ghi log, truyền mạng và xử lý gameplay khỏi khoảng đo. Kiểm tra dữ liệu đọc lại đúng với mẫu gốc ngoài khoảng đo. Tách mẫu lỗi khỏi mẫu hợp lệ.
2. **Đo tích hợp.** Khi có bản triển khai, dùng cùng kịch bản [benchmark mạng](BenchmarkPlan.md) và [mức tải](LoadTestPlan.md). Ghi riêng thời gian tuần tự hóa, chờ hàng đợi, truyền tải, phân tách thông điệp, giải tuần tự hóa, xử lý gameplay và hiển thị. Đo độ trễ toàn thao tác độc lập. Giữ nguyên TCP khi so sánh định dạng. Nếu được phép [thử UDP](../../05-Network/UDP-Migration-Plan.md), giữ nguyên định dạng khi so sánh đường truyền.
3. **Kiểm tra tính đúng đắn.** Đối chiếu hai chiều và giữa các phiên bản theo [chiến lược tuần tự hóa](../../05-Network/SerializationStrategy.md). Báo riêng sai lệch dữ liệu, lỗi, quá hạn và trường hợp chưa đo được. Chỉ so sánh tốc độ cho các phương án đáp ứng cùng yêu cầu về dữ liệu.

## Chỉ số và đơn vị

| Chỉ số | Cách đo và diễn giải |
| --- | --- |
| Payload Size | Số byte của phần nội dung sau tuần tự hóa mỗi thông điệp. Tách phần đóng gói và chi phí giao thức mạng. |
| Serialization Time | Từ khi bắt đầu chuyển dữ liệu đã chuẩn bị đến khi có đủ byte đầu ra, tính bằng micro giây (µs) mỗi thông điệp. |
| Deserialization Time | Khi đã có đủ byte đầu vào, đo từ lúc bắt đầu giải tuần tự hóa đến khi có dữ liệu đầu ra, tính bằng µs mỗi thông điệp. Ghi rõ phạm vi kiểm tra dữ liệu trong phép đo. |
| CPU Usage | Mức sử dụng CPU (%) theo tiến trình trong mỗi lượt. Ghi cách chuẩn hóa và chi phí công cụ đo. |
| Memory Allocation | Số byte cấp phát trong khoảng đo chia cho số thao tác cùng loại đã đo. Ghi phạm vi bộ nhớ công cụ theo dõi được và phân biệt với tổng bộ nhớ đang dùng. |
| Garbage Collection | Số lần thu gom bộ nhớ mỗi phút và thời gian tạm dừng (ms) nếu đo được. |
| Throughput | Số thông điệp hợp lệ xử lý xong chia cho thời gian đo (giây). Báo riêng chiều đọc và ghi, đơn vị thông điệp/giây. |
| Bandwidth | Lưu lượng mạng thực đo từng chiều (Mbit/s) trong bài tích hợp. Ghi rõ tầng đo. Bài cục bộ không có lưu lượng mạng để so sánh. |
| P50, P95 và P99 Latency | Tính các phân vị riêng từ mẫu thời lượng chuyển đổi (µs) và từ mẫu độ trễ toàn thao tác (ms). Không cộng các phân vị để suy ra độ trễ tổng. |
| Thiết bị cấu hình thấp | Đo riêng thời gian đọc, ghi và xử lý toàn thao tác trên thiết bị thực. Ghi cấu hình, bản dựng và ảnh hưởng đến thời lượng khung hình. |

## Tái lập và báo cáo

- Dùng [quy trình lặp lại](BenchmarkPlan.md) và [quy ước đo](NetworkMetrics.md). Giữ cùng dữ liệu, phần cứng, kịch bản, môi trường chạy, cấu hình bản dựng và điều kiện mạng trong từng cặp so sánh. Ghi khác biệt bắt buộc. So sánh riêng trên từng thiết bị.
- Ghi phiên bản bộ dữ liệu, định dạng, thư viện và tùy chọn thực tế, điều kiện làm nóng, số lần lặp, số mẫu và chi phí thu thập. Đổi thứ tự chạy qua các lần lặp. Nếu thiếu số đo, ghi rõ lý do.
- Dùng [mẫu báo cáo chung](BenchmarkReportTemplate.md). Tách kết quả cục bộ, kết quả tích hợp và giả thuyết nguyên nhân. Đối chiếu với MessagePack đã tối ưu, nêu chi phí, rủi ro tương thích và khả năng quay lại trước khi trình chủ dự án. Không suy ra số người chơi đồng thời từ tốc độ chuyển đổi dữ liệu.

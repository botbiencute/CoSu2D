# ADR-014 — Ping/Pong và thời hạn chờ

Bước 9.1.9.6 · Cập nhật 2027-01-02 · **Approved** về cơ chế · Chưa triển khai hoặc kiểm thử.

## Quyết định

Sau khi [Hello thành công](ADR-011-Protocol-Version.md), Client gửi Ping định kỳ ở tầng ứng dụng. Server trả Pong chứa đúng mã đối chiếu ngắn của Ping trong Payload. Mã chỉ dùng để ghép mẫu đo, không xác thực người gửi. Ping và Pong là tên mô tả, chưa có [MessageId](../05-Network/MessageRegistry.md).

- Client dùng đồng hồ đơn điệu trên cùng máy. RTT là thời điểm nhận Pong trừ thời điểm gửi Ping tương ứng, tính bằng mili giây. Không cần đồng bộ đồng hồ giữa hai máy.
- Chỉ ghi mẫu đầu tiên cho mã còn chờ trên đúng kết nối. Bỏ qua Pong trùng, hết hạn, sai mã hoặc thuộc kết nối cũ khi tính RTT. Giới hạn số Ping đang chờ, bỏ mẫu hết hạn và xóa danh sách khi đổi kết nối.
- Sau Hello, mỗi phía theo dõi lần gần nhất nhận được một khung hợp lệ. Gửi dữ liệu đi không làm mới đồng hồ nhận. Cảnh báo chỉ để thông báo. Không đóng chỉ vì lỡ một Pong trong khi vẫn nhận dữ liệu hợp lệ.
- Theo dõi riêng hạn mở TCP, hoàn tất Hello, nhận trọn khung từ byte đầu, ghi trọn khung, tiến triển hàng đợi và im lặng. Không gia hạn khung khi nhận nhỏ giọt. Xử lý hạn đến trước và chỉ dọn kết nối một lần. Phân biệt hết hạn mẫu Ping với hết hạn kết nối.
- Khi ứng dụng trở lại từ nền, kiểm tra trạng thái thực tế và [kết nối lại](ADR-015-Reconnection.md) nếu cần. Không gửi dồn Ping đã bỏ lỡ.

## Lý do, đánh đổi và tương thích

Ping/Pong giúp quan sát khả năng phản hồi của ứng dụng ngay khi ít dữ liệu gameplay. Nhịp quá dày tăng lưu lượng và chi phí trên thiết bị yếu. Thời hạn quá ngắn có thể ngắt nhầm khi ứng dụng tạm dừng. Mã đối chiếu nằm trong Payload để giữ nguyên Header v1 và không phụ thuộc phần mở rộng.

## Khi xem xét lại

Các [mốc thử Server Admin](../05-Network/ServerAdminTrialSettings.md) là **Proposed**. Đánh giá qua [H1–H2](../08-Testing/Performance/BenchmarkPlan.md), phân vị RTT P50/P95/P99, biến động RTT, số lần quá hạn theo nguyên nhân và số Pong không khớp. Không suy ra tỷ lệ mất gói IP từ số Pong bị bỏ qua. Đối chiếu ngắt nhầm và chi phí hai đầu trước khi đổi cấu hình.

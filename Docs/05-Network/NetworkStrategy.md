# Chiến lược mạng giữa Game Client và Game Server

Cập nhật 2027-01-02 · **Approved** cho TCP theo [ADR-006](../10-Decisions/ADR-006-Network-Protocol.md) và lớp giao tiếp riêng dùng `System.Net.Sockets` theo [ADR-007](../10-Decisions/ADR-007-Network-Library.md). Chưa dùng framework mạng bên ngoài. Chưa triển khai hoặc kiểm thử.

## Phân tách trách nhiệm — Approved

- **Gameplay** gửi yêu cầu và nhận kết quả mà không phụ thuộc trực tiếp vào `TcpClient`, `TcpListener` hoặc `NetworkStream`. Game Server kiểm tra yêu cầu và xác nhận trạng thái cuối cùng.
- **Thông điệp** được định nghĩa độc lập với giao thức truyền tải. Theo [ADR-008](../10-Decisions/ADR-008-Data-Serialization.md), Game Client và Game Server dùng MessagePack cho nội dung thông điệp.
- **MessageId** được quản lý tập trung theo [ADR-010](../10-Decisions/ADR-010-MessageId.md). Tra [quy hoạch và bốn loại thông điệp](MessageIdStrategy.md), [danh mục đăng ký](MessageRegistry.md) và [vòng đời mã](MessageLifecycle.md). Giữ nguyên Base Header 8 byte.
- **Framing** đóng gói và tách từng thông điệp trên luồng TCP theo [ADR-009](../10-Decisions/ADR-009-Packet-Structure.md). Giai đoạn 1 dùng [Base Header 8 byte](PacketStructure.md) và Payload MessagePack. Kiểm tra độ dài trước khi cấp phát, xử lý cả trường hợp một thông điệp qua nhiều lần đọc và nhiều thông điệp cùng lần đọc. Tách Framing khỏi tuần tự hóa và giữ Header ngoài dữ liệu gameplay.
- **Tuần tự hóa** tách khỏi gameplay và truyền tải. Áp dụng [chiến lược tuần tự hóa](SerializationStrategy.md) để kiểm tra tương thích phiên bản, giới hạn kích thước, độ sâu và độ phức tạp, kiểm tra kiểu và giá trị đầu vào.
- **Truyền tải** dùng `TcpClient` ở Game Client, `TcpListener` và `TcpClient` ở Game Server. Hai phía đọc và ghi qua `NetworkStream` với `async/await`. Cần kiểm tra khả năng tương thích giữa Unity và .NET 10.
- **Lựa chọn đường truyền** nằm ngoài gameplay. Ban đầu mọi nhóm dùng TCP. Khi có bằng chứng hiệu năng, có thể tối ưu hoặc thay lớp truyền tải mà vẫn giữ quy tắc game và định nghĩa thông điệp.

Kiến trúc phải cho phép đo riêng từng thành phần mạng và so sánh TCP với TCP kết hợp UDP trong cùng điều kiện. Chưa triển khai UDP. Việc thử và bổ sung UDP tuân theo [ADR-006](../10-Decisions/ADR-006-Network-Protocol.md) và [kế hoạch đánh giá UDP](UDP-Migration-Plan.md).

## Kết nối và gửi nhận v1 — Approved

1. Mở TCP rồi kiểm tra [Hello và tương thích](../10-Decisions/ADR-011-Protocol-Version.md) trước khi cho đăng nhập. Chỉ xử lý yêu cầu đúng trạng thái kết nối và quyền tương ứng.
2. Mỗi kết nối có một vòng đọc và một đầu ghi tuần tự. [Đóng khung và xử lý lỗi](PacketStructure.md) độc lập với gameplay. Tách đọc ghi khỏi luồng chính Unity, chuyển cập nhật đối tượng Unity về luồng chính.
3. Giới hạn từng hàng đợi gửi và nhận theo cả số khung lẫn số byte, áp dụng ngưỡng đến trước. Khi chạm trần, hạn chế bên tạo dữ liệu, đo thời gian chờ và đóng kết nối nếu không tiến triển đến hạn. Không để hàng đợi tăng vô hạn hoặc âm thầm bỏ giao dịch.
4. Sau Hello, theo dõi [Ping/Pong và thời hạn](../10-Decisions/ADR-014-Heartbeat.md). Khi mất kết nối, [xác thực và đồng bộ lại](../10-Decisions/ADR-015-Reconnection.md). Không tự phát lại thao tác cũ.
5. V1 [tắt nén](../10-Decisions/ADR-016-Compression.md). Xem [giới hạn kích thước](../10-Decisions/ADR-012-Message-Limits.md) và tách chi phí các khâu khi đo.

Các [thông số thử trên Server Admin](ServerAdminTrialSettings.md) và [kịch bản kiểm thử](../08-Testing/Performance/BenchmarkPlan.md) là **Proposed**. Chưa chốt cấu hình phát hành, cơ chế xác thực, mã hóa, cấp quyền Admin hoặc chính sách xử lý phiên cũ.

## Yêu cầu truyền tải theo nhóm thông điệp — Proposed

Khi đánh giá đường truyền, xem xét độ tin cậy, phạm vi phải giữ thứ tự, độ nhạy với trễ, thời điểm hết giá trị và cách phục hồi khi thiếu dữ liệu. Các ví dụ dưới đây bổ sung góc nhìn về truyền tải cho từng nhóm chức năng. Bốn loại thông điệp trong Registry đã được duyệt.

| Nhóm ví dụ | Độ tin cậy | Thứ tự cần giữ | Độ nhạy với trễ và cách xử lý |
| --- | --- | --- | --- |
| Đăng nhập, đổi bản đồ | Cần kết quả xác nhận | Theo phiên, theo lần chuyển | Chờ trạng thái hợp lệ trước khi nhận cập nhật thuộc bản đồ mới. |
| Giao dịch, thay đổi vật phẩm | Cần kết quả rõ ràng, tránh áp dụng hai lần | Theo giao dịch và phiên bản dữ liệu | Cần phản hồi kịp thời. Khi quá hạn, tra lại kết quả trước khi thử lại. |
| Yêu cầu dùng kỹ năng, kết quả chiến đấu | Phải đối chiếu với Server | Theo hành động và quan hệ phụ thuộc | Rất nhạy với độ trễ. Tách phản hồi hiển thị tạm thời khỏi xác nhận cuối. |
| Bản cập nhật vị trí độc lập | Có thể bỏ bản cũ nếu bản mới đủ để khôi phục | Chỉ nhận trạng thái mới hơn của cùng đối tượng trong cùng phiên | Rất nhạy với độ trễ. Không tích lũy các vị trí đã mất giá trị. |

## Ghi log và đo hiệu năng — Proposed

Đề xuất ghi loại thông điệp, chiều gửi, kích thước, số lượng, thời gian xếp hàng, xử lý và kết quả. Dùng mã đối chiếu tạm thời cho mẫu cần truy vết. Tổng hợp theo cửa sổ thời gian, giới hạn tần suất lấy mẫu và đo chi phí thu thập. Tránh ghi nội dung thông điệp, thông tin định danh và bí mật.

**Performance Monitor** có thể là một màn hình trong Server Manager để xem độ trễ, hàng đợi, tải Server và lỗi theo thời gian và loại thông điệp. Chưa duyệt phạm vi, giao diện hoặc cách truyền số liệu. Giao tiếp quản trị thuộc phạm vi riêng của [Server Manager](../10-Decisions/ADR-004.md).

Xem [chỉ số và phương pháp đo](../08-Testing/Performance/NetworkMetrics.md), [kế hoạch đánh giá UDP](UDP-Migration-Plan.md) và [quy tắc bảo mật](../06-Security/README.md).

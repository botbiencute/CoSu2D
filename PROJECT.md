# CoChanNhan2D

- Tên hiển thị tiếng Việt là **Cổ Chân Nhân 2D**.
- Chủ dự án đã đổi tên từ `CoSu2D` thành `CoChanNhan2D` và chủ động đặt [repository GitHub](https://github.com/botbiencute/CoChanNhan2D) ở chế độ **Public**.

## Thông tin dự án

- Game nhập vai tu luyện cổ sư 2D, góc nhìn đi ngang (side-scrolling).
- Client dùng Unity 6.7 LTS (6000.7.1f1), mẫu Universal 2D và ngôn ngữ C#.
- Game Server dùng C# và .NET 10 LTS, chạy độc lập với Unity Engine. Ưu tiên C# xuyên suốt hệ thống.
- Server Manager dùng C# và .NET 10 LTS trên Windows. Giao diện WPF theo kiến trúc MVVM, mở rộng theo từng module và hướng tới quản lý nhiều Server. Game Server không phụ thuộc vào WPF.
- Hệ quản trị cơ sở dữ liệu chính thức là PostgreSQL theo [ADR-005](Docs/10-Decisions/ADR-005.md). Chưa chọn phiên bản hoặc ORM.
- Phát triển ban đầu trên Windows. Client ưu tiên Windows PC, hướng tới Android và iOS. Game Server hướng tới triển khai trên Linux sau này.
- Máy phát triển dùng Intel Core i5 dòng U thế hệ 8, RAM 16 GB.
- Mục tiêu là có bản thử nghiệm chơi được trong khoảng 1 tháng.

## Định hướng thiết kế

- Gameplay dễ hiểu, dễ tiếp cận. Bản đồ dễ ghi nhớ.
- Tham khảo cơ chế di chuyển và cách tổ chức bản đồ đơn giản của *Ngọc Rồng Online*.
- Tham khảo không khí tu luyện cổ sư của *Cổ Tiên Lộ* và tác phẩm *Cổ Chân Nhân*.
- Xây dựng thế giới, nhân vật, cốt truyện và tài nguyên riêng.

## Định hướng Online

- CoChanNhan2D là game Online ngay từ đầu, theo mô hình Client và Server.
- Game Client và Game Server dùng TCP trong giai đoạn đầu theo [ADR-006](Docs/10-Decisions/ADR-006-Network-Protocol.md). Theo [ADR-007](Docs/10-Decisions/ADR-007-Network-Library.md), dự án xây dựng lớp giao tiếp riêng bằng `System.Net.Sockets`, chưa dùng framework mạng bên ngoài.
- Client dùng `TcpClient`, Server dùng `TcpListener` và `TcpClient`. Hai phía đọc ghi qua `NetworkStream` với `async/await`. Chưa triển khai hoặc kiểm thử tương thích giữa Unity và .NET 10.
- Theo [ADR-008](Docs/10-Decisions/ADR-008-Data-Serialization.md), Game Client và Game Server dùng MessagePack cho nội dung thông điệp. Dùng JSON cho tệp cấu hình phù hợp, dữ liệu thử, báo cáo hiệu năng, nhật ký kỹ thuật có cấu trúc và dữ liệu cần đọc hoặc sửa thủ công.
- [Tuần tự hóa](Docs/05-Network/SerializationStrategy.md) tách khỏi gameplay và truyền tải. Chưa chọn thư viện tuần tự hóa, phiên bản cụ thể hoặc cách giao tiếp của Server Manager với Game Server.
- [Giao thức gameplay v1](Docs/05-Network/README.md) dùng [Base Header 8 byte](Docs/05-Network/PacketStructure.md), `Version = 1`, `Flags = 0`. Hai số nhiều byte trong Header dùng big-endian. Mỗi khung có đúng một giá trị MessagePack, không có Extended Header, không nén. Tách Framing khỏi tuần tự hóa.
- Kiểm tra Hello trước đăng nhập, giới hạn theo ngữ cảnh, dùng Ping/Pong sau Hello. Khi mất kết nối, chỉ tự thử lại với lỗi có thể tạm thời. Xác thực và đồng bộ lại từ Server, không tự phát lại thao tác. [Mốc thử](Docs/05-Network/ServerAdminTrialSettings.md) và [kịch bản kiểm thử](Docs/08-Testing/Performance/BenchmarkPlan.md) là đề xuất, chưa có số đo.
- Theo [ADR-010](Docs/10-Decisions/ADR-010-MessageId.md), quản lý `MessageId` tập trung trong [Message Registry](Docs/05-Network/MessageRegistry.md) theo [nhóm chức năng và loại thông điệp](Docs/05-Network/MessageIdStrategy.md). Giữ lịch sử theo [vòng đời mã](Docs/05-Network/MessageLifecycle.md). Chưa cấp mã cụ thể hoặc thêm trường `MessageType` vào Header.
- [Kiến trúc mạng](Docs/05-Network/NetworkStrategy.md) tách truyền tải khỏi gameplay và định nghĩa thông điệp. Game Server xác nhận trạng thái cuối cùng. Chỉ bổ sung UDP sau khi đo, kiểm thử, được chủ dự án duyệt và lập ADR mới.
- Phát triển Server Admin trước để kiểm thử nội bộ bằng nhân vật Admin. Ban đầu chỉ có một tài khoản Admin, về sau có thể cấp quyền cho thêm tài khoản kiểm thử.
- Chỉ người được phép mới được truy cập. Mục tiêu ban đầu là chỉ máy tính chính truy cập được. Server Admin không xuất hiện trong danh sách máy chủ của người chơi thông thường.
- Các máy chủ chính thức như Server 1 và Server 2 sẽ được phát triển và triển khai sau.

Xem [ADR-001](Docs/10-Decisions/ADR-001.md) về lý do ưu tiên Server Admin, [ADR-003](Docs/10-Decisions/ADR-003.md) về công nghệ Game Server và [ADR-004](Docs/10-Decisions/ADR-004.md) về Server Manager. Cách chia hệ thống thành bốn thành phần vẫn là đề xuất. Cập nhật [tài liệu](Docs/README.md) theo từng giai đoạn, cùng với tiến độ phát triển chức năng.

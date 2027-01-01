# Tiến độ CoChanNhan2D

## Trạng thái hiện tại

Cập nhật 2027-01-02. Đã ghi nhận đủ sáu quyết định **Approved** cho [giao thức gameplay v1, bước 9.1.9.3–9.1.9.8](Docs/05-Network/README.md). Chưa cài cơ sở dữ liệu, tạo project .NET hoặc triển khai mạng, gameplay, Server Admin, Server Manager.

## Công việc đã hoàn thành

- Cài đặt Unity, VS Code, Git và GitHub Desktop.
- Cài đặt Codex và Claude Code.
- Tạo dự án Unity từ mẫu Universal 2D.
- Khởi tạo Git, cấu hình `.gitignore` và đưa dự án lên [GitHub](https://github.com/botbiencute/CoChanNhan2D). Đã cập nhật tên dự án và quy tắc làm việc với repository Public.
- Tạo 5 tài liệu gốc dùng chung cho Codex và Claude Code, [mục lục với 14 nhóm tài liệu](Docs/README.md) và [ADR-001](Docs/10-Decisions/ADR-001.md) cho quyết định bước 9.1.
- Ghi nhận [phân tích tĩnh DragonBoy250 PC](Docs/13-ReferenceResearch/DragonBoy-PC-Analysis.md). Các hướng nghiên cứu vẫn ở trạng thái `Proposed`.
- Đã lập [chiến lược mạng](Docs/05-Network/NetworkStrategy.md), [kế hoạch đánh giá UDP](Docs/05-Network/UDP-Migration-Plan.md) và [bộ tài liệu kiểm thử hiệu năng](Docs/08-Testing/README.md).

## Công việc đang thực hiện

Không có triển khai đang chạy. [ADR-009](Docs/10-Decisions/ADR-009-Packet-Structure.md) còn thiếu mô tả lịch sử các phương án A–D. Quyết định chọn E đã được xác nhận.

## Công việc tiếp theo

**Proposed — Bước 9.1.10, kiến trúc và tổ chức mã nguồn.** Chưa thực hiện.

## Các quyết định đã thống nhất

- Làm game nhập vai tu luyện cổ sư 2D đi ngang, ưu tiên Windows PC.
- Client dùng Unity 6.7 LTS và C#. Game Server dùng C# và .NET 10 LTS, độc lập với Unity Engine. Ưu tiên C# xuyên suốt hệ thống.
- Server Manager dùng C# và .NET 10 LTS trên Windows, giao diện WPF theo MVVM. Thiết kế mở rộng theo module và hướng tới quản lý nhiều Server. Game Server không phụ thuộc vào WPF.
- [PostgreSQL](Docs/10-Decisions/ADR-005.md) là hệ quản trị cơ sở dữ liệu chính thức của game.
- [ADR-006 đến ADR-010](Docs/10-Decisions/README.md) giữ TCP trước, lớp giao tiếp riêng dùng `System.Net.Sockets` và `async/await`, MessagePack cho Payload, JSON theo mục đích, Base Header 8 byte và [Message Registry](Docs/05-Network/MessageRegistry.md) tập trung. Game Server xác nhận trạng thái cuối cùng. Chỉ bổ sung UDP sau khi đo, kiểm thử, được duyệt và có ADR mới.
- [ADR-011](Docs/10-Decisions/ADR-011-Protocol-Version.md) kiểm tra Hello trước đăng nhập. [ADR-012](Docs/10-Decisions/ADR-012-Message-Limits.md) lấy giới hạn nhỏ nhất đang áp dụng. [ADR-013](Docs/10-Decisions/ADR-013-TCP-Framing.md) chốt cách đóng khung, hàng đợi và phân loại lỗi.
- [ADR-014](Docs/10-Decisions/ADR-014-Heartbeat.md) dùng Ping/Pong và thời hạn độc lập. [ADR-015](Docs/10-Decisions/ADR-015-Reconnection.md) yêu cầu xác thực, đồng bộ lại, không phát lại hành động. [ADR-016](Docs/10-Decisions/ADR-016-Compression.md) tắt nén toàn bộ gameplay v1.
- Phát triển ban đầu trên Windows, hướng tới triển khai Game Server trên Linux sau này.
- Không đưa logic quản trị đặc quyền hoặc thông tin bí mật vào thư viện dùng chung với Client.
- Hướng tới bản thử nghiệm chơi được trong khoảng 1 tháng.
- Online ngay từ đầu theo mô hình Client và Server. Ưu tiên Server Admin, ban đầu có một tài khoản Admin và nhân vật Admin để kiểm thử. Sau này có thể cấp quyền cho thêm tài khoản kiểm thử.
- Server Admin chỉ dành cho người được phép. Mục tiêu ban đầu là chỉ máy tính chính truy cập được. Không hiển thị Server Admin trong danh sách máy chủ của người chơi thông thường. Phát triển và triển khai Server 1, Server 2 sau.
- Cập nhật tài liệu theo từng giai đoạn, cùng với chức năng tương ứng.

## Chưa quyết định

- Cách chia `CoChanNhan2D.Client`, `CoChanNhan2D.Server`, `CoChanNhan2D.Manager` và `CoChanNhan2D.Shared` vẫn là `Proposed`.
- Chưa chọn phiên bản PostgreSQL hoặc ORM, chưa thiết kế bảng và ERD. Npgsql, pgAdmin và tên cơ sở dữ liệu cho từng môi trường vẫn là `Proposed`.
- [Mốc thử trên Server Admin](Docs/05-Network/ServerAdminTrialSettings.md), [ca kiểm thử V1–C1](Docs/08-Testing/Performance/BenchmarkPlan.md) và mở rộng Header giai đoạn 2–4 vẫn là `Proposed`. Chưa chọn cấu hình phát hành, build tối thiểu hoặc chính sách xử lý phiên cũ.
- Chưa cấp mã cụ thể cho Hello, Ping, Pong hay thông điệp khác. Tự động kiểm tra Registry, sinh tài liệu từ nguồn chung và tích hợp CI/CD là `Proposed`.
- Chưa chọn thư viện và phiên bản tuần tự hóa, cơ chế mã hóa hoặc cấu trúc thư mục mã nguồn. Chưa duyệt UDP, hỗ trợ nhiều giao thức, tự phục hồi phiên bằng token hay thử nén.
- Performance Monitor cho Server Manager, Client mô phỏng không đồ họa, kế hoạch và ngưỡng kiểm thử vẫn là `Proposed`.
- Thư viện giao diện bổ sung, phong cách và bố cục Server Manager, giao thức giao tiếp giữa Server Manager và Game Server.
- Cách khởi động Server và kiến trúc triển khai chính thức.
- Cách giới hạn truy cập Server Admin, phân quyền chi tiết và chức năng GM.
- Cốt truyện và thiết kế chi tiết các hệ thống gameplay.

## File đã thay đổi gần nhất

- Tạo ADR-011 đến ADR-016 và ServerAdminTrialSettings.md. Cập nhật ADR-010, các [tài liệu mạng](Docs/05-Network/README.md), [kiểm thử](Docs/08-Testing/README.md), mục lục, PROJECT.md và PROGRESS.md.

## Kiểm tra và lỗi chưa giải quyết

- Thư mục gốc Git và remote `origin` khớp tên mới. Product Name của Unity là `CoChanNhan2D`, khác tên hiển thị tiếng Việt `Cổ Chân Nhân 2D`. Chưa thay đổi cấu hình.
- Đã đối chiếu tài liệu với ADR-006 đến ADR-010. Chưa chạy các ca giao thức, thử tương thích Unity và .NET 10, tạo Client mô phỏng hay chạy benchmark. Chưa có số đo hoặc cam kết sức tải.
- Chưa kiểm thử gameplay trong Unity, kết nối hoặc quyền truy cập Server Admin.

## Hướng dẫn tiếp quản cho AI tiếp theo

1. Đọc [quy tắc](AGENTS.md), [thông tin dự án](PROJECT.md) và tài liệu này.
2. Tra ADR-006 đến ADR-016 và quy trình Message Registry. Giữ các mốc thử tách khỏi chính sách v1. Giao tiếp Manager–Server sẽ được quyết định riêng.
3. Phân biệt quyết định đã duyệt với phần đã triển khai. Cập nhật tiến độ sau mỗi nhiệm vụ có thay đổi.

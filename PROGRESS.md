# Tiến độ CoChanNhan2D

## Trạng thái hiện tại

Cập nhật 2027-01-01. Dự án mang tên CoChanNhan2D (Cổ Chân Nhân 2D). [Repository GitHub](https://github.com/botbiencute/CoChanNhan2D) được chủ dự án đặt ở chế độ **Public**. Bước 9.1.6 đã chốt TCP cho giai đoạn đầu theo [ADR-006](Docs/10-Decisions/ADR-006-Network-Protocol.md). Chưa cài cơ sở dữ liệu, tạo project .NET hay triển khai gameplay, Server Admin và Server Manager.

## Công việc đã hoàn thành

- Cài đặt Unity, VS Code, Git và GitHub Desktop.
- Cài đặt Codex và Claude Code.
- Tạo dự án Unity từ mẫu Universal 2D.
- Khởi tạo Git, cấu hình `.gitignore` và đưa dự án lên GitHub. Đã cập nhật tên dự án và quy tắc làm việc với repository Public.
- Tạo 5 tài liệu gốc dùng chung cho Codex và Claude Code, [mục lục với 14 nhóm tài liệu](Docs/README.md) và [ADR-001](Docs/10-Decisions/ADR-001.md) cho quyết định bước 9.1.
- Ghi nhận [phân tích tĩnh DragonBoy250 PC](Docs/13-ReferenceResearch/DragonBoy-PC-Analysis.md). Các hướng nghiên cứu vẫn ở trạng thái `Proposed`.
- Đã lập [chiến lược mạng](Docs/05-Network/NetworkStrategy.md), [kế hoạch đánh giá UDP](Docs/05-Network/UDP-Migration-Plan.md) và [bộ tài liệu kiểm thử hiệu năng](Docs/08-Testing/README.md).

## Công việc đang thực hiện

Không có công việc đang làm dở.

## Công việc tiếp theo

Cùng chủ dự án lựa chọn framework và thư viện mạng cho Game Client và Game Server.

## Các quyết định đã thống nhất

- Làm game nhập vai tu luyện cổ sư 2D đi ngang, ưu tiên Windows PC.
- Client dùng Unity 6.7 LTS và C#. Game Server dùng C# và .NET 10 LTS, độc lập với Unity Engine. Ưu tiên C# xuyên suốt hệ thống.
- Server Manager dùng C# và .NET 10 LTS trên Windows, giao diện WPF theo MVVM. Thiết kế mở rộng theo module và hướng tới quản lý nhiều Server. Game Server không phụ thuộc vào WPF.
- [PostgreSQL](Docs/10-Decisions/ADR-005.md) là hệ quản trị cơ sở dữ liệu chính thức của game.
- Phương án E dùng TCP trước, tách truyền tải khỏi gameplay để có thể bổ sung UDP. Chỉ bổ sung sau khi đo, kiểm thử, được chủ dự án duyệt và lập ADR mới. Game Server xác nhận trạng thái gameplay.
- Phát triển ban đầu trên Windows, hướng tới triển khai Game Server trên Linux sau này.
- Không đưa logic quản trị đặc quyền hoặc thông tin bí mật vào thư viện dùng chung với Client.
- Hướng tới bản thử nghiệm chơi được trong khoảng 1 tháng.
- Online ngay từ đầu theo mô hình Client và Server. Ưu tiên Server Admin, ban đầu có một tài khoản Admin và nhân vật Admin để kiểm thử. Sau này có thể cấp quyền cho thêm tài khoản kiểm thử.
- Server Admin chỉ dành cho người được phép. Mục tiêu ban đầu là chỉ máy tính chính truy cập được. Không hiển thị Server Admin trong danh sách máy chủ của người chơi thông thường. Phát triển và triển khai Server 1, Server 2 sau.
- Cập nhật tài liệu theo từng giai đoạn, cùng với chức năng tương ứng.

## Chưa quyết định

- Cách chia `CoChanNhan2D.Client`, `CoChanNhan2D.Server`, `CoChanNhan2D.Manager` và `CoChanNhan2D.Shared` vẫn là `Proposed`.
- Chưa chọn phiên bản PostgreSQL hoặc ORM, chưa thiết kế bảng và ERD. Npgsql, pgAdmin và tên cơ sở dữ liệu cho từng môi trường vẫn là `Proposed`.
- Framework, thư viện mạng và cấu trúc thư mục mã nguồn chi tiết. Chưa phê duyệt triển khai UDP.
- Performance Monitor cho Server Manager, Client mô phỏng không đồ họa, kế hoạch và ngưỡng kiểm thử vẫn là `Proposed`.
- Thư viện giao diện bổ sung, phong cách và bố cục Server Manager, giao thức giao tiếp giữa Server Manager và Game Server.
- Cách khởi động Server và kiến trúc triển khai chính thức.
- Cách giới hạn truy cập Server Admin, phân quyền chi tiết và chức năng GM.
- Cốt truyện và thiết kế chi tiết các hệ thống gameplay.

## File đã thay đổi gần nhất

- Tạo ADR-006, hai tài liệu [mạng](Docs/05-Network/README.md) và bốn tài liệu [hiệu năng](Docs/08-Testing/README.md).
- Cập nhật AGENTS.md, PROJECT.md, PROGRESS.md, ADR-001, ADR-003 và các mục lục chung, mạng, kiểm thử, [quyết định](Docs/10-Decisions/README.md).

## Kiểm tra và lỗi chưa giải quyết

- Thư mục gốc Git và remote `origin` khớp tên mới. Product Name của Unity là `CoChanNhan2D`, khác tên hiển thị tiếng Việt `Cổ Chân Nhân 2D`. Chưa thay đổi cấu hình.
- Đã kiểm tra liên kết và phạm vi tài liệu bước 9.1.6. Chưa triển khai TCP hoặc UDP, tạo Client mô phỏng hay chạy benchmark. Chưa có số đo hoặc cam kết sức tải.
- Chưa kiểm thử gameplay trong Unity, kết nối hoặc quyền truy cập Server Admin.

## Hướng dẫn tiếp quản cho AI tiếp theo

1. Đọc [quy tắc](AGENTS.md), [thông tin dự án](PROJECT.md) và tài liệu này.
2. Đối chiếu [ADR-006](Docs/10-Decisions/ADR-006-Network-Protocol.md), [chiến lược mạng](Docs/05-Network/NetworkStrategy.md) và [nền tảng Game Server](Docs/10-Decisions/ADR-003.md) khi đánh giá thư viện. Phân biệt kết nối Client–Server với kết nối Manager–Server.
3. Phân biệt quyết định đã duyệt với phần đã triển khai. Cập nhật tiến độ sau mỗi nhiệm vụ có thay đổi.

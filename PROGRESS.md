# Tiến độ CoChanNhan2D

## Trạng thái hiện tại

Cập nhật 2027-01-01. Dự án mang tên CoChanNhan2D (Cổ Chân Nhân 2D). [Repository GitHub](https://github.com/botbiencute/CoChanNhan2D) được chủ dự án đặt ở chế độ **Public**. Bước 9.1.5 đã chốt PostgreSQL theo [ADR-005](Docs/10-Decisions/ADR-005.md). Chưa cài cơ sở dữ liệu, tạo project .NET hay triển khai gameplay, Server Admin và Server Manager.

## Công việc đã hoàn thành

- Cài đặt Unity, VS Code, Git và GitHub Desktop.
- Cài đặt Codex và Claude Code.
- Tạo dự án Unity từ mẫu Universal 2D.
- Khởi tạo Git, cấu hình `.gitignore` và đưa dự án lên GitHub. Đã cập nhật tên dự án và quy tắc làm việc với repository Public.
- Tạo 5 tài liệu gốc dùng chung cho Codex và Claude Code, [mục lục với 14 nhóm tài liệu](Docs/README.md) và [ADR-001](Docs/10-Decisions/ADR-001.md) cho quyết định bước 9.1.
- Ghi nhận [phân tích tĩnh DragonBoy250 PC](Docs/13-ReferenceResearch/DragonBoy-PC-Analysis.md). Các hướng nghiên cứu vẫn ở trạng thái `Proposed`.

## Công việc đang thực hiện

Không có công việc đang làm dở.

## Công việc tiếp theo

**Bước 9.1.6** — Cùng người dùng lựa chọn giao thức mạng và công nghệ giao tiếp giữa Game Client và Game Server.

## Các quyết định đã thống nhất

- Làm game nhập vai tu luyện cổ sư 2D đi ngang, ưu tiên Windows PC.
- Client dùng Unity 6.7 LTS và C#. Game Server dùng C# và .NET 10 LTS, độc lập với Unity Engine. Ưu tiên C# xuyên suốt hệ thống.
- Server Manager dùng C# và .NET 10 LTS trên Windows, giao diện WPF theo MVVM. Thiết kế mở rộng theo module và hướng tới quản lý nhiều Server. Game Server không phụ thuộc vào WPF.
- PostgreSQL là hệ quản trị cơ sở dữ liệu chính thức của game.
- Phát triển ban đầu trên Windows, hướng tới triển khai Game Server trên Linux sau này.
- Không đưa logic quản trị đặc quyền hoặc thông tin bí mật vào thư viện dùng chung với Client.
- Hướng tới bản thử nghiệm chơi được trong khoảng 1 tháng.
- Online ngay từ đầu theo mô hình Client và Server. Ưu tiên Server Admin, ban đầu có một tài khoản Admin và nhân vật Admin để kiểm thử. Sau này có thể cấp quyền cho thêm tài khoản kiểm thử.
- Server Admin chỉ dành cho người được phép. Mục tiêu ban đầu là chỉ máy tính chính truy cập được. Không hiển thị Server Admin trong danh sách máy chủ của người chơi thông thường. Phát triển và triển khai Server 1, Server 2 sau.
- Cập nhật tài liệu theo từng giai đoạn, cùng với chức năng tương ứng.

## Chưa quyết định

- Cách chia `CoChanNhan2D.Client`, `CoChanNhan2D.Server`, `CoChanNhan2D.Manager` và `CoChanNhan2D.Shared` vẫn là `Proposed`.
- Chưa chọn phiên bản PostgreSQL hoặc ORM, chưa thiết kế bảng và ERD. Npgsql, pgAdmin và tên cơ sở dữ liệu cho từng môi trường vẫn là `Proposed`.
- Framework mạng, giao thức mạng và cấu trúc thư mục mã nguồn chi tiết.
- Thư viện giao diện bổ sung, phong cách và bố cục Server Manager, giao thức giao tiếp giữa Server Manager và Game Server.
- Cách khởi động Server và kiến trúc triển khai chính thức.
- Cách giới hạn truy cập Server Admin, phân quyền chi tiết và chức năng GM.
- Cốt truyện và thiết kế chi tiết các hệ thống gameplay.

## File đã thay đổi gần nhất

- Tạo [ADR-005](Docs/10-Decisions/ADR-005.md). Cập nhật [danh mục quyết định](Docs/10-Decisions/README.md), ADR-001, ADR-003, ADR-004 và [mục lục cơ sở dữ liệu](Docs/04-Database/README.md).
- Cập nhật AGENTS.md, PROJECT.md, GAME_DESIGN.md, PROGRESS.md, [mục lục chung](Docs/README.md), [tổng quan](Docs/00-Overview/README.md) và [tài liệu tham khảo](Docs/13-ReferenceResearch/README.md).

## Kiểm tra và lỗi chưa giải quyết

- Thư mục gốc Git và remote `origin` khớp tên mới. Product Name của Unity là `CoChanNhan2D`, khác tên hiển thị tiếng Việt `Cổ Chân Nhân 2D`. Chưa thay đổi cấu hình.
- Đã kiểm tra tên dự án và liên kết nội bộ. Chưa kiểm thử PostgreSQL, Server Manager hoặc Game Server.
- Chưa kiểm thử gameplay trong Unity, kết nối hoặc quyền truy cập Server Admin.

## Hướng dẫn tiếp quản cho AI tiếp theo

1. Đọc [quy tắc](AGENTS.md), [thông tin dự án](PROJECT.md) và tài liệu này.
2. Khi thảo luận bước 9.1.6, xem [mục lục mạng](Docs/05-Network/README.md), [ADR-001](Docs/10-Decisions/ADR-001.md) và [ADR-003](Docs/10-Decisions/ADR-003.md). Phân biệt kết nối Client–Server với kết nối Manager–Server.
3. Phân biệt quyết định đã duyệt với phần đã triển khai. Cập nhật tiến độ sau mỗi nhiệm vụ có thay đổi.

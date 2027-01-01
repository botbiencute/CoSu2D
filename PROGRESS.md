# Tiến độ CoSu2D

## Trạng thái hiện tại

Cập nhật 2027-01-01. Bước 9.1.4 đã chốt công nghệ Server Manager trong [ADR-004](Docs/10-Decisions/ADR-004.md). Chưa tạo project .NET, chưa triển khai Server Manager, gameplay, Server Admin hoặc cơ sở dữ liệu.

## Công việc đã hoàn thành

- Cài đặt Unity, VS Code, Git và GitHub Desktop.
- Cài đặt Codex và Claude Code.
- Tạo dự án Unity từ mẫu Universal 2D.
- Khởi tạo Git, cấu hình `.gitignore` và đưa dự án lên GitHub ở chế độ riêng tư.
- Tạo 5 tài liệu gốc dùng chung cho Codex và Claude Code, [mục lục với 14 nhóm tài liệu](Docs/README.md) và [ADR-001](Docs/10-Decisions/ADR-001.md) cho quyết định bước 9.1.
- Ghi nhận [phân tích tĩnh DragonBoy250 PC](Docs/13-ReferenceResearch/DragonBoy-PC-Analysis.md). Các hướng nghiên cứu vẫn ở trạng thái `Proposed`.

## Công việc đang thực hiện

Không có công việc đang làm dở.

## Công việc tiếp theo

Cùng người dùng lựa chọn công nghệ cơ sở dữ liệu cho CoSu2D.

## Các quyết định đã thống nhất

- Làm game nhập vai tu luyện cổ sư 2D đi ngang, ưu tiên Windows PC.
- Client dùng Unity 6.7 LTS và C#. Game Server dùng C# và .NET 10 LTS, độc lập với Unity Engine. Ưu tiên C# xuyên suốt hệ thống.
- Server Manager dùng C# và .NET 10 LTS trên Windows, giao diện WPF theo MVVM. Thiết kế mở rộng theo module và hướng tới quản lý nhiều Server. Game Server không phụ thuộc vào WPF.
- Phát triển ban đầu trên Windows, hướng tới triển khai Game Server trên Linux sau này.
- Không đưa logic quản trị đặc quyền hoặc thông tin bí mật vào thư viện dùng chung với Client.
- Hướng tới bản thử nghiệm chơi được trong khoảng 1 tháng.
- Online ngay từ đầu theo mô hình Client và Server. Ưu tiên Server Admin, ban đầu có một tài khoản Admin và nhân vật Admin để kiểm thử. Sau này có thể cấp quyền cho thêm tài khoản kiểm thử.
- Server Admin chỉ dành cho người được phép. Mục tiêu ban đầu là chỉ máy tính chính truy cập được. Không hiển thị Server Admin trong danh sách máy chủ của người chơi thông thường. Phát triển và triển khai Server 1, Server 2 sau.
- Cập nhật tài liệu theo từng giai đoạn, cùng với chức năng tương ứng.

## Chưa quyết định

- Cách chia `CoSu2D.Client`, `CoSu2D.Server`, `CoSu2D.Manager` và `CoSu2D.Shared` vẫn là `Proposed`.
- Công nghệ cơ sở dữ liệu, framework mạng, giao thức mạng và cấu trúc thư mục mã nguồn chi tiết.
- Thư viện giao diện bổ sung, phong cách và bố cục Server Manager, giao thức giao tiếp giữa Server Manager và Game Server.
- Cách khởi động Server và kiến trúc triển khai chính thức.
- Cách giới hạn truy cập Server Admin, phân quyền chi tiết và chức năng GM.
- Cốt truyện và thiết kế chi tiết các hệ thống gameplay.

## File đã thay đổi gần nhất

- Tạo [ADR-004](Docs/10-Decisions/ADR-004.md) và cập nhật [ADR-003](Docs/10-Decisions/ADR-003.md) để liên kết hai quyết định.
- Cập nhật [PROJECT.md](PROJECT.md), [PROGRESS.md](PROGRESS.md) và mục lục [chung](Docs/README.md), [kiến trúc](Docs/02-Architecture/README.md), [quyết định](Docs/10-Decisions/README.md).

## Kiểm tra và lỗi chưa giải quyết

- Đã kiểm tra UTF-8, liên kết nội bộ và tính nhất quán của quyết định bước 9.1.4. Chưa kiểm thử Server Manager, Game Server hoặc khả năng tương thích giữa Unity và .NET.
- Chưa kiểm thử gameplay trong Unity, kết nối hoặc quyền truy cập Server Admin.

## Hướng dẫn tiếp quản cho AI tiếp theo

1. Đọc [quy tắc](AGENTS.md), [thông tin dự án](PROJECT.md) và tài liệu này.
2. Khi thảo luận về cơ sở dữ liệu, đối chiếu [Game Server](Docs/10-Decisions/ADR-003.md) và [Server Manager](Docs/10-Decisions/ADR-004.md). Tra [mục lục](Docs/README.md) khi cần.
3. Phân biệt quyết định đã duyệt với phần đã triển khai. Cập nhật tiến độ sau mỗi nhiệm vụ có thay đổi.

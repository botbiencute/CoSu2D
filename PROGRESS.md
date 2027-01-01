# Tiến độ CoSu2D

## Trạng thái hiện tại

Cập nhật 2027-01-01. Đã ghi nhận quyết định bước 9.1 và hoàn thành cấu trúc tài liệu. Chưa triển khai gameplay, Server Admin hoặc cơ sở dữ liệu.

## Công việc đã hoàn thành

- Cài đặt Unity, VS Code, Git và GitHub Desktop.
- Cài đặt Codex và Claude Code.
- Tạo dự án Unity từ mẫu Universal 2D.
- Khởi tạo Git, cấu hình `.gitignore` và đưa dự án lên GitHub ở chế độ riêng tư.
- Tạo 5 tài liệu gốc dùng chung cho Codex và Claude Code. Bổ sung [mục lục với 13 nhóm tài liệu](Docs/README.md) và [ADR-001](Docs/10-Decisions/ADR-001.md).

## Công việc đang thực hiện

Không có công việc đang làm dở.

## Công việc tiếp theo

Tiếp tục thảo luận thiết kế game với người dùng. Đề xuất làm rõ phạm vi kiểm thử đầu tiên trên Server Admin và yêu cầu truy cập từ máy tính chính trước khi chọn giải pháp kỹ thuật.

## Các quyết định đã thống nhất

- Làm game nhập vai tu luyện cổ sư 2D đi ngang, ưu tiên Windows PC.
- Hướng tới bản thử nghiệm chơi được trong khoảng 1 tháng.
- Online ngay từ đầu theo mô hình Client và Server. Ưu tiên Server Admin, ban đầu có một tài khoản Admin và nhân vật Admin để kiểm thử. Sau này có thể cấp quyền cho thêm tài khoản kiểm thử.
- Server Admin chỉ dành cho người được phép. Mục tiêu ban đầu là chỉ máy tính chính truy cập được. Không hiển thị Server Admin trong danh sách máy chủ của người chơi thông thường. Phát triển và triển khai Server 1, Server 2 sau.
- Cập nhật tài liệu theo từng giai đoạn, cùng với chức năng tương ứng.

## Chưa quyết định

- Công nghệ Server, framework mạng, cơ sở dữ liệu, giao thức, cách khởi động Server và kiến trúc triển khai chính thức.
- Cách giới hạn truy cập Server Admin, phân quyền chi tiết và chức năng GM.
- Cốt truyện và thiết kế chi tiết các hệ thống gameplay.

## File đã thay đổi gần nhất

- Đã sửa [AGENTS.md](AGENTS.md), [PROJECT.md](PROJECT.md), [GAME_DESIGN.md](GAME_DESIGN.md) và [PROGRESS.md](PROGRESS.md).
- Đã tạo [Docs/README.md](Docs/README.md), 13 file README của từng nhóm và [ADR-001](Docs/10-Decisions/ADR-001.md).

## Kiểm tra và lỗi chưa giải quyết

- Đã kiểm tra UTF-8, liên kết nội bộ, cấu trúc thư mục và tính nhất quán của quyết định Online. Không phát hiện lỗi tài liệu.
- Chưa kiểm thử gameplay trong Unity, kết nối hoặc quyền truy cập Server Admin.

## Hướng dẫn tiếp quản cho AI tiếp theo

1. Đọc [quy tắc](AGENTS.md), [thông tin dự án](PROJECT.md) và tài liệu này.
2. Xem [ADR-001](Docs/10-Decisions/ADR-001.md) và phần liên quan trong [thiết kế game](GAME_DESIGN.md). Tra [mục lục](Docs/README.md) khi cần.
3. Phân biệt quyết định đã duyệt với phần đã triển khai. Cập nhật tiến độ sau mỗi nhiệm vụ có thay đổi.

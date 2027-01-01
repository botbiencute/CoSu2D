# Quyết định thiết kế và kỹ thuật

Lưu lịch sử và lý do của các quyết định để người tiếp quản hiểu bối cảnh.

## Nội dung lưu tại đây

Architecture Decision Record (ADR) và quyết định thiết kế quan trọng, gồm bối cảnh, các phương án đã cân nhắc, lý do lựa chọn, ưu điểm, nhược điểm và hệ quả.

## Khi nào cần tạo hoặc cập nhật

Lập ADR khi có quyết định kiến trúc quan trọng. Khi thay thế quyết định, giữ bản cũ, ghi lý do, đánh dấu `Superseded` và liên kết đến bản mới.

## Quyết định đã ghi nhận

- [ADR-001 — Phát triển Online ngay từ đầu, ưu tiên Server Admin](ADR-001.md) — Approved.
- [ADR-003 — Chọn C# và .NET 10 LTS cho Game Server](ADR-003.md) — Approved về công nghệ. Cách chia bốn thành phần vẫn là Proposed.
- [ADR-004 — Chọn WPF và MVVM cho Server Manager](ADR-004.md) — Approved. Ứng dụng dùng C# và .NET 10 LTS trên Windows.
- [ADR-005 — Chọn PostgreSQL cho CoChanNhan2D](ADR-005.md) — Approved về hệ quản trị cơ sở dữ liệu. Công cụ và tên cơ sở dữ liệu theo môi trường vẫn là Proposed.
- [ADR-006 — Dùng TCP trước, đánh giá UDP sau](ADR-006-Network-Protocol.md) — Approved cho Game Client và Game Server. Việc bổ sung UDP chưa được duyệt.

[Trở về mục lục tài liệu](../README.md)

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
- [ADR-007 — Xây dựng lớp giao tiếp TCP bằng System.Net.Sockets](ADR-007-Network-Library.md) — Approved cho Game Client và Game Server. Chưa triển khai hoặc kiểm thử.
- [ADR-008 — Chọn MessagePack và JSON theo mục đích sử dụng](ADR-008-Data-Serialization.md) — Approved về định dạng và nguyên tắc. Chưa chọn thư viện hoặc phiên bản cụ thể.
- [ADR-009 — Header TCP linh hoạt theo giai đoạn](ADR-009-Packet-Structure.md) — Approved cho cấu trúc cơ sở và giai đoạn 1. Giai đoạn 2–4 vẫn là Proposed.
- [ADR-010 — Quản lý MessageId tập trung theo nhóm và vòng đời](ADR-010-MessageId.md) — Approved về quản lý và phân loại. Chưa cấp mã cụ thể. Tự động hóa vẫn là Proposed.

## Giao thức gameplay v1 · 2027-01-02

- [ADR-011 — Kiểm tra tương thích trước khi đăng nhập](ADR-011-Protocol-Version.md) — Approved.
- [ADR-012 — Giới hạn kích thước theo ngữ cảnh](ADR-012-Message-Limits.md) — Approved.
- [ADR-013 — Đóng khung TCP, gửi nhận và xử lý lỗi](ADR-013-TCP-Framing.md) — Approved.
- [ADR-014 — Ping/Pong và thời hạn chờ](ADR-014-Heartbeat.md) — Approved.
- [ADR-015 — Kết nối lại và đồng bộ trạng thái](ADR-015-Reconnection.md) — Approved.
- [ADR-016 — Tắt nén dữ liệu gameplay trong v1](ADR-016-Compression.md) — Approved.

Chưa triển khai hoặc kiểm thử. [Mốc thử Server Admin](../05-Network/ServerAdminTrialSettings.md) và [kịch bản kiểm thử](../08-Testing/Performance/BenchmarkPlan.md) là **Proposed**.

[Trở về mục lục tài liệu](../README.md)

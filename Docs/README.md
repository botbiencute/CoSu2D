# Mục lục tài liệu CoChanNhan2D

## Bắt đầu tiếp quản

1. Đọc [quy tắc làm việc](../AGENTS.md), [thông tin dự án](../PROJECT.md) và [tiến độ hiện tại](../PROGRESS.md).
2. Xem phần liên quan trong [thiết kế game](../GAME_DESIGN.md). Tra [ADR-001](10-Decisions/ADR-001.md) về định hướng Online và Server Admin, [ADR-003](10-Decisions/ADR-003.md) về Game Server, [ADR-004](10-Decisions/ADR-004.md) về Server Manager và [ADR-005](10-Decisions/ADR-005.md) về PostgreSQL.
3. Về mạng, xem [ADR-006](10-Decisions/ADR-006-Network-Protocol.md) về giao thức, [ADR-007](10-Decisions/ADR-007-Network-Library.md) về thư viện TCP, [ADR-008](10-Decisions/ADR-008-Data-Serialization.md) về MessagePack và JSON, [ADR-009](10-Decisions/ADR-009-Packet-Structure.md) về cấu trúc thông điệp TCP.
4. Khi thêm hoặc thay đổi thông điệp, xem [ADR-010](10-Decisions/ADR-010-MessageId.md) và làm theo [Message Registry](05-Network/MessageRegistry.md).
5. Tra [sáu quyết định về giao thức v1](05-Network/README.md) từ ADR-011 đến ADR-016 và [kế hoạch kiểm thử](08-Testing/Performance/BenchmarkPlan.md).
6. Chọn nhóm bên dưới theo nhiệm vụ. Mỗi nhóm có mục lục riêng, chỉ đọc phần cần dùng.

## Tra cứu theo công việc

| Thư mục | Nội dung |
| --- | --- |
| [00-Overview](00-Overview/README.md) | Tổng quan và yêu cầu |
| [01-GameDesign](01-GameDesign/README.md) | Thiết kế game |
| [02-Architecture](02-Architecture/README.md) | Kiến trúc tổng thể |
| [03-GameSystems](03-GameSystems/README.md) | Kỹ thuật từng hệ thống game |
| [04-Database](04-Database/README.md) | Cơ sở dữ liệu |
| [05-Network](05-Network/README.md) | Chiến lược mạng Client–Server, cấu trúc thông điệp TCP, tuần tự hóa dữ liệu và kế hoạch đánh giá UDP |
| [06-Security](06-Security/README.md) | Bảo mật và quyền truy cập |
| [07-UI-UX](07-UI-UX/README.md) | Giao diện và trải nghiệm người chơi |
| [08-Testing](08-Testing/README.md) | Kiểm thử, đo hiệu năng mạng, benchmark và kiểm thử tải |
| [09-Deployment](09-Deployment/README.md) | Cài đặt, phát hành và vận hành |
| [10-Decisions](10-Decisions/README.md) | Quyết định thiết kế và kỹ thuật |
| [11-Handover](11-Handover/README.md) | Bàn giao dự án |
| [12-Changelog](12-Changelog/README.md) | Lịch sử phiên bản |
| [13-ReferenceResearch](13-ReferenceResearch/README.md) | Nghiên cứu sản phẩm tham khảo |

## Cách duy trì

Các nhóm bên trên mô tả nơi lưu tài liệu theo từng giai đoạn. Chỉ tạo tài liệu khi có nội dung cần ghi nhận. Thêm liên kết tương đối vào mục lục nhóm và dẫn tới bản gốc khi nhiều nhóm cùng sử dụng. Xem [quy tắc về trạng thái và bàn giao](../AGENTS.md) trước khi cập nhật.

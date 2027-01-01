# Kiến trúc tổng thể

Giải thích cách các phần của hệ thống phối hợp và phụ thuộc nhau.

- [ADR-001](../10-Decisions/ADR-001.md) — Mô hình Client và Server.
- [ADR-003](../10-Decisions/ADR-003.md) — Công nghệ Game Server đã duyệt và cách chia thành phần đang đề xuất.
- [ADR-004](../10-Decisions/ADR-004.md) — Kiến trúc MVVM của Server Manager và yêu cầu giữ Game Server độc lập với WPF.
- [Chiến lược mạng](../05-Network/NetworkStrategy.md) — Tách gameplay, thông điệp và truyền tải theo [ADR-006](../10-Decisions/ADR-006-Network-Protocol.md) và [ADR-007](../10-Decisions/ADR-007-Network-Library.md).
- [Chiến lược tuần tự hóa](../05-Network/SerializationStrategy.md) — Tách chuyển đổi dữ liệu khỏi gameplay và truyền tải theo [ADR-008](../10-Decisions/ADR-008-Data-Serialization.md).
- [Cấu trúc thông điệp TCP](../05-Network/PacketStructure.md) — Tách Framing khỏi tuần tự hóa theo [ADR-009](../10-Decisions/ADR-009-Packet-Structure.md).
- [Quản lý MessageId](../05-Network/MessageIdStrategy.md) — Nhận diện thông điệp độc lập với đường truyền theo [ADR-010](../10-Decisions/ADR-010-MessageId.md).

## Nội dung lưu tại đây

High-Level Architecture của Client và Server, quan hệ phụ thuộc giữa các module, Deployment Diagram và các mức C4 gồm System Context (Level 1), Container (Level 2), Component (Level 3), Code (Level 4 khi cần).

## Khi nào cần tạo hoặc cập nhật

Tạo khi đã thống nhất ranh giới hoặc trách nhiệm của các thành phần. Cập nhật khi kiến trúc, quan hệ phụ thuộc hoặc cách triển khai thay đổi.

[Trở về mục lục tài liệu](../README.md)

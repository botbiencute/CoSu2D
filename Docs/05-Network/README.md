# Mạng và giao tiếp Client–Server

Giúp hai phía hiểu thống nhất cách kết nối và trao đổi dữ liệu.

## Giao thức gameplay v1

Cập nhật 2027-01-02 · **Approved** về chính sách, chưa triển khai hoặc kiểm thử.

| Bước | Quyết định | Nội dung cần tra |
| --- | --- | --- |
| 9.1.9.3 | [ADR-011](../10-Decisions/ADR-011-Protocol-Version.md) | Hello, bản game, giao thức và nội dung bắt buộc |
| 9.1.9.4 | [ADR-012](../10-Decisions/ADR-012-Message-Limits.md) | Giới hạn theo trạng thái, mã và trần toàn cục |
| 9.1.9.5 | [ADR-013](../10-Decisions/ADR-013-TCP-Framing.md) | [Khung v1 và xử lý lỗi](PacketStructure.md), [hàng đợi và luồng Unity](NetworkStrategy.md) |
| 9.1.9.6 | [ADR-014](../10-Decisions/ADR-014-Heartbeat.md) | Ping/Pong, RTT và các thời hạn độc lập |
| 9.1.9.7 | [ADR-015](../10-Decisions/ADR-015-Reconnection.md) | Thử lại, xác thực, đồng bộ và giao dịch chưa rõ kết quả |
| 9.1.9.8 | [ADR-016](../10-Decisions/ADR-016-Compression.md) | Tắt nén v1 và điều kiện xem xét lại |

[Mốc thử Server Admin](ServerAdminTrialSettings.md) và [kịch bản V1–C1](../08-Testing/Performance/BenchmarkPlan.md) là **Proposed**.

## Tài liệu nền tảng

- [ADR-006](../10-Decisions/ADR-006-Network-Protocol.md) — Quyết định dùng TCP trước cho Game Client và Game Server.
- [ADR-007](../10-Decisions/ADR-007-Network-Library.md) — Lớp giao tiếp TCP riêng dùng `System.Net.Sockets` và `async/await`.
- [ADR-008](../10-Decisions/ADR-008-Data-Serialization.md) — Phạm vi dùng MessagePack và JSON.
- [ADR-009](../10-Decisions/ADR-009-Packet-Structure.md) — Lý do chọn Header linh hoạt và triển khai theo giai đoạn.
- [ADR-010](../10-Decisions/ADR-010-MessageId.md) — Quyết định quản lý MessageId tập trung.
- [Chiến lược MessageId](MessageIdStrategy.md) — Quy hoạch khoảng mã, bốn loại thông điệp, GM, Testing và hướng tự động hóa.
- [Message Registry](MessageRegistry.md) — Danh mục, quy trình phối hợp và mẫu đăng ký.
- [Vòng đời MessageId](MessageLifecycle.md) — Trạng thái từng mã, lịch sử và tương thích ngược.
- [Cấu trúc thông điệp TCP](PacketStructure.md) — Base Header, cách tính độ dài, xử lý luồng byte và các phần mở rộng đề xuất.
- [Chiến lược tuần tự hóa](SerializationStrategy.md) — Phân tách trách nhiệm, bảo vệ dữ liệu, tương thích và yêu cầu đánh giá thư viện.
- [Chiến lược mạng](NetworkStrategy.md) — Phân tách trách nhiệm, các chức năng cần nghiên cứu và đề xuất đo hiệu năng.
- [Kế hoạch đánh giá UDP](UDP-Migration-Plan.md) — Điều kiện thử nghiệm, cách so sánh và quay lại TCP.
- [Mục lục kiểm thử](../08-Testing/README.md) — Chỉ số, kịch bản và mẫu báo cáo hiệu năng.

## Nội dung lưu tại đây

Kiến trúc mạng, giao thức Client và Server, đặc tả API và thông điệp, cấu trúc dữ liệu gửi nhận, đồng bộ trạng thái game, kết nối và xử lý mất kết nối, mã lỗi và tương thích phiên bản.

## Khi nào cần tạo hoặc cập nhật

Tạo khi cách giao tiếp được thống nhất. Cập nhật khi thay đổi giao thức, dữ liệu, hành vi kết nối, đồng bộ hoặc hỗ trợ phiên bản.

[Trở về mục lục tài liệu](../README.md)

# Mạng và giao tiếp Client–Server

Giúp hai phía hiểu thống nhất cách kết nối và trao đổi dữ liệu.

## Tài liệu hiện có

- [ADR-006](../10-Decisions/ADR-006-Network-Protocol.md) — Quyết định dùng TCP trước cho Game Client và Game Server.
- [Chiến lược mạng](NetworkStrategy.md) — Phân tách trách nhiệm, phân loại thông điệp và đề xuất Performance Monitor.
- [Kế hoạch đánh giá UDP](UDP-Migration-Plan.md) — Điều kiện thử nghiệm, cách so sánh và quay lại TCP.
- [Mục lục kiểm thử](../08-Testing/README.md) — Chỉ số, kịch bản và mẫu báo cáo hiệu năng.

## Nội dung lưu tại đây

Kiến trúc mạng, giao thức Client và Server, đặc tả API và thông điệp, cấu trúc dữ liệu gửi nhận, đồng bộ trạng thái game, kết nối và xử lý mất kết nối, mã lỗi và tương thích phiên bản.

## Khi nào cần tạo hoặc cập nhật

Tạo khi cách giao tiếp được thống nhất. Cập nhật khi thay đổi giao thức, dữ liệu, hành vi kết nối, đồng bộ hoặc hỗ trợ phiên bản.

[Trở về mục lục tài liệu](../README.md)

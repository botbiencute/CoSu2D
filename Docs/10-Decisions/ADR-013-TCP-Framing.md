# ADR-013 — Đóng khung TCP, gửi nhận và xử lý lỗi

Bước 9.1.9.5 · Cập nhật 2027-01-02 · **Approved** · Chưa triển khai hoặc kiểm thử.

## Quyết định

Giữ [Base Header 8 byte của ADR-009](ADR-009-Packet-Structure.md). Hai số nhiều byte của Header dùng big-endian. Payload tuân theo MessagePack. [Đặc tả khung v1](../05-Network/PacketStructure.md) quy định thứ tự kiểm tra, tách khung và phân loại lỗi.

Mỗi kết nối có một vòng đọc và một đầu ghi tuần tự. Giới hạn hàng đợi gửi và nhận theo cả số khung lẫn số byte. Đưa cập nhật đối tượng Unity về luồng chính theo [chiến lược mạng](../05-Network/NetworkStrategy.md). Các [ngưỡng thử](../05-Network/ServerAdminTrialSettings.md) là **Proposed**.

## Lý do và đánh đổi

[TCP chuyển một luồng byte](https://www.rfc-editor.org/rfc/rfc9293.html#section-2.2). Một đầu ghi tuần tự tránh xen byte giữa các khung. Khi bên nhận chậm, bên tạo dữ liệu có thể phải chờ. Đóng kết nối khi khung sai giúp tránh xử lý nhầm byte làm Header mới nhưng đòi hỏi phân biệt lỗi giao thức với lỗi nghiệp vụ và lỗi mạng tạm thời.

## Tương thích và điều kiện xem xét lại

Client và Server phải diễn giải hai số trong Header giống nhau, độc lập với thứ tự byte của máy. Không tự dò định dạng khác trên luồng lỗi. Nếu phát hiện đọc lệch, xử lý trùng, tăng bộ nhớ hoặc chờ hàng đợi kéo dài, kiểm tra [F1–F3](../08-Testing/Performance/BenchmarkPlan.md) và [chi phí từng khâu](../08-Testing/Performance/PacketStructureBenchmarkPlan.md) trước khi đề xuất thay đổi. Thay đổi không tương thích tuân theo [ADR-011](ADR-011-Protocol-Version.md).

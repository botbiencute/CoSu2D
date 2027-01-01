# ADR-010 — Quản lý MessageId tập trung theo nhóm và vòng đời

Bước 9.1.9.2 · Cập nhật 2027-01-01 · **Approved** — chủ dự án chọn phương án E. Chưa cấp mã cụ thể, triển khai mạng hoặc tự động hóa.

## Bối cảnh

[ADR-006](ADR-006-Network-Protocol.md) chọn TCP trước, [ADR-007](ADR-007-Network-Library.md) chọn lớp giao tiếp riêng và [ADR-008](ADR-008-Data-Serialization.md) chọn MessagePack cho Payload. [ADR-009](ADR-009-Packet-Structure.md) dành 2 byte cho `MessageId` trong Base Header 8 byte. Khi nhiều AI và lập trình viên cùng phát triển, hai bên cần hiểu một mã theo cùng một nghĩa, kể cả khi Client và Server được cập nhật ở các thời điểm khác nhau.

## Quyết định và lý do chọn E — Approved

- Dùng [chiến lược MessageId](../05-Network/MessageIdStrategy.md) để quy hoạch khoảng mã theo chức năng và phân biệt Request, Response, Command, Event. Quản lý loại trong [Message Registry](../05-Network/MessageRegistry.md). Giữ nguyên Header, chưa thêm `MessageType`.
- Dùng một danh mục tập trung và [quy tắc vòng đời](../05-Network/MessageLifecycle.md) để các bên tra cứu mã, ý nghĩa, quyền, hướng truyền và lịch sử trước khi thay đổi. Cách này giúp phát hiện xung đột giữa các nhóm và đánh giá tác động lên Client cũ.
- Trước mắt quản lý bằng tài liệu. Chuẩn bị khả năng tự động hóa theo từng giai đoạn khi có nhu cầu. Ý nghĩa nghiệp vụ của mã độc lập với giao thức truyền tải. Chưa duyệt UDP hoặc giao tiếp giữa Server Manager và Game Server.

Việc quy hoạch khoảng mã không phê duyệt hệ thống gameplay, lệnh GM hay chính sách phiên bản. Bước 9.1.9.3 đã ghi nhận chính sách phiên bản riêng trong [ADR-011](ADR-011-Protocol-Version.md).

## Các hướng thay thế để đối chiếu

Các hướng dưới đây minh họa ưu điểm và hạn chế của những cách quản lý khác. Chưa có xác nhận về tên hoặc thứ tự các phương án khác trong quá trình lựa chọn.

| Hướng thay thế | Ưu điểm | Hạn chế |
| --- | --- | --- |
| Mỗi nhóm tự quản lý mã | Ít công việc phối hợp ban đầu. | Khó phát hiện mã trùng hoặc ý nghĩa khác nhau giữa các nhóm. |
| Danh mục tập trung, cấp tuần tự không chia khoảng | Tra cứu tại một nơi, không cần dự đoán quy mô từng nhóm. | Khó kiểm tra mã ngoài nhóm và nhận biết phạm vi dành riêng cho GM hoặc Testing. |
| Chia khoảng nhưng chỉ lưu mã hiện hành | Danh sách ngắn, dễ xem theo nhóm. | Mất dấu mã cũ, khó đánh giá tương thích và tránh tái sử dụng mã đã phát hành. |
| Tự động hóa toàn bộ ngay từ đầu | Có thể phát hiện sớm sai lệch và giảm nhập liệu lặp lại. | Cần chọn công cụ và duy trì quy trình khi chưa có bản ghi thực tế. |

## Nhược điểm, rủi ro và điều kiện xem xét lại

Quy hoạch trước có thể khiến một nhóm thiếu mã trong khi nhóm khác còn nhiều chỗ. Cập nhật thủ công có thể làm tài liệu lệch khỏi mã nguồn hoặc khiến hai người cùng giữ một mã trên hai bản làm việc khác nhau. Một mã thuộc khoảng GM cũng không chứng minh người gửi có quyền quản trị.

Xem xét lại khi một nhóm sắp hết chỗ, xung đột lặp lại, phát hiện sai lệch với bộ xử lý hoặc có bằng chứng về lỗi tương thích. Đối chiếu lịch sử, đánh giá tác động lên các bên và trình chủ dự án trước khi thay đổi quyết định. [Các kiểm tra tự động, sinh tài liệu và tích hợp CI/CD](../05-Network/MessageIdStrategy.md) vẫn là **Proposed**.

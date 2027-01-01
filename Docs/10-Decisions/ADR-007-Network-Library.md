# ADR-007 — Xây dựng lớp giao tiếp TCP bằng System.Net.Sockets

Bước 9.1.7 · Cập nhật 2027-01-01 · **Approved** — chủ dự án chọn phương án D.

Chưa triển khai, chưa kiểm thử tương thích và chưa đo hiệu năng.

## Bối cảnh

[ADR-006](ADR-006-Network-Protocol.md) đã chọn phương án E về giao thức, dùng TCP trước và đánh giá UDP sau. Bước 9.1.7 chọn thư viện và cách tổ chức giao tiếp TCP giữa [Game Client Unity và Game Server .NET 10 LTS](ADR-003.md). Hai bên dùng C# nhưng chạy trong hai môi trường khác nhau.

## Quyết định đã duyệt

Dự án xây dựng lớp giao tiếp mạng riêng bằng các API có sẵn trong `System.Net.Sockets`. Giai đoạn đầu chưa dùng framework mạng bên ngoài.

| Phạm vi | Công nghệ và trách nhiệm |
| --- | --- |
| Game Client | Dùng `TcpClient` để kết nối tới Game Server. |
| Game Server | Dùng `TcpListener` để lắng nghe và chấp nhận kết nối. Dùng `TcpClient` cho từng kết nối đã nhận. |
| Cả hai phía | Đọc và ghi dữ liệu qua `NetworkStream`, dùng `async/await` để xử lý mạng bất đồng bộ. |

- Tách truyền tải khỏi gameplay. Gameplay không phụ thuộc trực tiếp vào `TcpClient`, `TcpListener` hay `NetworkStream`. Game Server kiểm tra yêu cầu và xác nhận trạng thái cuối cùng.
- Giữ định nghĩa thông điệp độc lập với giao thức. Cho phép tối ưu hoặc thay thế lớp truyền tải khi có bằng chứng hiệu năng, đồng thời chuẩn bị khả năng bổ sung UDP.
- Kiểm tra khả năng tương thích giữa Unity và .NET 10. Ưu tiên mã nguồn dễ bảo trì, kiểm thử và bàn giao.
- Cho phép đo riêng từng thành phần mạng và so sánh TCP với TCP kết hợp UDP nếu được phép thử.

Quyết định này chỉ áp dụng cho Game Client và Game Server. Giao thức của [Server Manager](ADR-004.md) vẫn chưa chọn. Cách chia dự án thành [bốn thành phần](ADR-003.md) và các [chi tiết mạng cần nghiên cứu](../05-Network/NetworkStrategy.md) vẫn là **Proposed**. Bước 9.1.8 đã chọn MessagePack cho nội dung thông điệp game theo [ADR-008](ADR-008-Data-Serialization.md).

## Lý do lựa chọn và các phương án thay thế

Phương án D tận dụng thư viện có sẵn, hạn chế phụ thuộc bên ngoài và cho phép dự án kiểm soát cách đo từng khâu. Việc gom các thao tác TCP vào lớp truyền tải giúp kiểm thử logic game riêng và giới hạn phạm vi thay đổi khi cần thay công nghệ mạng.

Các hướng thay thế dưới đây dùng để đối chiếu, chưa được phê duyệt.

| Hướng thay thế | Ưu điểm | Hạn chế |
| --- | --- | --- |
| Dùng framework mạng bên ngoài | Có thể tận dụng chức năng quản lý kết nối và thông điệp có sẵn. | Cần đánh giá khả năng tương thích với cả hai môi trường, chi phí tích hợp và khả năng thay lớp truyền tải. |
| Dùng trực tiếp API `Socket` cấp thấp | Có thể kiểm soát chi tiết hơn các thao tác gửi nhận. | Dự án phải xử lý thêm chi tiết kết nối và lỗi. Chưa có số đo cho thấy cần mức kiểm soát này. |

## Nhược điểm và rủi ro của phương án D

Dự án phải tự thiết kế, bảo trì và kiểm thử các chức năng mà framework có thể cung cấp. Nếu coi mỗi lần đọc TCP là một thông điệp, phía nhận có thể xử lý dữ liệu thiếu hoặc gộp nhầm nhiều thông điệp. Hàng đợi tăng kéo dài có thể gây trễ và tốn bộ nhớ. Xử lý bất đồng bộ cũng cần được kiểm tra khi mất kết nối hoặc khi chuyển dữ liệu về luồng chính Unity.

## Điều kiện xem xét lại

Nếu kiểm thử phát hiện vấn đề tương thích hoặc [các lần đo lặp lại](../08-Testing/Performance/BenchmarkPlan.md) chỉ ra điểm nghẽn ở lớp truyền tải, trình chủ dự án bằng chứng và phương án xử lý. Khi so sánh tối ưu hoặc thay thế, giữ cùng điều kiện, kiểm tra tính đúng đắn, chi phí tài nguyên và công sức bảo trì. Chưa có cam kết về số người chơi đồng thời.

Việc thay thư viện và việc đổi giao thức là hai quyết định riêng. Chưa triển khai UDP. Tuân thủ [ADR-006](ADR-006-Network-Protocol.md) và [kế hoạch đánh giá UDP](../05-Network/UDP-Migration-Plan.md). Chỉ bổ sung UDP sau khi có số đo, kiểm thử, phê duyệt của chủ dự án và ADR mới.

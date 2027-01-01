# ADR-009 — Header TCP linh hoạt theo giai đoạn

Bước 9.1.9.1 · Cập nhật 2027-01-01 · **Approved** — chủ dự án chọn phương án E cho cấu trúc cơ sở và giai đoạn 1. Chưa triển khai, kiểm thử hoặc đo hiệu năng.

## Bối cảnh

[ADR-006](ADR-006-Network-Protocol.md) chọn TCP trước. [ADR-007](ADR-007-Network-Library.md) chọn lớp giao tiếp riêng dùng `System.Net.Sockets`. Một lần đọc `NetworkStream` có thể chỉ trả về một phần thông điệp hoặc chứa nhiều thông điệp. [ADR-008](ADR-008-Data-Serialization.md) chọn MessagePack cho nội dung. Hai phía còn cần thống nhất cách nhận biết loại và ranh giới từng thông điệp trên luồng byte.

## Quyết định và lý do chọn E — Approved

Game Client và Game Server dùng [cấu trúc thông điệp TCP](../05-Network/PacketStructure.md) theo thứ tự Base Header bắt buộc, Extended Header tùy chọn trong tương lai, rồi Payload MessagePack. Giai đoạn 1 dùng Base Header 8 byte với `BodyLength`, `MessageId`, `Version` và `Flags`. `BodyLength` tính toàn bộ phần sau 8 byte đầu. Chỉ chấp nhận `Flags = 0`, chưa dùng Extended Header hoặc nén.

Phương án E giữ phần đầu có kích thước cố định để xác định độ dài ngay khi nhận đủ Base Header. Hai phía có thể kiểm tra thông tin điều khiển trước khi đọc nội dung gameplay. `Flags` dành chỗ cho khả năng mở rộng theo nhu cầu từng loại thông điệp, tránh buộc mọi thông điệp mang các trường chưa cần dùng.

Giữ Header ngoài dữ liệu gameplay, tách Framing khỏi Serialization và giữ truyền tải độc lập với logic game. Quyết định chỉ áp dụng cho TCP giữa Game Client và Game Server. Giao tiếp Server Manager vẫn được quyết định riêng.

## Các phương án thay thế

Các phương án A, B, C và D của bước 9.1.9.1 chưa có mô tả được xác nhận trong hồ sơ dự án. Cần chủ dự án bổ sung mô tả từng phương án để hoàn thiện phần so sánh. Các kích thước Header trong kế hoạch đánh giá chỉ là biến thể kiểm thử, chưa có căn cứ để gán cho từng chữ cái.

## Nhược điểm và rủi ro

- Chi phí cố định 8 byte có thể chiếm tỷ trọng lớn với Payload nhỏ, gửi thường xuyên. Cần đo theo loại thông điệp trước khi kết luận.
- Khi mở rộng, hai phía phải hiểu thống nhất các cờ và độ dài phần mở rộng. Nếu tính nhầm `BodyLength` hoặc bỏ qua cờ chưa hỗ trợ, bên nhận có thể đọc lệch sang thông điệp tiếp theo.
- Độ dài không hợp lệ có thể dẫn đến tràn số hoặc cấp phát quá mức. Phải kiểm tra độ dài trước khi cấp phát, kiểm tra Header với Payload và xử lý an toàn khi dữ liệu bị ngắt giữa chừng theo [đặc tả](../05-Network/PacketStructure.md).

## Khả năng mở rộng và điều kiện xem xét lại

**Proposed** cho giai đoạn 2, 3 và 4. Lần lượt xem xét `RequestId` để ghép yêu cầu với phản hồi, `Sequence` và `Timestamp` khi có nhu cầu thực tế, sau đó đánh giá tối ưu Header và khả năng bổ sung UDP. Chưa duyệt triển khai các phần mở rộng.

Khi có nhu cầu chức năng rõ ràng hoặc bằng chứng chi phí Header ảnh hưởng đến hiệu năng, đối chiếu [kế hoạch đánh giá](../08-Testing/Performance/PacketStructureBenchmarkPlan.md), kiểm tra khả năng tương thích và trình chủ dự án. Chỉ thay đổi cấu trúc đã duyệt sau khi có kết quả đo và phê duyệt. Việc bổ sung UDP cần tuân thủ ADR-006, [kế hoạch đánh giá UDP](../05-Network/UDP-Migration-Plan.md) và có ADR mới.

Bước 9.1.9.2 đã chọn quản lý `MessageId` tập trung theo [ADR-010](ADR-010-MessageId.md). Base Header vẫn giữ nguyên 8 byte.

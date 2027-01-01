# Cấu trúc thông điệp TCP giữa Game Client và Game Server

Cập nhật 2027-01-02 · **Approved** cho cấu trúc cơ sở theo [ADR-009](../10-Decisions/ADR-009-Packet-Structure.md) và đóng khung v1 theo [ADR-013](../10-Decisions/ADR-013-TCP-Framing.md). Giai đoạn 2–4 là **Proposed**. Chưa triển khai hoặc kiểm thử.

## Cấu trúc và độ dài — Approved

Trên luồng TCP, mỗi thông điệp có các phần theo thứ tự sau.

| Thứ tự | Thành phần | Phạm vi |
| --- | --- | --- |
| 1 | Base Header | Bắt buộc, cố định 8 byte. |
| 2 | Extended Header | Phần mở rộng tùy chọn trong tương lai. Giai đoạn 1 không có phần này. |
| 3 | Payload | Dữ liệu MessagePack theo [ADR-008](../10-Decisions/ADR-008-Data-Serialization.md). |

Đếm vị trí byte từ 0. Trong Header v1, `BodyLength` (uint32) và `MessageId` (uint16) dùng **big-endian**, byte có trọng số lớn nhất đứng trước. Thân tuân theo quy tắc riêng của MessagePack.

| Vị trí byte | Trường | Kiểu | Kích thước | Ý nghĩa |
| --- | --- | --- | --- | --- |
| 0–3 | `BodyLength` | `uint` | 4 byte | Tổng độ dài Extended Header và Payload, không tính Base Header. |
| 4–5 | `MessageId` | `ushort` | 2 byte | Nhận diện thông điệp theo [Message Registry](MessageRegistry.md). |
| 6 | `Version` | `byte` | 1 byte | V1 chỉ nhận `Version = 1` theo [ADR-011](../10-Decisions/ADR-011-Protocol-Version.md). |
| 7 | `Flags` | `byte` | 1 byte | V1 chỉ nhận `Flags = 0`. |

Gọi `X` là số byte Extended Header và `P` là số byte Payload. Khi đó `BodyLength = X + P`. Toàn bộ thông điệp dài `8 + BodyLength` byte. Giai đoạn 1 có `X = 0`, nên `BodyLength = P`. Kiểu `uint` chỉ quy định cách biểu diễn độ dài. Áp dụng [giới hạn theo ngữ cảnh](../10-Decisions/ADR-012-Message-Limits.md) trước khi cấp phát.

Ví dụ lý thuyết về thứ tự byte. Bốn byte đầu `00 00 01 00` biểu diễn thân 256 byte. Nếu loại tin và trạng thái cho phép, cần nhận đủ 264 byte cho cả khung.

Theo [ADR-010](../10-Decisions/ADR-010-MessageId.md), loại Request, Response, Command hoặc Event được tra trong Registry theo `MessageId`. Chưa thêm trường `MessageType` vào Base Header. Xem [quy hoạch khoảng mã](MessageIdStrategy.md) và [vòng đời từng mã](MessageLifecycle.md).

## Giai đoạn 1, giao thức v1 — Approved

Sau Base Header là đúng một giá trị MessagePack hợp lệ, kể cả với loại tin không có trường dữ liệu. V1 không có Extended Header, `RequestId`, `Sequence`, `Timestamp` hoặc bit tính năng mới. [Tắt nén](../10-Decisions/ADR-016-Compression.md) cả ở thư viện tuần tự hóa, không giải nén đầu vào.

### Phân tách thông điệp trên luồng TCP

Lớp Framing đóng gói khi gửi và xác định ranh giới từng thông điệp khi nhận. Lớp [Serialization](SerializationStrategy.md) chuyển đổi dữ liệu Payload. Header tách khỏi dữ liệu gameplay. [Lớp truyền tải](NetworkStrategy.md) chịu trách nhiệm gửi nhận byte, độc lập với logic game.

| Tình huống khi nhận | Hành vi cần bảo đảm |
| --- | --- |
| Chưa đủ 8 byte đầu | Giữ phần đã nhận trong hạn hoàn tất khung, tính từ byte đầu. |
| Đã đủ Base Header | Kiểm tra phiên bản trước khi diễn giải tiếp theo v1. Kiểm tra cờ, mã, hướng truyền, trạng thái, quyền theo loại tin và độ dài. Loại trừ tràn số trước khi cấp phát theo độ dài khai báo. |
| Header hợp lệ, thân chưa đủ | Tích lũy đúng số byte đã khai báo. Chưa giải mã phần thiếu. Nhận nhỏ giọt không kéo dài hạn. |
| Đã đủ thân | Giải mã đúng kiểu theo Registry. Kiểm tra cấu trúc, quyền trên đối tượng cụ thể và điều kiện nghiệp vụ. Chỉ chuyển mỗi khung hợp lệ cho bộ xử lý một lần. |
| Một lần đọc có nhiều khung hoặc một phần khung kế tiếp | Tách lần lượt theo đúng ranh giới và thứ tự. Giữ phần dư của khung dở cho lần đọc tiếp. |
| [Đọc số byte dương nhưng nhận 0](https://learn.microsoft.com/en-us/dotnet/api/system.net.sockets.networkstream.readasync?view=net-10.0) | Kết thúc kết nối. Nếu còn khung dở, ghi nhận ngắt giữa khung rồi bỏ phần dở. Không ghép vào kết nối mới. |

Một lần đọc ngắn khi kết nối còn mở chưa đủ để kết luận thông điệp bị lỗi. Phân biệt byte của khung kế tiếp với dữ liệu thừa bên trong `BodyLength` của khung hiện tại.

### Kiểm tra tính hợp lệ và quyền quyết định

- Từ chối `BodyLength` bằng 0, vượt mức nhỏ nhất đang áp dụng hoặc gây tràn khi tính tổng. Xem [mốc thử Server Admin](ServerAdminTrialSettings.md). Mức mặc định không cho phép mã chưa đăng ký.
- Áp dụng [kiểm tra Payload](SerializationStrategy.md) và đối chiếu Header với nội dung. Game Server [kiểm tra quyền từng yêu cầu](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) và xác nhận trạng thái cuối cùng.
- Không tin tưởng dữ liệu thời gian từ Client. Nếu sau này dùng `RequestId` hoặc `Sequence`, các trường này không có giá trị xác thực.

### Xử lý lỗi

| Tình huống | Hành vi |
| --- | --- |
| Phiên bản lạ | Dừng, đóng kết nối và ghi lý do nội bộ. Không dựa vào việc bên kia đọc được thông báo v1. |
| Khung sai, cờ lạ, mã không hợp lệ, sai hướng, MessagePack hỏng, thiếu hoặc thừa trong thân | Không xử lý gameplay, đóng kết nối. Không dò tìm Header mới trong luồng lỗi. |
| Thiếu quyền | Server từ chối, ghi sự kiện phù hợp và không thực thi hành động. |
| Lỗi nghiệp vụ, chẳng hạn thiếu nguyên thạch | Trả kết quả thất bại và giữ kết nối. |
| Lỗi mạng có khả năng tạm thời | Áp dụng [chính sách kết nối lại](../10-Decisions/ADR-015-Reconnection.md). |

Chỉ ghi thời điểm, loại lỗi, phía xử lý, mã kết nối tạm, `MessageId` nếu đọc được, kích thước và trạng thái. Hạn chế log lặp. Không ghi mật khẩu, token, dữ liệu đăng nhập hoặc toàn bộ Payload. Không trả bí mật hay chi tiết nội bộ trong lỗi gửi Client.

## Hướng mở rộng — Proposed

Nguyên tắc đã duyệt là dùng `Flags` để báo tính năng tùy chọn. Từng loại thông điệp chỉ cần các trường mở rộng phù hợp khi tính năng tương ứng được duyệt. Các giai đoạn dưới đây chưa phải yêu cầu triển khai.

| Giai đoạn | Đề xuất | Điều kiện |
| --- | --- | --- |
| 2 | `RequestId` kiểu `uint`, 4 byte | Ghép yêu cầu với phản hồi khi cần. |
| 3 | `Sequence` kiểu `uint`, 4 byte và `Timestamp` kiểu `long`, 8 byte | Chỉ xem xét khi có nhu cầu thực tế. Xác định ý nghĩa, đơn vị và quy tắc sử dụng trước khi triển khai. |
| 4 | [Đánh giá hiệu năng và kích thước Header](../08-Testing/Performance/PacketStructureBenchmarkPlan.md), xem xét khả năng bổ sung UDP | Chỉ thay đổi sau khi có kết quả đo và được chủ dự án phê duyệt. |

Giữ định nghĩa thông điệp gameplay độc lập với đường truyền. Hướng tới dùng chung quy ước `MessageId`. UDP có thể có Header riêng, không bắt buộc dùng lại Header TCP. Chưa triển khai UDP. Việc xem xét UDP tuân theo [ADR-006](../10-Decisions/ADR-006-Network-Protocol.md) và [kế hoạch đánh giá UDP](UDP-Migration-Plan.md).

## Những nội dung cần quyết định sau

- Mã cụ thể khi phát triển chức năng, cơ chế xác thực và mã hóa đường truyền.
- Giá trị cấu hình phát hành sau khi đo [mốc thử](ServerAdminTrialSettings.md). Các phần mở rộng, bit tính năng và Header UDP chưa được duyệt.

Chỉ thay đổi cấu trúc Header đã duyệt khi chủ dự án phê duyệt thay đổi.

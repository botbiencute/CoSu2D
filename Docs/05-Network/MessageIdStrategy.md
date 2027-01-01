# Chiến lược quản lý MessageId

Bước 9.1.9.2 · Cập nhật 2027-01-01 · **Approved** về nguyên tắc quản lý theo [ADR-010](../10-Decisions/ADR-010-MessageId.md). Chưa cấp mã cho thông điệp cụ thể, chưa triển khai hoặc kiểm thử mạng.

## Nhận diện thông điệp

`MessageId` là số nguyên không dấu kiểu `ushort`, chiếm 2 byte trong [Base Header TCP](PacketStructure.md). Không gian giá trị từ 0 đến 65535. Mỗi loại thông điệp cụ thể có một mã duy nhất trong toàn bộ [Message Registry](MessageRegistry.md), kể cả khi khác nhóm chức năng hoặc hướng truyền.

Chỉ đăng ký mã khi phát triển chức năng tương ứng. Không tự cấp mã trong mã nguồn hoặc dùng trực tiếp các số `MessageId` rải rác trong logic gameplay. Tra cứu cả mã đang dùng và lịch sử theo [quy tắc vòng đời](MessageLifecycle.md).

## Quy hoạch khoảng mã ban đầu

Các khoảng dự kiến dưới đây tính cả hai đầu. Việc dành khoảng không cấp mã cho từng thông điệp và không phê duyệt thiết kế gameplay của nhóm đó.

| Khoảng MessageId | Nhóm hoặc mục đích |
| --- | --- |
| 0 | Invalid |
| 1–999 | System |
| 1000–1999 | Authentication |
| 2000–2999 | Character |
| 3000–3999 | Movement |
| 4000–4999 | Combat |
| 5000–5999 | Gu |
| 6000–6999 | Cultivation |
| 7000–7999 | Inventory |
| 8000–8999 | Equipment |
| 9000–9999 | Map |
| 10000–10999 | NPC |
| 11000–11999 | Quest |
| 12000–12999 | Monster |
| 13000–13999 | Chat |
| 14000–14999 | Social |
| 15000–15999 | Party |
| 16000–16999 | Guild |
| 17000–17999 | Trade |
| 18000–18999 | Economy |
| 19000–19999 | Shop |
| 20000–20999 | Mail |
| 21000–21999 | Ranking |
| 22000–22999 | GameEvent |
| 23000–23999 | Crafting |
| 24000–24999 | World |
| 25000–29999 | Expansion |
| 30000–59999 | Reserved |
| 60000–61999 | GM |
| 62000–63999 | Testing |
| 64000–65534 | Reserved |
| 65535 | Invalid/Reserved |

Các mục Invalid, Reserved và Invalid/Reserved không dùng để đăng ký thông điệp chức năng theo quy hoạch này. Một khoảng Reserved dành cho tương lai khác với trạng thái `Reserved` của một mã cụ thể đã giữ chỗ trong Registry.

## Bốn loại thông điệp — Approved

Nhóm chức năng cho biết thông điệp thuộc hệ thống nào. Loại thông điệp cho biết vai trò của nó trong giao tiếp. Ghi loại trong Registry, giữ nguyên Base Header 8 byte và chưa thêm trường `MessageType`.

| Loại | Ý nghĩa |
| --- | --- |
| Request | Yêu cầu cần phản hồi. |
| Response | Phản hồi cho một yêu cầu cụ thể. |
| Command | Lệnh hành động, không bắt buộc có phản hồi riêng. |
| Event | Sự kiện do Game Server chủ động gửi tới Game Client. |

Mã phản hồi trong Registry chỉ ra loại phản hồi tương ứng. Việc ghép từng lần gửi với từng lần nhận là vấn đề riêng. Trường `RequestId` trong [kế hoạch mở rộng Header](PacketStructure.md) vẫn là **Proposed**.

## GM và Testing — Approved

- Dành riêng hai khoảng GM và Testing. Game Server phải kiểm tra quyền thực hiện từng hành động. Biết hoặc gửi đúng `MessageId` không chứng minh danh tính hay quyền truy cập.
- Không đặt bí mật quản trị trong Client hoặc Shared. Bản Client phát hành cho người chơi thông thường không chứa chức năng quản trị nội bộ. Server chính thức mặc định vô hiệu hóa các chức năng chỉ dùng để kiểm thử.
- Tách GM trong game khỏi giao tiếp giữa [Server Manager](../10-Decisions/ADR-004.md) và Game Server. Danh sách lệnh GM, cơ chế xác thực và phân quyền chi tiết chưa được duyệt.
- Định hướng ghi nhật ký hoạt động quản trị theo [quy tắc dự án](../../AGENTS.md). Cách triển khai cụ thể vẫn là **Proposed**.

## Quan hệ với TCP và UDP

Ý nghĩa nghiệp vụ của `MessageId` độc lập với đường truyền. Giai đoạn hiện tại quy định TCP cho toàn bộ gameplay theo [ADR-006](../10-Decisions/ADR-006-Network-Protocol.md). Chưa triển khai UDP. Hướng tới dùng chung quy ước mã và cho phép khai báo giao thức được phép cho từng mã trong tương lai. Việc bổ sung UDP tuân theo [kế hoạch đo và đánh giá UDP](UDP-Migration-Plan.md).

## Tự động hóa theo giai đoạn — Proposed

Trước mắt AI và lập trình viên cùng tra cứu, cập nhật Registry bằng tài liệu. Mục tiêu lâu dài là dùng một nguồn dữ liệu chuẩn duy nhất để mã nguồn và tài liệu không sai lệch.

- Kiểm tra trùng `MessageId`, trùng `MessageName`, mã ngoài khoảng của nhóm và việc dùng lại mã `Retired`.
- Phát hiện mã thiếu bộ xử lý (Handler) tương ứng, kiểm tra hướng truyền và tương thích phiên bản.
- Tự động sinh tài liệu từ nguồn chung và tích hợp kiểm tra vào CI/CD.

Chưa lựa chọn công cụ, phương pháp sinh mã nguồn hoặc thứ tự triển khai. Chưa triển khai tự động hóa. Xem [kế hoạch kiểm tra](../08-Testing/README.md).

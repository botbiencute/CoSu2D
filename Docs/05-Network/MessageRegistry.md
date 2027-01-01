# Message Registry — Danh mục thông điệp tập trung

Cập nhật 2027-01-02 · **Approved** về quản lý tập trung và thông tin cần lưu theo [ADR-010](../10-Decisions/ADR-010-MessageId.md). Hiện chỉ có cấu trúc tài liệu và mẫu trống. Chưa triển khai công cụ quản lý.

## Danh mục đăng ký

Chưa có bản ghi. Chưa giữ chỗ hoặc cấp `MessageId` cụ thể. [Quy hoạch khoảng mã](MessageIdStrategy.md) là căn cứ chọn nhóm khi phát triển chức năng.

[Hello](../10-Decisions/ADR-011-Protocol-Version.md), [Ping và Pong](../10-Decisions/ADR-014-Heartbeat.md) chỉ là tên mô tả trong đặc tả v1. Chưa gán số hay trạng thái vòng đời. Khi đăng ký, đối chiếu [giới hạn theo ngữ cảnh](../10-Decisions/ADR-012-Message-Limits.md) và [quy tắc kiểm tra khung](PacketStructure.md).

## Quy trình chung cho AI và lập trình viên

1. Đọc danh mục mới nhất và kiểm tra các thay đổi chưa commit liên quan. Xác định chức năng đang phát triển và nhóm trong [bảng khoảng mã](MessageIdStrategy.md).
2. Tra theo tên, mã và ý nghĩa để tìm thông điệp đã có. Kiểm tra cả mã đã giữ chỗ và [lịch sử vòng đời](MessageLifecycle.md). Nếu phát hiện xung đột giữa các thay đổi, đối chiếu với người cùng thực hiện trước khi ghi, giữ nguyên bản ghi hiện có.
3. Khi cần thông điệp mới, kiểm tra lại danh mục ngay trước khi đăng ký để tránh hai người cùng chọn một mã. Ghi mã phù hợp với nhóm và loại thông điệp vào danh mục bằng mẫu dưới đây. Ghi rõ thông tin còn chờ duyệt.
4. Định nghĩa [Payload](SerializationStrategy.md), hướng truyền, yêu cầu xác thực, quyền và trạng thái kết nối cho phép. Đối chiếu thông điệp phản hồi nếu có.
5. Chỉ triển khai khi được phép. [Kiểm thử](../08-Testing/README.md) theo phạm vi đã duyệt. Cập nhật bản ghi, tài liệu liên quan, kết quả kiểm thử và lịch sử thay đổi.

## Mẫu đăng ký một thông điệp

Sao chép mẫu vào mục danh mục khi phát triển chức năng tương ứng. Ô trống trong mẫu chưa xác lập giá trị mặc định. Phân biệt “chưa quyết định” với “không áp dụng” khi điền bản ghi.

| Trường | Nội dung cần ghi | Giá trị |
| --- | --- | --- |
| MessageId | Mã duy nhất của thông điệp | |
| MessageName | Tên thông điệp | |
| Nhóm chức năng | Nhóm theo quy hoạch | |
| Loại thông điệp | Request, Response, Command hoặc Event | |
| Hướng truyền | Bên gửi và bên nhận | |
| Mô tả chức năng | Ý nghĩa nghiệp vụ | |
| Điều kiện xác thực | Yêu cầu xác thực trước khi xử lý | |
| Quyền yêu cầu | Quyền cần có để thực hiện hành động | |
| Trạng thái kết nối cho phép | Trạng thái mà thông điệp được phép sử dụng | |
| Kiểu dữ liệu Payload | Kiểu dữ liệu và liên kết tới đặc tả nếu có | |
| MessageId phản hồi | Mã của loại phản hồi tương ứng nếu có | |
| Phiên bản bắt đầu hỗ trợ | Phiên bản giao thức bắt đầu hỗ trợ | |
| Phiên bản ngừng hỗ trợ | Phiên bản giao thức ngừng hỗ trợ nếu có | |
| Giới hạn kích thước dữ liệu | Phạm vi tính và giới hạn theo byte khi được duyệt | |
| Chính sách giới hạn tần suất | Quy định áp dụng nếu có | |
| Trạng thái vòng đời | Theo [MessageLifecycle](MessageLifecycle.md) | |
| Tài liệu liên quan | Liên kết tương đối đến quyết định, đặc tả và kiểm thử | |

### Lịch sử thay đổi của bản ghi

Giữ lịch sử cùng bản ghi để tra cứu được cả khi mã đã ngừng sử dụng.

| Ngày (YYYY-MM-DD) | Trạng thái trước và sau | Thay đổi và lý do | Ảnh hưởng đến Client cũ | Tài liệu hoặc kết quả kiểm thử |
| --- | --- | --- | --- | --- |

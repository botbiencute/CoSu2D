# ADR-011 — Kiểm tra tương thích trước khi đăng nhập

Bước 9.1.9.3 · Cập nhật 2027-01-02 · **Approved** · Chưa triển khai hoặc kiểm thử.

## Quyết định

Chỉ hỗ trợ một giao thức v1 giữa Game Client và Game Server. Tách các khái niệm dưới đây để hai bản phát hành khác nhau vẫn có thể chơi cùng khi tương thích.

| Thành phần | Cách dùng |
| --- | --- |
| `GameVersion` và `BuildNumber` | Hiển thị tên bản phát hành. Kiểm tra số build theo chính sách từng nền tảng. Không so sánh chuỗi phiên bản theo thứ tự chữ cái. Chưa đặt build tối thiểu. |
| `ProtocolVersion` | Dùng chính trường `Version = 1` trong [Header](../05-Network/PacketStructure.md). Không thêm trường phiên bản thứ hai. |
| `ContentVersion` | V1 mặc định yêu cầu mã phiên bản nội dung bắt buộc trùng khớp. Tách riêng tài nguyên chỉ dùng để trang trí nếu có. |

Sau khi mở TCP, Client gửi Hello gồm nền tảng, bản game, số build và phiên bản nội dung bắt buộc. Không đưa mật khẩu hoặc token vào Hello. Tên này mô tả vai trò, chưa cấp mã trong [Registry](../05-Network/MessageRegistry.md).

- Nếu phiên bản Header lạ, dừng trước khi diễn giải phần còn lại theo v1, đóng kết nối và ghi lý do nội bộ. Không giả định bên kia đọc được lỗi v1.
- Nếu Header v1 và dữ liệu hợp lệ, Server trả kết quả phù hợp bằng thông báo rõ ràng. Các kết quả gồm cho phép tiếp tục, yêu cầu cập nhật ứng dụng, yêu cầu cập nhật nội dung hoặc thông báo bảo trì.
- Chỉ cho đăng nhập khi qua kiểm tra. Hai bản game khác nhau có thể cùng được chấp nhận nếu cùng v1, đạt điều kiện build và khớp nội dung bắt buộc. Hello thành công chưa cấp quyền chơi hoặc quyền GM.

## Lý do, đánh đổi và tương thích

Kiểm tra sớm giúp phát hiện hai đầu hiểu dữ liệu khác nhau trước khi tạo phiên chơi. Đổi lại, Client ngoài v1 cần cập nhật. Không tự hạ phiên bản. Khi quay lại bản trước, kiểm tra lại cả bộ Server, build theo nền tảng và nội dung tương thích.

Giữ ý nghĩa [MessageId đã phát hành](../05-Network/MessageLifecycle.md) và khóa MessagePack đã phát hành. Thay đổi không tương thích cần thông điệp mới hoặc giao thức mới. Chỉ thêm trường tùy chọn sau khi kiểm thử cả hai chiều cũ và mới. Không tự loại bỏ hỗ trợ Client cũ.

## Khi xem xét lại

Khi cần phục vụ nhiều giao thức đồng thời hoặc thay đổi không tương thích, đối chiếu [kiểm thử V1 và V2](../08-Testing/Performance/BenchmarkPlan.md) và tác động tới Client cũ. Hỗ trợ nhiều giao thức, tải tài nguyên và cập nhật tự động vẫn là **Proposed**.

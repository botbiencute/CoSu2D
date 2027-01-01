# Chiến lược mạng giữa Game Client và Game Server

Cập nhật 2027-01-01 · **Approved** cho lựa chọn TCP theo [ADR-006](../10-Decisions/ADR-006-Network-Protocol.md). Chưa triển khai. Framework và thư viện mạng chưa được chọn.

## Phân tách trách nhiệm

- **Gameplay** gửi yêu cầu và nhận kết quả theo ý nghĩa nghiệp vụ. Module gameplay không trực tiếp mở kết nối, đọc socket hay chọn TCP hoặc UDP. Game Server kiểm tra yêu cầu và có quyền xác nhận trạng thái gameplay cuối cùng.
- **Thông điệp** định nghĩa nội dung, phiên bản, cách nhận biết yêu cầu và phản hồi. Giữ các định nghĩa độc lập với giao thức truyền tải. Chưa chốt định dạng dữ liệu.
- **Truyền tải** chịu trách nhiệm kết nối, gửi nhận và báo lỗi. Với TCP, cần xác định ranh giới thông điệp, xử lý trường hợp một lần đọc chỉ nhận một phần hoặc nhận nhiều thông điệp, và giới hạn kích thước trước khi cấp phát.
- **Lựa chọn đường truyền** nằm ngoài gameplay. Ban đầu mọi nhóm dùng TCP. Giao diện giữa các lớp phải cho phép thay thế hoặc bổ sung đường truyền mà không viết lại quy tắc game.

## Phân loại thông điệp — Proposed

Trước khi thêm loại thông điệp, ghi độ tin cậy cần thiết, phạm vi phải giữ thứ tự, mức nhạy với độ trễ, thời điểm hết giá trị và cách phục hồi khi thiếu dữ liệu. Bảng sau minh họa cách phân loại khi chức năng tương ứng được duyệt.

| Nhóm ví dụ | Độ tin cậy | Thứ tự cần giữ | Độ nhạy với trễ và cách xử lý |
| --- | --- | --- | --- |
| Đăng nhập, đổi bản đồ | Cần kết quả xác nhận | Theo phiên, theo lần chuyển | Chờ trạng thái hợp lệ trước khi nhận cập nhật thuộc bản đồ mới. |
| Giao dịch, thay đổi vật phẩm | Cần kết quả rõ ràng, tránh áp dụng hai lần | Theo giao dịch và phiên bản dữ liệu | Cần phản hồi kịp thời. Khi quá hạn, tra lại kết quả trước khi thử lại. |
| Yêu cầu dùng kỹ năng, kết quả chiến đấu | Phải đối chiếu với Server | Theo hành động và quan hệ phụ thuộc | Rất nhạy với độ trễ. Tách phản hồi hiển thị tạm thời khỏi xác nhận cuối. |
| Bản cập nhật vị trí độc lập | Có thể bỏ bản cũ nếu bản mới đủ để khôi phục | Chỉ nhận trạng thái mới hơn của cùng đối tượng trong cùng phiên | Rất nhạy với độ trễ. Không tích lũy các vị trí đã mất giá trị. |

## Bảo vệ kết nối và quan sát hiệu năng

Dự kiến mã hóa và xác thực kết nối, kiểm tra quyền và dữ liệu đầu vào ở Server. Cơ chế cụ thể chưa chọn. Giữ riêng giao tiếp quản trị theo [ADR-004](../10-Decisions/ADR-004.md). Không chuyển quyền quyết định gameplay cho Client khi thay đổi giao thức.

Đề xuất ghi loại thông điệp, chiều gửi, kích thước, số lượng, thời gian xếp hàng, xử lý và kết quả. Dùng mã đối chiếu tạm thời cho mẫu cần truy vết. Tổng hợp theo cửa sổ thời gian, giới hạn tần suất lấy mẫu và đo chi phí thu thập. Tránh ghi nội dung thông điệp, thông tin định danh và bí mật.

**Performance Monitor — Proposed.** Có thể bổ sung màn hình trong Server Manager để xem độ trễ, hàng đợi, tải Server và lỗi theo thời gian và loại thông điệp. Chưa duyệt phạm vi, giao diện hoặc cách truyền số liệu.

Xem [chỉ số và phương pháp đo](../08-Testing/Performance/NetworkMetrics.md), [kế hoạch đánh giá UDP](UDP-Migration-Plan.md) và [quy tắc bảo mật](../06-Security/README.md).

# ADR-015 — Kết nối lại và đồng bộ trạng thái

Bước 9.1.9.7 · Cập nhật 2027-01-02 · **Approved** về chính sách · Chưa triển khai hoặc kiểm thử.

## Quyết định

Khi mất kết nối, tạm dừng gửi hành động, hủy tác vụ và hàng đợi của kết nối cũ, bỏ phản hồi đến muộn. Chỉ cho phép một tiến trình kết nối lại. Người dùng có thể hủy hoặc thử thủ công.

| Tình huống | Cách xử lý |
| --- | --- |
| Lỗi mạng có khả năng tạm thời | Thử lại có giới hạn, giãn khoảng chờ và thêm độ lệch ngẫu nhiên theo [mốc thử đề xuất](../05-Network/ServerAdminTrialSettings.md). Hết lượt thì dừng, cho phép thử thủ công. |
| Chỉ thấy đầu kia đóng kết nối, không nhận được lý do | Không đoán nguyên nhân. Nếu có căn cứ xem là tạm thời, mọi lần thử vẫn phải nằm trong giới hạn. |
| Người dùng thoát, sai thông tin đăng nhập, tài khoản bị khóa, thiếu quyền Admin, đã nhận thông báo bảo trì, sai phiên bản hoặc xác định vi phạm giao thức | Không tự thử lại. |

Mỗi lần thử tạo kết nối mới. Không đặt lại bộ đếm chỉ vì đã mở TCP. Chỉ đặt lại sau khi kết nối hoạt động ổn định. Khoảng chờ giữa các lần thử tách khỏi thời gian mở TCP.

1. Thực hiện lại [Hello](ADR-011-Protocol-Version.md) và xác thực. Khi cần thông tin đăng nhập, đưa người dùng về màn hình đăng nhập. Không lưu mật khẩu để tự gửi lại. V1 chưa tự phục hồi phiên bằng token.
2. Server kiểm tra lại quyền, không khôi phục quyền GM từ dữ liệu cũ trên Client. Tránh tạo hai nhân vật hoặc hai phiên điều khiển cùng một nhân vật. Chính sách xử lý phiên cũ chưa được duyệt.
3. Trước khi chơi tiếp, lấy từ Server trạng thái nhân vật, vị trí, túi đồ và dữ liệu cần thiết theo các hệ thống đã có. Không phát lại lệnh mua bán, nhận thưởng, sử dụng vật phẩm, luyện cổ, di chuyển hoặc hành động khác từ kết nối cũ.

## Lý do, đánh đổi và tương thích

Làm lại xác thực và đồng bộ có thể khiến người chơi chờ thêm nhưng giúp tránh dùng trạng thái hoặc quyền đã hết hiệu lực. Nếu gửi lệnh mua rồi mất phản hồi, ghi nhận **chưa rõ kết quả**. Đối chiếu giao dịch và trạng thái Server trước khi cho thao tác lại. Khi chưa có cơ chế đối chiếu, không đoán thành công hay thất bại. Chống xử lý trùng phía Server là yêu cầu cho bước thiết kế giao dịch sau này.

Kết nối mới vẫn phải đáp ứng chính sách phiên bản hiện hành. Chỉ xem xét thay đổi khi [R1–R2](../08-Testing/Performance/BenchmarkPlan.md) cho thấy thời gian phục hồi, tải thử lại, quyền hoặc trạng thái cần điều chỉnh. Phục hồi phiên bằng token vẫn là **Proposed**.

Tham khảo [phân loại lỗi tạm thời của Microsoft](https://learn.microsoft.com/en-us/azure/architecture/best-practices/transient-faults) và [rủi ro thử lại thao tác có hệ quả của AWS](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/).

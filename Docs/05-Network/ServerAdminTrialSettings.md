# Mốc thử giao thức v1 trên Server Admin

Cập nhật 2027-01-02 · **Proposed** · Chưa chạy thử. Đây là nơi duy nhất quản lý các giá trị cấu hình thử, chưa phải cấu hình phát hành hay số đo. Bắt đầu với một tài khoản trên [Server Admin](../10-Decisions/ADR-001.md). Hằng số của [khung v1](PacketStructure.md) thuộc đặc tả đã duyệt.

## Kích thước và hàng đợi

Theo [ADR-012](../10-Decisions/ADR-012-Message-Limits.md), chọn mức nhỏ nhất đang áp dụng. Các giới hạn thân tính cho `BodyLength`, chưa gồm Header. Một KiB bằng 1.024 byte.

| Phạm vi | Mốc thử |
| --- | --- |
| Trần toàn cục của phần thân | 65.536 byte |
| Trước xác thực, kể cả Hello | 4.096 byte |
| Ping hoặc Pong | 64 byte |
| Mã thông thường đã đăng ký, chưa có giới hạn riêng | 4.096 byte |
| Trang dữ liệu lớn đã được phép sau xác thực | Tối đa 65.536 byte |
| Mỗi hàng đợi gửi hoặc nhận trên từng kết nối | 64 khung hoặc 256 KiB dữ liệu đợi, chạm ngưỡng nào trước thì áp dụng ngưỡng đó |
| Hàng đợi không tiến triển | Đóng kết nối sau 10 giây |

Khung lớn nhất theo cấu hình thử dài 65.536 + 8 = 65.544 byte. Đây là phép tính lý thuyết. Quy tắc điều tiết hàng đợi theo [ADR-013](../10-Decisions/ADR-013-TCP-Framing.md).

## Thời hạn và nhịp Ping

| Phạm vi theo [ADR-014](../10-Decisions/ADR-014-Heartbeat.md) | Mốc thử |
| --- | --- |
| Mở TCP | 5 giây mỗi lần thử |
| Hoàn tất Hello | 5 giây kể từ khi kết nối |
| Chu kỳ Ping khi ứng dụng hoạt động, sau Hello | 5 giây |
| Nhận trọn một khung | 10 giây từ byte đầu, không gia hạn khi nhận nhỏ giọt |
| Chờ ghi xong một khung | 10 giây |
| Cảnh báo khi không nhận khung hợp lệ sau Hello | 10 giây |
| Đóng kết nối khi không nhận khung hợp lệ sau Hello | 20 giây |
| Mẫu Ping chưa khớp | Tối đa 4 Ping đang chờ, bỏ từng mẫu sau 20 giây |

## Kết nối lại

| Phạm vi theo [ADR-015](../10-Decisions/ADR-015-Reconnection.md) | Mốc thử |
| --- | --- |
| Số lần thử lại khi lỗi tạm thời | Tối đa 5 lần sau lần đầu |
| Khoảng chờ trước từng lần thử lại | 1, 2, 4, 8, 16 giây, lệch ngẫu nhiên tối đa 20% mỗi lần, chưa tính thời gian mở kết nối |
| Đặt lại bộ đếm | Sau 30 giây hoạt động ổn định |

Khi chạy [kế hoạch kiểm thử](../08-Testing/Performance/BenchmarkPlan.md), ghi các giá trị thực sự áp dụng và sai lệch so với bảng này. Phân biệt thời gian chờ với thời gian thao tác và ghi nguyên nhân của hạn đến trước.

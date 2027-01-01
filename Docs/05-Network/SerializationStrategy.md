# Chiến lược tuần tự hóa dữ liệu

Cập nhật 2027-01-02 · **Approved** cho định dạng, nguyên tắc và yêu cầu đánh giá theo [ADR-008](../10-Decisions/ADR-008-Data-Serialization.md). Các yêu cầu v1 về giới hạn và tắt nén đã được duyệt. Chưa chọn thư viện hoặc phiên bản. Chưa triển khai hay kiểm thử.

Tuần tự hóa (Serialization) chuyển dữ liệu thành dạng có thể gửi hoặc lưu. Giải tuần tự hóa (Deserialization) đọc lại dữ liệu từ dạng đó. Ví dụ, một bộ dữ liệu thử có thể lưu bằng JSON. Khi dùng bộ dữ liệu này để thử giao tiếp game, hai phía trao đổi nội dung thông điệp bằng MessagePack.

## Phân tách trách nhiệm — Approved

- **Gameplay** sử dụng dữ liệu có ý nghĩa trong game. Giữ logic nghiệp vụ độc lập với API của thư viện tuần tự hóa để có thể thay thư viện khi cần.
- **Tuần tự hóa** chuyển đổi giữa dữ liệu và nội dung thông điệp. Phải quản lý được phiên bản thông điệp và kiểm tra tương thích giữa các phiên bản. Thay thư viện vẫn cần kiểm tra hai phía đọc đúng dữ liệu của nhau.
- **Truyền tải** xử lý kết nối và gửi nhận theo [chiến lược mạng](NetworkStrategy.md). Tách tuần tự hóa khỏi TCP và cả UDP nếu được duyệt sau này. Theo [ADR-009](../10-Decisions/ADR-009-Packet-Structure.md), lớp Framing xử lý [Header và ranh giới thông điệp TCP](PacketStructure.md). MessagePack chỉ áp dụng cho Payload.

## Bảo vệ dữ liệu — Approved

- MessagePack chỉ biểu diễn dữ liệu. Cơ chế mã hóa đường truyền sẽ được quyết định riêng.
- Theo [ADR-012](../10-Decisions/ADR-012-Message-Limits.md), đọc đúng một giá trị MessagePack từ mỗi Payload. Từ chối dữ liệu thiếu, thừa, sai kiểu hoặc sai giá trị. Giới hạn độ sâu, độ phức tạp, số phần tử, độ dài chuỗi và mảng theo mẫu dữ liệu. Không cho đầu vào tự chọn kiểu C# để khởi tạo. Không cấp phát lớn chỉ dựa vào số phần tử khai báo.
- Giữ khóa MessagePack đã phát hành theo [ADR-011](../10-Decisions/ADR-011-Protocol-Version.md). Tắt cả chế độ nén tự động của thư viện và không giải nén trong v1 theo [ADR-016](../10-Decisions/ADR-016-Compression.md).
- Xử lý an toàn khi thông điệp lỗi. Dữ liệu chưa hợp lệ không được làm thay đổi trạng thái game. Game Server kiểm tra yêu cầu và xác nhận trạng thái cuối cùng.
- Không đưa bí mật hoặc logic đặc quyền vào Client hay thư viện dùng chung với Client. Không ghi mật khẩu, token, bí mật hoặc dữ liệu cá nhân vào nhật ký. Tuân thủ [quy tắc dự án](../../AGENTS.md) cả khi tạo dữ liệu thử và báo cáo.

## Yêu cầu khi đánh giá thư viện — Approved

Các mục dưới đây là điều kiện cần kiểm tra. Chưa có kết luận về khả năng hỗ trợ của bất kỳ thư viện nào.

| Phạm vi | Nội dung cần kiểm tra |
| --- | --- |
| Client và Server | Khả năng sử dụng trên Unity 6.7 LTS và .NET 10 LTS. Kiểm tra cả Client gửi cho Server và Server gửi cho Client. |
| Nền tảng | Client trên Windows, Android và iOS. Game Server trên Windows và Linux theo [định hướng dự án](../../PROJECT.md). |
| Bản dựng Unity | Khả năng đọc và ghi dữ liệu với IL2CPP, biên dịch trước khi chạy (AOT) và loại bỏ mã không được sử dụng (Code Stripping). |
| Phiên bản | Khả năng tương thích khi Client và Server dùng các phiên bản thông điệp khác nhau. Phân biệt phiên bản thông điệp với phiên bản thư viện. |
| Giấy phép và bảo trì | Kiểm tra điều kiện sử dụng thương mại, tình trạng bảo trì và lịch sử cập nhật bảo mật của thư viện tại thời điểm đánh giá. |

## Cách kiểm tra và các điểm còn mở — Proposed

- Dùng dữ liệu thử đã biết kết quả. Kiểm tra hai chiều với các cặp phiên bản dự kiến hỗ trợ, gồm bản cũ gửi cho bản mới và ngược lại. Đối chiếu giá trị sau khi đọc, kể cả chuỗi tiếng Việt. Với cặp không tương thích, kiểm tra khả năng phát hiện lỗi và giữ nguyên trạng thái game.
- Ghi kết quả riêng theo nền tảng và bản dựng. Đánh dấu trường hợp chưa chạy. Dùng [kế hoạch benchmark](../08-Testing/Performance/SerializationBenchmarkPlan.md) để so sánh chi phí chuyển đổi.
- Trước khi đề xuất đổi định dạng, thử quay lại bản Client và Server dùng MessagePack với cùng bộ dữ liệu. Kiểm tra khả năng đọc đúng dữ liệu và phát hiện các phiên bản không tương thích. Việc thay đổi chính thức theo [ADR-008](../10-Decisions/ADR-008-Data-Serialization.md).

Thư viện, giới hạn cấu trúc cụ thể cho từng kiểu dữ liệu và cơ chế mã hóa vẫn cần quyết định riêng. Xem [quy tắc đóng khung và lỗi v1](PacketStructure.md).

# ADR-008 — Chọn MessagePack và JSON theo mục đích sử dụng

Bước 9.1.8 · Cập nhật 2027-01-01 · **Approved** — chủ dự án chọn phương án E.

Chưa chọn thư viện hoặc phiên bản cụ thể. Chưa cài package, triển khai, kiểm thử tương thích hay đo hiệu năng.

## Bối cảnh

[ADR-006](ADR-006-Network-Protocol.md) chọn TCP cho giai đoạn đầu. [ADR-007](ADR-007-Network-Library.md) chọn lớp giao tiếp riêng dùng `System.Net.Sockets`. Hai quyết định này xác định cách vận chuyển dữ liệu. Bước 9.1.8 xác định cách biểu diễn dữ liệu để Game Client và Game Server hiểu nhau, đồng thời giữ các tệp phục vụ con người dễ đọc và chỉnh sửa.

## Quyết định và phạm vi — Approved

| Định dạng | Phạm vi sử dụng |
| --- | --- |
| **MessagePack** | Định dạng ban đầu cho nội dung thông điệp giữa Game Client và Game Server, theo cả hai chiều. |
| **JSON** | Tệp cấu hình phù hợp, dữ liệu phục vụ kiểm thử, báo cáo hiệu năng, nhật ký kỹ thuật có cấu trúc và dữ liệu cần con người đọc hoặc chỉnh sửa thuận tiện. |

Các nhóm thông điệp dự kiến dùng MessagePack gồm đăng nhập và quản lý phiên, tạo và lựa chọn nhân vật, di chuyển và đồng bộ trạng thái, sử dụng cổ trùng và kỹ năng, chiến đấu, quái vật và Boss, chuyển bản đồ, túi đồ, trang bị và vật phẩm, giao dịch, chat trong game và các thông điệp gameplay khác.

Danh sách trên chỉ mô tả phạm vi định dạng. Thiết kế chi tiết các [hệ thống gameplay](../../GAME_DESIGN.md) chưa được duyệt. Giao tiếp giữa [Server Manager và Game Server](ADR-004.md) sẽ được quyết định riêng.

Áp dụng [chiến lược tuần tự hóa](../05-Network/SerializationStrategy.md) để tách việc chuyển đổi dữ liệu khỏi gameplay và truyền tải, cho phép thay thư viện, quản lý phiên bản, kiểm tra tương thích và bảo vệ dữ liệu. Quyết định này giữ nguyên TCP và các điều kiện [đánh giá UDP](../05-Network/UDP-Migration-Plan.md).

## Lý do, ưu điểm và các phương án thay thế

Phương án E dành định dạng nhị phân cho thông điệp game với mục tiêu hạn chế lượng dữ liệu truyền, đồng thời dùng JSON để thuận tiện kiểm tra và chỉnh sửa tệp. Mức tiết kiệm thực tế phụ thuộc dữ liệu và cách triển khai. Chưa có kết quả so sánh của dự án.

| Phương án đối chiếu | Ưu điểm | Hạn chế cần cân nhắc |
| --- | --- | --- |
| Dùng JSON cả trên đường truyền | Có thể đọc trực tiếp dữ liệu văn bản khi kiểm thử. | Chi phí biểu diễn và đọc văn bản cần được đo với thông điệp gửi thường xuyên. |
| Dùng Protocol Buffers cho thông điệp game | Có thể mô tả dữ liệu bằng lược đồ rõ ràng. | Cần đánh giá quy trình quản lý lược đồ, công cụ và khả năng tích hợp trên các nền tảng đích. |
| Dùng định dạng nhị phân tự xây dựng | Có thể tùy chỉnh biểu diễn cho từng nhóm dữ liệu. | Dự án phải tự đặc tả, bảo trì và kiểm thử khả năng đọc dữ liệu giữa các phiên bản. |

## Nhược điểm và rủi ro của phương án E

MessagePack khó đọc trực tiếp khi chẩn đoán lỗi. Hai định dạng có thể biểu diễn cùng dữ liệu khác nhau, nên cần đối chiếu giá trị sau chuyển đổi. Khác biệt giữa thư viện, nền tảng hoặc phiên bản thông điệp có thể khiến hai phía đọc sai dữ liệu. Dữ liệu lỗi hoặc quá phức tạp có thể tiêu tốn tài nguyên. MessagePack không cung cấp mã hóa bảo mật.

## Điều kiện xem xét lại — Approved

1. Đo thực tế theo [kế hoạch benchmark tuần tự hóa](../08-Testing/Performance/SerializationBenchmarkPlan.md). Xác định điểm nghẽn ở khâu chuyển đổi, truyền tải hay gameplay.
2. Tối ưu giải pháp hiện tại và đo lại cùng điều kiện. Chỉ thử định dạng thay thế khi có lý do rõ ràng.
3. So sánh lợi ích, chi phí chuyển đổi và vận hành, tương thích hai chiều, rủi ro và phương án quay lại định dạng đang dùng. Nếu bằng chứng chưa đủ, giữ MessagePack.
4. Chỉ thay đổi quyết định chính thức khi chủ dự án phê duyệt và có ADR mới.

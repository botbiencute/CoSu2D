# DragonBoy250 PC — Phân tích tĩnh bản Client

- Cập nhật ngày 2027-01-01.
- Nguồn là kết quả phân tích tĩnh trước đó do người dùng cung cấp. Lần cập nhật này chỉ ghi nhận kết quả, chưa phân tích lại bản game.
- Các hướng nghiên cứu có trạng thái **Proposed**. Chủ dự án chưa phê duyệt việc áp dụng chúng vào CoChanNhan2D.

## 1. Kết quả quan sát đã xác nhận

| Hạng mục | Kết quả phân tích tĩnh |
| --- | --- |
| Engine | Unity 5.6.7f1 |
| Ngôn ngữ Client | C# |
| Scripting Backend | Mono |
| Nền tảng | Windows 32-bit |
| Scene | Bản build khai báo một Scene. |
| Bản đồ | Có dữ liệu bản đồ riêng. |
| Mạng | Có tham chiếu đến `TcpClient` và `NetworkStream`. |
| Tài nguyên | Có 4.635 đối tượng tài nguyên trong `resources.assets`. |
| Nhóm tài nguyên | Có các nhóm `x1`, `x2`, `x3`, `x4`. |

Một Scene và dữ liệu bản đồ riêng chưa đủ để kết luận cách game nạp hoặc chuyển bản đồ. Các tham chiếu mạng cũng chưa xác nhận giao thức thực tế hoặc công nghệ phía Server.

## 2. Giả thuyết và hướng nghiên cứu — Proposed

Các câu hỏi dưới đây cần được đánh giá theo [mục tiêu của CoChanNhan2D](../../PROJECT.md) và [quy tắc nghiên cứu](README.md).

| Chủ đề | Câu hỏi cần nghiên cứu |
| --- | --- |
| Quản lý bản đồ | Có thể quản lý nhiều bản đồ trong một Scene gameplay như thế nào? |
| Cấu trúc bản đồ | Lưới ô TileMap có phù hợp để biểu diễn bản đồ đi ngang không? |
| Chuyển bản đồ | Khi nào nên dùng điểm chuyển, khi nào nên dùng vùng chuyển bản đồ? |
| Đồ họa nhân vật | Có thể ghép nhân vật từ nhiều bộ phận đồ họa như thế nào? |
| Vật phẩm | Dữ liệu nào thuộc mẫu vật phẩm và dữ liệu nào thuộc từng vật phẩm người chơi sở hữu? |
| Kỹ năng | Làm thế nào để tách dữ liệu mẫu kỹ năng khỏi trạng thái sử dụng của từng nhân vật? |
| Giao diện | Nên chia giao diện thành các màn hình độc lập như thế nào? |
| Mạng và hiển thị | Làm thế nào để tách xử lý mạng khỏi việc hiển thị? |
| Điều khiển | Làm thế nào để hỗ trợ bàn phím, chuột và cảm ứng? |
| Độ phân giải | Nên tổ chức tài nguyên thế nào để tối ưu cho nhiều độ phân giải? |
| Dữ liệu game | Nên tổ chức dữ liệu nhân vật, NPC, nhiệm vụ và quái vật như thế nào? |

## 3. Những nội dung chưa thể xác định

Kết quả phân tích Client hiện có chưa cho biết các thông tin sau về DragonBoy250 PC.

- Ngôn ngữ lập trình Server.
- Công nghệ cơ sở dữ liệu.
- Kiến trúc Server.
- Công cụ quản trị Server.
- Công thức xử lý chiến đấu phía Server.

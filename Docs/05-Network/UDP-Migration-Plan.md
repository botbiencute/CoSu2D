# Kế hoạch đánh giá bổ sung UDP

Cập nhật 2027-01-02 · **Proposed** · Chưa thử nghiệm hoặc triển khai UDP.

[ADR-006](../10-Decisions/ADR-006-Network-Protocol.md) chọn TCP trước để giảm số kênh cần vận hành và có mốc đo nhất quán. Chỉ xem xét UDP khi có bằng chứng cho thấy thông điệp mới, độc lập đang phải chờ dữ liệu cũ. Chuyển giao thức không tự cải thiện thời gian xử lý gameplay.

## Quy trình ra quyết định

1. Đo TCP làm mốc theo [kế hoạch benchmark](../08-Testing/Performance/BenchmarkPlan.md) và [kế hoạch tải](../08-Testing/Performance/LoadTestPlan.md). Lưu cấu hình và số mẫu theo loại thông điệp.
2. Xác định nguyên nhân bằng cách đối chiếu các khoảng thời gian của cùng thao tác. Dùng bảng chẩn đoán bên dưới.
3. Tối ưu TCP và logic hiện tại theo nguyên nhân. Ví dụ, kiểm tra kích thước thông điệp, tần suất gửi, thời gian chờ hàng đợi và xử lý thừa.
4. Đo lại trên cùng bộ bài, cùng mức tải và cùng điều kiện mạng. Lấy bản TCP đã tối ưu làm đối chứng.
5. Nếu vấn đề vẫn tái hiện và phù hợp với UDP, trình chủ dự án đề xuất thử giới hạn một nhóm thông điệp. Chỉ thử trong phạm vi được phép.
6. So sánh A (TCP) và B (TCP kết hợp UDP) bằng cùng bộ kiểm thử. Giữ nguyên định dạng MessagePack theo [ADR-008](../10-Decisions/ADR-008-Data-Serialization.md), thư viện và tùy chọn tuần tự hóa ở cả hai bản. [Đo riêng chi phí chuyển đổi dữ liệu](../08-Testing/Performance/SerializationBenchmarkPlan.md). Đổi thứ tự A/B qua các lần lặp để giảm sai lệch.
7. Trình [báo cáo](../08-Testing/Performance/BenchmarkReportTemplate.md) cho chủ dự án, gồm lợi ích, hồi quy, chi phí vận hành và rủi ro. Nếu bằng chứng chưa đủ, tiếp tục TCP.
8. Ghi nhận quyết định bằng ADR mới. Chỉ đưa UDP vào sử dụng sau khi chủ dự án phê duyệt.

## Phân biệt nguyên nhân

| Dấu hiệu cần đối chiếu trong cùng khoảng đo | Kiểm tra trước khi quy nguyên nhân |
| --- | --- |
| Trễ di chuyển P95/P99 tăng khi có mất gói, truyền lại TCP tăng, thời gian xử lý ổn định | Lặp lại trên mạng sạch và mạng có suy giảm, kiểm tra hàng đợi gửi và dấu hiệu chờ dữ liệu trước trên cùng luồng. Tương quan đơn lẻ chưa chứng minh nguyên nhân. |
| Localhost cũng chậm, hàng đợi hoặc thời lượng tick tăng | Kiểm tra logic gameplay, CPU, GC và truy vấn cơ sở dữ liệu. |
| Server đã trả kết quả nhanh nhưng Client hiển thị muộn | Kiểm tra hàng đợi nhận, luồng chính, FPS và thời gian dựng khung hình. |
| Số lần sửa vị trí tăng dù RTT ổn định | Kiểm tra quy tắc mô phỏng, thứ tự, phiên và cách Client đối chiếu trạng thái Server. |

## Phạm vi thử và các điều kiện bảo vệ

- **Cấu trúc thông điệp** — Giữ định nghĩa gameplay độc lập với truyền tải, hướng tới dùng chung [quy ước MessageId](MessageIdStrategy.md). Việc quy định giao thức được phép cho từng mã thuộc định hướng tương lai. [Header TCP](PacketStructure.md) theo [ADR-009](../10-Decisions/ADR-009-Packet-Structure.md) chỉ áp dụng cho TCP. UDP có thể dùng Header riêng. Chưa chọn cấu trúc Header UDP. Khi có phép thử, giữ mốc TCP theo [v1](NetworkStrategy.md) không nén, đối chiếu riêng thời gian chờ hàng đợi và xử lý. Không suy ra mất gói IP từ Pong không khớp.
- **Có thể thử UDP** với bản cập nhật vị trí hoặc hướng di chuyển độc lập, hết giá trị khi có bản mới. Không bỏ bản mà các cập nhật sau cần làm mốc.
- **Giữ TCP** cho đăng nhập, chuyển bản đồ, giao dịch, thay đổi vật phẩm, kết quả chiến đấu và đồng bộ lại trạng thái đầy đủ. Phân loại theo [chiến lược mạng](NetworkStrategy.md).
- **Thứ tự và mất gói** — Dự kiến phân biệt phiên, bản đồ, đối tượng và số thứ tự. Loại dữ liệu cũ hoặc trùng. Nếu chưa nhận mốc cần thiết, yêu cầu đồng bộ lại qua TCP. Với bản độc lập bị mất, chờ bản mới thay vì gửi lại bản hết hạn. Không giả định hai kênh đến theo cùng thứ tự.
- **An toàn** — Gắn kênh UDP với phiên đã xác thực, bảo vệ tính bí mật và toàn vẹn, chống phát lại. Giới hạn kích thước, tốc độ và lưu lượng tổng của cả hai kênh, giảm nhịp gửi khi có dấu hiệu tắc nghẽn. Server vẫn xác nhận gameplay. Xem [RFC 8085](https://www.rfc-editor.org/rfc/rfc8085.html).
- **Tương thích** — Chỉ thử khi hai đầu cùng hỗ trợ phiên bản và tính năng tương ứng. Giữ TCP cho Client cũ, đường mạng chặn UDP hoặc khi thiết lập kênh thất bại. Việc quay lại TCP phải giữ mức bảo vệ kết nối.

## So sánh và quay lại TCP

Thử trên môi trường do chủ dự án quản lý với một nhóm Client kiểm thử trước. Đề xuất bật từng loại thông điệp bằng tùy chọn có thể tắt. Giữ nguyên dữ liệu, hành động, phần cứng, phiên bản, mức tải và cấu hình mạng giữa A và B. Ghi mọi khác biệt bắt buộc.

So sánh [các chỉ số](../08-Testing/Performance/NetworkMetrics.md) về P95/P99 trễ thao tác, mức sửa vị trí, ngắt kết nối, lưu lượng và CPU. Kiểm tra cả trường hợp mất gói theo đợt, sai thứ tự, trùng gói, Client cũ và mất riêng kênh UDP. Chỉ đề nghị mở rộng nếu cải thiện lặp lại được, trạng thái đúng và chi phí chấp nhận được theo tiêu chí đã thống nhất trước thử nghiệm.

Nếu lợi ích không rõ, xảy ra lệch trạng thái hoặc có lỗi bảo vệ phiên, tắt đường UDP ở cả hai đầu. Ngừng áp dụng gói UDP cũ, xác nhận lại mốc trạng thái từ Server qua TCP, rồi tiếp tục trên TCP. Kiểm tra không áp dụng thao tác hai lần và chạy lại bộ đối chứng trước khi kết luận.

# Kế hoạch benchmark mạng

Cập nhật 2027-01-01 · **Proposed** · Chưa chạy. Mọi con số dưới đây là điều kiện thử hoặc tiêu chí đề xuất, không phải kết quả đo.

Mục tiêu là lập mốc TCP theo [ADR-006](../../10-Decisions/ADR-006-Network-Protocol.md), tìm nguyên nhân chậm và so sánh các phiên bản. Chỉ chạy khi chức năng cần đo đã có, trên môi trường do chủ dự án quản lý và đủ tài nguyên. Dùng tài khoản và dữ liệu thử riêng.

## Ma trận mạng đề xuất

RTT là mục tiêu khứ hồi của đường truyền. Loss là tỷ lệ mất gói cấu hình **mỗi chiều**. Với NET-002 đến NET-006, đề xuất mô phỏng mất ngẫu nhiên độc lập ở hai chiều. Không áp toàn bộ RTT cho mỗi chiều. Đo đường nền trước, chia đều phần trễ cần bổ sung nếu mô phỏng đối xứng. Nếu RTT nền đã cao hơn mục tiêu, đổi môi trường hoặc ghi rõ không đạt điều kiện.

| Mã | RTT mục tiêu | Loss cấu hình | Cách thực hiện và điều cần quan sát |
| --- | --- | --- | --- |
| NET-001 | Localhost | Không thêm mất gói | Client và Server cùng máy, không thêm trễ nhân tạo. Đo chi phí xử lý và tranh chấp CPU. |
| NET-002 | 20 ms | 0% | Mốc mạng ổn định để so với các bài có suy giảm. |
| NET-003 | 50 ms | 0,5% | Theo dõi truyền lại TCP và trễ di chuyển. |
| NET-004 | 100 ms | 1% | Đối chiếu trễ chiến đấu, hàng đợi và hiệu chỉnh vị trí. |
| NET-005 | 150 ms | 3% | Kiểm tra độ trễ đuôi phân bố, thời gian chờ và tính nhất quán. |
| NET-006 | 250 ms | 5% | Theo dõi quá hạn, ngắt phiên và khả năng phục hồi. |
| NET-007 | Nền NET-002 | Ngắt hai chiều 5 giây | Ở giây 60 của cửa sổ đo, chặn toàn bộ lưu lượng thử trong 5 giây rồi khôi phục. Ghi phiên còn sống hay phải kết nối lại. Nếu còn sống, thử riêng việc đóng kết nối và kết nối lại. Kiểm tra đồng bộ trạng thái và thao tác trùng. |
| NET-008 | Dao động 50–150 ms | 0% | Bắt đầu ở 50 ms, luân phiên 50 và 150 ms mỗi 5 giây. So với bài RTT cố định 100 ms, loss 0% để tách ảnh hưởng dao động. |
| NET-009 | 100 ms | Mất theo đợt | Cứ 10 giây từ giây thứ 10, chặn hai chiều 100 ms, ngoài đợt không thêm mất gói. Đo tỷ lệ mất thực, so với mất ngẫu nhiên cùng tỷ lệ và RTT. |

NET-009 quy định thời gian chặn, không bảo đảm tỷ lệ gói mất. NET-002 đến NET-006 thay đổi đồng thời hai yếu tố. Muốn xác định nguyên nhân, chạy thêm cặp đối chứng chỉ thay RTT hoặc chỉ thay loss. Ghi riêng mã biến thể.

## Quy trình lặp lại

1. **Chốt câu hỏi trước khi chạy.** Chọn mã mạng, [bài tải](LoadTestPlan.md), hành động, chỉ số chính và mốc đối chứng. Khai báo tiêu chí so sánh, giới hạn tài nguyên và điều kiện dừng. Với chức năng chưa có, ghi “chưa chạy”.
2. **Ghi môi trường.** Lưu CPU, số lõi khả dụng, RAM, GPU, ổ đĩa, hệ điều hành, sơ đồ bố trí bằng lời, đường mạng và máy tạo tải. Ghi phiên bản và Git commit của từng bản Client, Server, công cụ tạo tải, chế độ build, độ phân giải, giới hạn FPS, cấu hình tick, giới hạn kết nối và thời gian chờ. Ghi phiên bản, cấu hình PostgreSQL, dữ liệu thử và trạng thái bộ nhớ đệm nếu có. Loại bỏ bí mật.
3. **Chuẩn hóa đầu vào.** Cố định trạng thái ban đầu, bản đồ, số người, hành động, nhịp gửi, hạt giống ngẫu nhiên và lịch sự kiện cho từng lần lặp. Ghi phiên bản công cụ mô phỏng mạng, vị trí áp dụng, hai chiều, giới hạn băng thông và cách kiểm tra. Đo cả mạng nền lẫn sau khi cấu hình.
4. **Thực hiện từng lượt.** Đề xuất làm nóng 60 giây sau khi đạt tải, đo 300 giây, lặp độc lập ít nhất 3 lần mỗi tổ hợp. Tách thời gian tăng tải, làm nóng và phục hồi khỏi mẫu chính. Đặt lại dữ liệu thử và điều kiện mạng giữa các lượt. Nếu chưa ổn định, ghi nguyên nhân và điều chỉnh nhất quán cho cả hai phiên bản.
5. **Thu thập.** Theo [quy ước chỉ số](NetworkMetrics.md), lưu thời lượng theo sự kiện và bộ đếm theo cửa sổ 1 giây nếu chi phí cho phép. Đánh dấu thời điểm gây lỗi và phục hồi. Ghi số người thực, RTT, Jitter, loss đo được riêng với cấu hình. Nếu không đo được loss cấp gói, ghi rõ. Ghi cả lỗi và quá hạn. Kiểm tra chi phí giám sát bằng lượt đối chứng tương đương.
6. **Tổng hợp.** Tách từng lượt, loại thông điệp và giai đoạn trước, trong, sau sự cố. Ghi số mẫu và các thống kê phù hợp. Với NET-007 đo từ khi mở lại mạng đến khi Client nhận trạng thái hợp lệ, tách thời gian tạo lại kết nối và đồng bộ. Kiểm tra mất hoặc lặp hành động sau phục hồi.
7. **So sánh.** Giữ nguyên mọi yếu tố ngoài thay đổi đang đánh giá, xen kẽ thứ tự chạy hai bản. So từng cặp với mốc cùng kịch bản. Chênh lệch tuyệt đối bằng giá trị mới trừ giá trị mốc, cùng đơn vị. Chênh lệch tương đối bằng 100 × chênh lệch tuyệt đối / giá trị mốc khi mốc dương. Báo độ dao động giữa các lượt và lý do loại mẫu. Nếu điều kiện khác nhau hoặc thiếu mẫu, chưa kết luận.
8. **Lưu kết quả.** Dùng [mẫu báo cáo](BenchmarkReportTemplate.md), ghi đường dẫn dữ liệu đã loại thông tin nhạy cảm. Tách kết quả quan sát, giả thuyết nguyên nhân và quyết định của chủ dự án.

## Ngưỡng cảnh báo ban đầu — Proposed

- Đề xuất điều tra nếu P95 trễ di chuyển hoặc phản hồi chiến đấu tăng hơn 10% so với mốc dương trong ít nhất 2 trên 3 lượt ghép cặp tương đương. Kiểm tra độ nhiễu trước khi kết luận.
- Khi có tần số tick mục tiêu, đề xuất điều tra nếu P95 thời lượng tick vượt ngân sách mỗi tick. Kiểm tra cả hàng đợi tăng kéo dài.
- Tách lỗi tính đúng đắn như áp dụng giao dịch hai lần khỏi thống kê tốc độ. Không dùng cải thiện độ trễ để bỏ qua lỗi.

Các ngưỡng này chưa được phê duyệt. Chưa có cam kết độ trễ hoặc sức tải. Chỉ xem xét UDP theo [quy trình đánh giá riêng](../../05-Network/UDP-Migration-Plan.md).

# Kế hoạch benchmark mạng

Cập nhật 2027-01-02 · **Proposed** cho kế hoạch kiểm thử · Chưa chạy. Phân biệt hằng số giao thức đã duyệt, cấu hình thử, dữ liệu đầu vào và kết quả đo.

Mục tiêu là lập mốc TCP theo [ADR-006](../../10-Decisions/ADR-006-Network-Protocol.md), tìm nguyên nhân chậm và so sánh các phiên bản. Chỉ chạy khi chức năng cần đo đã có, trên môi trường do chủ dự án quản lý và đủ tài nguyên. Dùng tài khoản và dữ liệu thử riêng.

## Kiểm tra tương thích trước khi đo — Proposed

Khi có bản triển khai [ADR-007](../../10-Decisions/ADR-007-Network-Library.md) và [ADR-009](../../10-Decisions/ADR-009-Packet-Structure.md), thử kết nối hai chiều giữa Client Unity 6.7 LTS và Server .NET 10 LTS trên NET-001. Áp dụng [kế hoạch đánh giá cấu trúc thông điệp](PacketStructureBenchmarkPlan.md) cho các lần đọc TCP bị chia nhỏ hoặc chứa nhiều thông điệp. Đối chiếu số lượng, nội dung và thứ tự ở hai đầu. Kiểm tra việc chuyển kết quả về luồng chính Unity và dùng NET-007 để kiểm tra mất kết nối. Ghi riêng lỗi tương thích và [thời gian từng khâu](NetworkMetrics.md).

Khi so sánh mạng, giữ nguyên định dạng và cách chuyển đổi dữ liệu. Dùng [kế hoạch benchmark tuần tự hóa](SerializationBenchmarkPlan.md) để tách chi phí đọc, ghi MessagePack khỏi truyền tải và xử lý gameplay.

## Kiểm thử giao thức v1 — Proposed

Dùng [mốc thử Server Admin](../../05-Network/ServerAdminTrialSettings.md) làm nguồn cấu hình duy nhất. Bắt đầu bằng một tài khoản được phép, dữ liệu thử riêng và các loại tin đã có bản triển khai. Các số trong ca biên là đầu vào kiểm thử theo bảng mốc hiện tại. Khi thay mốc, tính lại các đầu vào liên quan. Hello, Ping và Pong chưa được cấp mã. Các ca dưới đây chưa xác nhận chức năng đang hoạt động.

### Phiên bản và giới hạn

| Ca | Điều kiện | Thao tác | Kết quả mong đợi | Chỉ số cần thu | Trạng thái |
| --- | --- | --- | --- | --- | --- |
| V1 | Hai build khác nhau đều được phép, cùng giao thức v1 và nội dung bắt buộc | Lần lượt mở TCP và gửi Hello từ mỗi build, thử vào game trước xác thực | Cả hai qua Hello, vẫn phải xác thực. Chưa cấp quyền chơi hay GM. | Thời gian Hello, kết quả từng build, số lần vào game trái phép | Chưa chạy |
| V2a | Header có Version lạ | Gửi Header rồi quan sát phía nhận | Dừng trước khi đọc thân theo v1, ghi lý do nội bộ và đóng kết nối. Không đòi hỏi lỗi trả về theo v1. | Số kết nối đóng, số Payload đã đọc, lý do | Chưa chạy |
| V2b | V1 đúng, nội dung khớp, build dưới mức cho phép của nền tảng khi đã có chính sách build | Gửi Hello với build đó | Yêu cầu cập nhật ứng dụng, chặn đăng nhập. | Kết quả Hello, số lần đăng nhập lọt qua | Chưa chạy |
| V2c | V1 và build hợp lệ, nội dung bắt buộc lệch | Chỉ thay mã nội dung trong Hello | Yêu cầu cập nhật nội dung, chặn đăng nhập. | Kết quả Hello, số lần đăng nhập lọt qua | Chưa chạy |
| V2d | Có hai bản dữ liệu cũ và mới cùng v1 | Kiểm tra trường tùy chọn theo hai chiều cũ/mới, sau đó quay lại bộ Server, build và nội dung cũ | Giữ nghĩa mã và khóa, đọc đúng dữ liệu ở cả hai chiều trước khi chấp nhận thay đổi. Không tự hạ giao thức. | Sai lệch dữ liệu, kết quả từng cặp phiên bản | Chưa chạy |
| L1 | Các trạng thái trước và sau xác thực, mã hợp lệ với từng loại giới hạn và mã lạ | Thử `BodyLength` bằng 0, 1, 4.096, 4.097, 65.536, 65.537 và 4.294.967.295 byte. Chỉ khai báo độ dài khi thử vượt trần. | Từ chối 0, mã lạ, vượt mức nhỏ nhất hoặc tràn số trước cấp phát theo độ dài. Với khung qua bước này, vẫn phải kiểm tra đúng một giá trị MessagePack và đúng kiểu. | Giới hạn áp dụng, lý do từ chối, byte cấp phát, số lần gọi xử lý | Chưa chạy |
| L2 | Sau Hello, có mẫu dữ liệu và giới hạn cấu trúc | Thử riêng Ping có thân 65 byte, lồng quá sâu và khai báo số phần tử bất hợp lý | Từ chối an toàn trước nghiệp vụ, không cấp phát lớn theo khai báo. | Số lỗi theo bước, bộ nhớ đỉnh, số lần gọi xử lý | Chưa chạy |

### Đóng khung, hàng đợi và lỗi

| Ca | Điều kiện | Thao tác | Kết quả mong đợi | Chỉ số cần thu | Trạng thái |
| --- | --- | --- | --- | --- | --- |
| F1 | Chuỗi khung v1 hợp lệ, gồm thân 256 byte nếu được phép | Kiểm tra `00 00 01 00`, lần lượt cắt Header sau byte thứ 1 đến 7, chia nhỏ thân, đưa hai khung liền và nửa khung sau rồi bổ sung phần còn lại | Đọc đúng big-endian, khôi phục từng khung theo thứ tự, giữ phần dở, mỗi khung hoàn chỉnh chỉ chuyển một lần. | Byte đã đọc, số khung đủ, thiếu, trùng, sai thứ tự | Chưa chạy |
| F2a | Đã nhận Header và một phần thân | Ngắt giữa thân, mở kết nối khác | Nhận 0 byte khi yêu cầu đọc dương thì kết thúc, ghi ngắt giữa khung, bỏ phần dở, không lẫn dữ liệu cũ. | Số khung dở, số lần dọn kết nối, số lần gọi xử lý | Chưa chạy |
| F2b | Kết nối mới cho từng biến thể | Thử sai hướng, Flags khác 0, mã lạ, MessagePack hỏng, thiếu hoặc thừa một đối tượng trong cùng thân | Không thực thi gameplay, đóng kết nối, không dò Header tiếp theo. | Số lỗi theo loại, số lần đóng và số hành động thực thi | Chưa chạy |
| F2c | Khung hợp lệ | Thử riêng hành động thiếu quyền trên đối tượng và lỗi nghiệp vụ | Thiếu quyền thì từ chối, ghi sự kiện và không thực thi. Lỗi nghiệp vụ trả thất bại, giữ kết nối. | Số hành động sai quyền, phản hồi, trạng thái kết nối | Chưa chạy |
| F3 | Bên nhận chậm, theo dõi riêng từng chiều | Tạo tải chạm trần số khung, sau đó trần byte ở lượt khác. Thử có tiến triển, ngừng tiến triển và ghi quá hạn. | Điều tiết bên tạo dữ liệu, giới hạn bộ nhớ, đo chờ, đóng một lần theo hạn tới trước. Không bỏ giao dịch âm thầm. | Đỉnh hàng đợi theo khung và byte, bộ nhớ, thời gian chờ, lý do đóng | Chưa chạy |

### Theo dõi, khôi phục và nén

| Ca | Điều kiện | Thao tác | Kết quả mong đợi | Chỉ số cần thu | Trạng thái |
| --- | --- | --- | --- | --- | --- |
| H1 | Sau Hello, còn nhận khung hợp lệ | Thử Pong trùng, quá hạn, sai mã, thuộc kết nối cũ và thiếu một Pong. Theo dõi số mẫu chờ. | Chỉ ghi mẫu đầu tiên đúng cặp trên kết nối hiện tại. Giới hạn và dọn mẫu, không ngắt chỉ vì thiếu một Pong. | RTT P50/P95/P99, biến động RTT, số Pong không khớp, đỉnh mẫu chờ | Chưa chạy |
| H2a | Sau Hello | Cho một phía im lặng, kể cả khi phía kia vẫn gửi ra | Cảnh báo trước khi đóng. Dữ liệu gửi đi không làm mới đồng hồ nhận. | Thời điểm cảnh báo, đóng và nguyên nhân | Chưa chạy |
| H2b | Có khung dở | Gửi từng byte nhỏ giọt đến quá hạn, thử thêm khi nhiều hạn cùng tới | Tính từ byte đầu, áp dụng hạn đến trước, chỉ dọn một lần. | Tuổi khung, loại timeout, số lần dọn | Chưa chạy |
| H2c | Ứng dụng vào nền | Trở lại khi kết nối còn sống rồi lặp lại khi đã mất | Kiểm tra trạng thái, không gửi dồn Ping, chỉ kết nối lại nếu cần. | Nhịp Ping, trạng thái và thời gian phục hồi | Chưa chạy |
| H2d | Chưa mở xong TCP hoặc đã mở nhưng chưa xong Hello | Làm chậm riêng từng bước đến quá hạn | Phân biệt hạn mở TCP với hạn Hello, không cho đăng nhập. | Số timeout từng loại và thời gian đã chờ | Chưa chạy |
| R1a | Mạng chập chờn | Ngắt lặp lại, chỉ mở lại TCP rồi ngắt, hủy lúc chờ, thử đến hết lượt và thử lại thủ công | Không có vòng song song. Chờ đúng lịch và độ lệch, chỉ đặt lại sau khi ổn định, dừng khi hủy hoặc hết lượt. | Số vòng, số lần thử, từng khoảng chờ và thời gian mở TCP | Chưa chạy |
| R1b | Có thông báo bảo trì hoặc Admin bị thu hồi quyền | Thử kết nối lại, làm lại Hello, xác thực và kiểm tra quyền theo từng tình huống | Dừng khi biết lý do không được thử tiếp. Không lấy lại quyền cũ hoặc tạo hai phiên điều khiển. | Lý do dừng, số lần thử ngoài dự kiến, phiên và quyền thực tế | Chưa chạy |
| R2 | Khi đã có giao dịch thử, Server đã trừ tiền | Ngắt trước khi Client nhận phản hồi, nối lại và đối chiếu Server | Đánh dấu chưa rõ kết quả, không tự mua lại. Chưa đối chiếu được thì chưa cho lặp thao tác. | Số lệnh mua, lần trừ tiền, sai lệch trạng thái, thời gian đồng bộ | Chưa chạy |
| C1 | Khung nhỏ và lớn hợp lệ trên v1 | Gửi hai chiều, kiểm tra cờ, tùy chọn thư viện và đường xử lý nhận | Flags bằng 0, không nén hoặc giải nén. Lưu mốc không nén cho so sánh tương lai theo [ADR-016](../../10-Decisions/ADR-016-Compression.md). | Byte thân và toàn khung, CPU, bộ nhớ, GC, RTT, thời lượng khung hình | Chưa chạy |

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

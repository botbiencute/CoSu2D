# Chỉ số hiệu năng mạng và gameplay

Cập nhật 2027-01-02 · **Proposed** · Chưa có dữ liệu đo. Dùng cùng [kế hoạch benchmark](BenchmarkPlan.md) và [mẫu báo cáo](BenchmarkReportTemplate.md).

## Đo đúng khoảng thời gian

Đặt mã đối chiếu tạm thời cho một thao tác, yêu cầu, phản hồi và khung hình tương ứng. Ghi thời lượng bằng đồng hồ đơn điệu trên từng máy, tính theo mili giây (ms). Dùng cùng mã để ghép sự kiện dù đồng hồ hai máy khác nhau.

Với lớp TCP theo [ADR-007](../../10-Decisions/ADR-007-Network-Library.md), đề xuất tách thời gian chờ gửi, ghi vào `NetworkStream`, chờ đọc, phân tách thông điệp và chờ luồng chính Unity xử lý. Ghi riêng theo từng phía. Thời gian chờ đọc có thể gồm cả lúc bên kia chưa gửi dữ liệu. Ghi xong ở một đầu chưa xác nhận đầu kia đã xử lý thông điệp.

Đo riêng [chi phí đóng gói và phân tích thông điệp TCP](PacketStructureBenchmarkPlan.md) và [thời gian tuần tự hóa và giải tuần tự hóa](SerializationBenchmarkPlan.md) ở từng đầu. Khi một khoảng dưới đây đã bao gồm các khâu này, ghi rõ phạm vi để tránh cộng trùng.

| Khoảng cần phân biệt | Mốc đo dự kiến | Cách diễn giải |
| --- | --- | --- |
| Độ trễ mạng | RTT tại tầng truyền tải hoặc gói thăm dò có phản hồi nhanh | Ghi rõ loại RTT. RTT ứng dụng còn gồm chờ và xử lý ở hai đầu. Đường đi và về có thể khác nhau. |
| Độ trễ xử lý Server | Server nhận đủ yêu cầu đến lúc giao phản hồi cho lớp gửi | Đo riêng chờ hàng đợi, chờ tick, xử lý gameplay và thời gian chờ dữ liệu bên trong khoảng này. |
| Độ trễ Database | Từ lúc gửi lệnh tới khi đọc xong kết quả trên Server | Tách thời gian lấy kết nối. Lệnh có thể nằm trong khoảng xử lý Server và chạy song song với lệnh khác. |
| Độ trễ hiển thị Client | Client nhận đủ kết quả đến khung hình đầu tiên có kết quả | Gồm chờ luồng chính và dựng hình. Ghi rõ mốc gửi khung hình hay thời điểm thực sự xuất hiện trên màn hình. |
| Độ trễ toàn bộ thao tác | Client ghi nhận đầu vào đến khung hình thể hiện kết quả Server xác nhận | Bao gồm xử lý đầu vào, truyền hai chiều, xử lý Server và hiển thị. Báo riêng phản hồi dự đoán tại Client. |

**Không trừ trực tiếp thời điểm trên hai máy chưa đồng bộ để đo trễ một chiều.** Nếu không kiểm soát được sai số đồng bộ, chỉ báo RTT và các khoảng cục bộ. Không coi một nửa RTT là số đo một chiều. Không cộng trùng thời gian Database vào thời gian Server, không cộng P95 của các chặng để suy ra P95 toàn thao tác.

## Quy ước đo và tổng hợp

- Ghi mã lần chạy, khoảng lấy mẫu, chiều truyền, loại thông điệp, phiên bản, mức tải và số mẫu hợp lệ. Dùng bộ đếm riêng cho lỗi, quá hạn, mẫu thiếu và lần đặt lại bộ đếm. Không thay mẫu thiếu bằng 0.
- Với tỷ lệ, dùng cùng nhóm sự kiện và cùng cửa sổ quan sát. Mẫu số bằng 0 thì ghi “không áp dụng”. Ghi cả tử và mẫu. Nếu gộp các cửa sổ, tính lại từ tổng tử và tổng mẫu.
- Để tính phân vị, sắp xếp tăng dần n mẫu hợp lệ. Theo quy ước đề xuất, chọn mẫu ở vị trí làm tròn lên của p × n, đếm từ 1. p là tỷ phần cần xét. Không lấy trung bình các phân vị để thay cho phân vị của tập gộp.
- **P50** (p = 0,50) mô tả mức giữa. **P95** (p = 0,95) và **P99** (p = 0,99) là mức mà ít nhất 95% và 99% số mẫu không vượt quá. Với thời gian chờ, hai mức sau giúp phát hiện các lần chậm hiếm gặp. Với FPS, xem thêm các phân vị thấp hoặc thời lượng khung hình cao.
- **Average** là trung bình cộng, bằng tổng giá trị chia số mẫu. **Minimum** và **Maximum** là giá trị nhỏ nhất và lớn nhất. Các thống kê giữ nguyên đơn vị của chỉ số. Nêu cỡ mẫu và thời lượng vì cực trị dễ bị ảnh hưởng bởi nhiễu, P99 với ít mẫu có thể trùng Maximum.
- Chỉ tính phân vị khi có phân bố mẫu thích hợp. Với số đếm tích lũy, lấy chênh lệch theo cửa sổ trước. Giữ riêng từng lần chạy, từng phía và từng loại thông điệp. So sánh với mốc cùng điều kiện.

## 1. Đường truyền

| Chỉ số và đơn vị | Ý nghĩa, cách đo và vị trí thu thập | Cách đọc và giới hạn | Hướng xử lý khi bất thường |
| --- | --- | --- | --- |
| 01. Round Trip Time (RTT) — Thời gian khứ hồi (ms) | Đo Ping/Pong theo [ADR-014](../../10-Decisions/ADR-014-Heartbeat.md). Tách RTT ước tính của hệ điều hành. | RTT ứng dụng gồm chờ và xử lý ở hai đầu. Mẫu quá hạn không có RTT hoàn chỉnh. | Báo P50/P95/P99, biến động RTT, số Pong không khớp và số timeout theo nguyên nhân. Không quy đổi thành tỷ lệ mất gói IP. |
| 02. Jitter — Độ dao động độ trễ (ms) | Tại Client, lấy trị tuyệt đối của hiệu hai RTT liên tiếp cùng loại, cùng phiên, theo thứ tự gửi. Báo phân bố các hiệu này. | Giá trị cao cho thấy trễ thiếu ổn định. Đây là quy ước dao động RTT, phụ thuộc nhịp thăm dò. Bỏ cặp bị thiếu và báo số cặp bị loại. | Kiểm tra biến động hàng đợi, tranh chấp đường truyền, GC và nhịp phản hồi. |
| 03. Packet Loss — Tỷ lệ mất gói (%) | Tại hai đầu đoạn mạng được kiểm soát, đối chiếu từng gói gửi với gói đến theo định danh. Tính 100 × số gói gửi không đến trong hạn / số gói gửi, riêng từng chiều. Dùng bộ giả lập có bộ đếm hoặc luồng thăm dò đánh số khi có thể. | Phân biệt số gói bị bộ giả lập loại với số mất trên toàn đường. Gói muộn, đảo thứ tự và mất mẫu khi thu có thể làm sai số. **Không suy ra mất gói TCP từ số thông điệp ứng dụng nhận được.** | Kiểm tra hạn chờ, chất lượng thu và vị trí rơi gói. Nếu thiếu bằng chứng cấp gói, ghi chưa đo được. |
| 04. TCP Retransmission — Truyền lại TCP (đoạn/giây) | Tại đầu gửi Client hoặc Server, lấy mức tăng bộ đếm đoạn TCP truyền lại của kết nối chia số giây quan sát. | Tăng có thể đi kèm mất gói hoặc xác nhận đến muộn. Bộ đếm toàn máy có thể lẫn kết nối khác. Không quy đổi thẳng thành tỷ lệ mất gói. | Tách theo kết nối, đối chiếu RTT, thứ tự gói và lưu lượng cùng lúc. |
| 05. Upload và Download Bandwidth — Băng thông tải lên và tải xuống sử dụng (Mbit/s) | Tại mỗi đầu, tách byte gửi và nhận. Mỗi chiều bằng 8 × số byte tăng thêm / số giây / 1.000.000. Ghi tầng đo. | Đây là lưu lượng thực dùng, không phải dung lượng tối đa. Byte ứng dụng có thể thiếu phần đầu gói và truyền lại. | So với giới hạn đường truyền, tìm nhóm thông điệp lớn hoặc gửi quá thường xuyên. |

## 2. Thông điệp và hàng đợi

| Chỉ số và đơn vị | Ý nghĩa, cách đo và vị trí thu thập | Cách đọc và giới hạn | Hướng xử lý khi bất thường |
| --- | --- | --- | --- |
| 06. Messages Per Second — Số thông điệp mỗi giây (thông điệp/s) | Tại lớp thông điệp Client và Server, chia số thông điệp hoàn chỉnh cho số giây. Tách gửi, nhận, xử lý và từng loại. | Chênh lệch tốc độ vào và ra kéo dài có thể gây tồn đọng. Một lần đọc TCP có thể chứa nhiều hoặc chưa đủ một thông điệp. | Đối chiếu hàng đợi và số thông điệp bị loại, kiểm tra nhịp phát. |
| 07. Message Queue Length — Độ dài hàng đợi (thông điệp) | Ghi số phần tử đang chờ ở mỗi hàng gửi, nhận và xử lý theo chu kỳ, kèm đỉnh giữa hai lần lấy mẫu nếu có. | Tăng liên tục báo hiệu phía tiêu thụ không theo kịp. Lấy mẫu thưa bỏ sót đỉnh, số phần tử không phản ánh số byte. | Kiểm tra tốc độ vào/ra, dung lượng theo byte và công việc chặn hàng đợi. |
| 08. Message Queue Waiting Time — Thời gian chờ hàng đợi (ms) | Trên cùng tiến trình, trừ thời điểm vào hàng khỏi thời điểm lấy cùng thông điệp ra. Tách từng hàng và loại. | P95 cao cho thấy chờ lâu. Mẫu đã lấy ra bỏ sót phần tử còn tồn hoặc bị hủy. | Ghi tuổi phần tử cũ nhất và số bị hủy, kiểm tra lịch xử lý và điểm nghẽn. |

## 3. Nhịp xử lý, tài nguyên và tải

| Chỉ số và đơn vị | Ý nghĩa, cách đo và vị trí thu thập | Cách đọc và giới hạn | Hướng xử lý khi bất thường |
| --- | --- | --- | --- |
| 09. Server Tick Rate — Tần số cập nhật Server (tick/s) | Tại vòng cập nhật Server, lấy số chu kỳ hoàn thành chia số giây thực. | Thấp hơn nhịp mục tiêu khi có mục tiêu cho thấy nguy cơ chậm mô phỏng. Các tick chạy bù có thể che khoảng ngừng. | Xem khoảng cách giữa các lần bắt đầu tick và thời lượng từng tick. |
| 10. Tick Duration — Thời lượng xử lý một tick (ms/tick) | Tại Server, lấy lúc xong việc trừ lúc bắt đầu tick, gồm chờ bên trong công việc, loại thời gian nghỉ chủ động giữa các tick. | So với ngân sách 1.000 / f ms, với f là tần số mục tiêu tính bằng tick/s nếu đã chọn. Công việc chạy nền có thể nằm ngoài phép đo. | Phân rã tick chậm theo gameplay, khóa, GC và Database. |
| 11. CPU Usage — Mức sử dụng CPU (%) | Theo tiến trình Client, Server và bộ tạo tải. Tính 100 × thời gian CPU đã dùng / (thời gian thực × số lõi logic khả dụng), hai thời gian cùng đơn vị. | Tỷ lệ toàn bộ thấp vẫn có thể che một luồng bão hòa. Công cụ có thể chuẩn hóa khác nhau. | Xem từng luồng và giới hạn CPU, tìm tác vụ chiếm thời gian trong tick chậm. |
| 12. Memory Usage — Bộ nhớ sử dụng (MiB) | Lấy mẫu bộ nhớ vật lý thường trú của từng tiến trình từ hệ điều hành. Chia số byte cho 1.048.576. Ghi riêng vùng nhớ do môi trường chạy quản lý. | Tăng liên tục sau làm nóng cần điều tra. Bộ nhớ chia sẻ, bộ nhớ đệm và khác biệt hệ điều hành làm lệch so sánh. | Lặp lại cùng chu kỳ tải, xem bộ nhớ sau giảm tải và tìm đối tượng bị giữ lâu. |
| 13. Garbage Collection (GC) — Thu gom bộ nhớ (lần/phút, ms tạm dừng) | Tại môi trường chạy Client và Server, đếm lần thu gom mỗi phút và đo từng khoảng tạm dừng nếu công cụ hỗ trợ. | Nhiều lần thu gom chưa chắc gây đứng hình. Thời gian thu gom nền khác thời gian tạm dừng. Công cụ đo có thể tạo thêm tải. | Đối chiếu khoảng dừng với tick dài, khung hình chậm và nguồn cấp phát bộ nhớ. |
| 14. Concurrent Players — Số người chơi đồng thời (người) | Server đếm người chơi thử duy nhất đang có phiên gameplay hoạt động tại mỗi lần lấy mẫu. Tách số kết nối mạng. | Thấp hơn tải yêu cầu có thể do đăng nhập lỗi, phiên treo hoặc bộ tạo tải yếu. Kết nối lại có thể làm đếm trùng. | Đối chiếu số vào, rời, phiên hết hạn và số Client đang thực sự hoạt động. |

## 4. Trải nghiệm và dịch vụ phụ thuộc

| Chỉ số và đơn vị | Ý nghĩa, cách đo và vị trí thu thập | Cách đọc và giới hạn | Hướng xử lý khi bất thường |
| --- | --- | --- | --- |
| 15. Movement Delay — Độ trễ di chuyển (ms) | Trên Client có đồ họa, đo từ đầu vào di chuyển đến khung hình đầu tiên phản ánh vị trí được Server xác nhận cho đầu vào đó. | P95 cao báo chậm phản hồi. Dự đoán cục bộ có thể hiển thị trước xác nhận. Client mô phỏng chỉ đo được đến khi nhận phản hồi. | Tách thời gian chờ gửi, tick, nhận và dựng hình. So với tần suất sửa vị trí. |
| 16. Combat Response Delay — Độ trễ phản hồi chiến đấu (ms) | Trên Client, đo từ thao tác đến khung hình đầu tiên thể hiện kết quả cùng mã do Server xác nhận. Tách chấp nhận, từ chối và quá hạn. | Có thể gồm thời gian chờ theo luật kỹ năng. Hoạt ảnh bắt đầu sớm không chứng minh đã có kết quả. | So cùng loại hành động, tách thời gian chủ ý, hàng đợi, xử lý Server và hiển thị. |
| 17. Position Correction — Hiệu chỉnh vị trí (đơn vị thế giới, lần/người/phút) | Client so vị trí dự đoán và vị trí Server ở cùng tick trước khi làm mượt. Độ lệch 2D bằng √(Δx² + Δy²), với Δx, Δy là chênh lệch hai trục theo đơn vị thế giới. Chia số lần sửa cho tổng số phút người chơi hoạt động. | Sửa lớn hoặc thường xuyên có thể gây giật. Khác tick, đổi bản đồ hoặc dịch chuyển hợp lệ làm sai kết quả. Chưa có dự đoán thì ghi không áp dụng. | Đối chiếu dữ liệu đầu vào và tick, kiểm tra thứ tự cập nhật, tách các lần đổi vị trí chủ ý. |
| 18. Disconnect Rate — Tỷ lệ phiên mất kết nối (%) | Tại Server, lấy 100 × số phiên có ngắt bất thường / số phiên từng hoạt động trong cửa sổ. Đếm mỗi phiên một lần, ghi riêng ngắt chủ động và ngắt do kịch bản. | Cửa sổ dài và kết nối lại nhiều làm thay đổi mẫu số. Server có thể phát hiện muộn do thời gian chờ. | Đối chiếu lý do ở hai đầu, thời điểm ngắt mạng và tỷ lệ kết nối lại thành công. |
| 19. Database Latency — Độ trễ cơ sở dữ liệu (ms/lệnh) | Tại Game Server, đo từ gửi lệnh đến đọc xong kết quả theo nhóm truy vấn. Đo riêng thời gian lấy kết nối và lỗi quá hạn. | P95 tăng có thể đến từ đường truyền, khóa, kích thước kết quả hoặc truy vấn. Không đồng nhất với thời gian thực thi trong PostgreSQL. | Đối chiếu thống kê Database, thời gian chờ khóa và số kết nối khả dụng. Không ghi dữ liệu truy vấn nhạy cảm. |
| 20. Client FPS — Số khung hình Client mỗi giây (khung/s) | Trên Client Unity có đồ họa, chia số khung hình hoàn thành cho số giây thực trong từng cửa sổ. Ghi kèm ms/khung hình. | FPS thấp hoặc thời lượng khung hình tăng có thể làm cảm giác điều khiển chậm dù mạng ổn. VSync, giới hạn FPS và Editor ảnh hưởng kết quả. | So cùng bản build, độ phân giải và cấu hình hiển thị. Kiểm tra tải luồng chính, GPU và GC. |

## Cơ sở phương pháp

Tham khảo [RTT trong RFC 2681](https://www.rfc-editor.org/rfc/rfc2681.html), [sai số đồng hồ trong RFC 7679](https://www.rfc-editor.org/rfc/rfc7679.html), [giới hạn thời gian xác định mất gói trong RFC 7680](https://www.rfc-editor.org/rfc/rfc7680.html) và [các cách mô tả biến thiên độ trễ trong RFC 5481](https://www.rfc-editor.org/rfc/rfc5481.html). Các mốc đo ứng dụng và cách tính Jitter ở trên là quy ước đề xuất riêng cho dự án.

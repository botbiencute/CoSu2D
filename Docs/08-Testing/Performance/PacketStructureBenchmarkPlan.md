# Kế hoạch đánh giá cấu trúc thông điệp TCP

Cập nhật 2027-01-02 · **Proposed** · Chưa chạy benchmark. Chưa có kết quả đo hoặc cam kết sức chứa Server.

## Câu hỏi và phạm vi so sánh

Dùng [giai đoạn 1 của ADR-009](../../05-Network/PacketStructure.md) làm mốc. Đánh giá chi phí Header theo kích thước Payload, tần suất gửi và số Client. Kiểm tra khả năng tách đúng thông điệp khi các lần đọc TCP trả về lượng dữ liệu khác nhau.

| Biến thể | Cách dùng trong đánh giá |
| --- | --- |
| Header 8 byte | Mốc thiết kế đã duyệt, `Flags = 0`, không có phần mở rộng. |
| Header 4 byte và 24 byte | Hai kích thước đối chiếu lý thuyết hoặc mô phỏng. Chưa có đặc tả để coi chúng là các cấu trúc tương thích với giao thức đã duyệt. |
| Header linh hoạt theo từng loại thông điệp | Mô phỏng tỷ lệ từng loại và số byte mở rộng thực sự cần cho mỗi loại. Không mặc định mọi thông điệp đều mang đủ trường mở rộng. |

Chỉ so sánh tốc độ xử lý giữa các bản có chức năng và kiểm tra dữ liệu tương đương. Nếu chỉ thay số byte giả lập, ghi rõ giới hạn của phép so sánh. Không thay Header đang dùng để chạy thử khi chưa được phép.

## Chỉ số và cách đo

Gọi `H` là kích thước toàn bộ Header, `P` là kích thước Payload và `T` là kích thước thông điệp hoàn chỉnh. Cả ba tính bằng byte ở tầng ứng dụng, chưa tính chi phí TCP/IP và truyền lại.

| Chỉ số | Cách tính hoặc mốc đo |
| --- | --- |
| Header Size | `H` bằng tổng số byte của Base Header và Extended Header thực sự có mặt. |
| Payload Size | `P` là số byte dữ liệu MessagePack. Khi có phần mở rộng, trừ số byte phần mở rộng khỏi `BodyLength` để xác định `P`. |
| Total Message Size | `T = H + P`. Theo ADR-009, kiểm tra chéo với `8 + BodyLength`, tránh tính phần mở rộng hai lần. |
| Header Overhead Ratio | Tỷ trọng Header trong toàn thông điệp bằng `100 × H / T` (%). Với nhiều thông điệp, lấy 100 nhân tổng byte Header chia tổng byte thông điệp. Chỉ tính khi mẫu số dương. |
| Messages Per Second | Số thông điệp hoàn chỉnh mỗi giây, tách theo loại và chiều. Đếm riêng số lần đọc TCP. |
| Bandwidth In/Out | Đo lưu lượng vào và ra riêng (Mbit/s), ghi tầng đo. Phân biệt với lưu lượng suy ra từ kích thước và nhịp gửi giả định. |
| Framing Time | Phía gửi, từ khi có sẵn Payload tới khi đóng gói xong thông điệp, tính bằng micro giây (µs) mỗi thông điệp. Loại thời gian ghi ra mạng. |
| Parsing Time | Phía nhận, thời gian đọc và kiểm tra Header, xác định ranh giới và tách Payload (µs). Cộng các khoảng xử lý của cùng thông điệp, loại thời gian chờ thêm byte và giải tuần tự hóa. Nếu chỉ đo được theo lô, ghi rõ đơn vị và số thông điệp trong lô. |
| Memory Allocation | Số byte cấp phát trong mỗi khâu chia cho số thông điệp được xử lý ở khâu đó. Ghi riêng trường hợp lỗi và phạm vi đo. |
| CPU Usage | Mức sử dụng CPU (%) theo tiến trình Client, Server và công cụ tạo tải. |
| P50, P95 và P99 Latency | Tính riêng từ mẫu thời lượng đóng gói (µs), phân tích (µs) và độ trễ toàn thao tác (ms). Đo độ trễ toàn thao tác trực tiếp, bao gồm cả thời gian chờ. |
| Số thông điệp lỗi | Đếm theo nguyên nhân, tách lỗi Header, lỗi Payload và trường hợp ngắt giữa chừng. Không đếm mỗi lần đọc thiếu là một lỗi. Khi không xác định được ranh giới, báo số sự cố quan sát được riêng. |
| Độ dài hàng đợi gửi và nhận | Ghi số thông điệp chờ và mức cao nhất của từng hàng đợi. Theo dõi riêng số byte còn chờ ghép đủ thông điệp. |

Dùng [quy ước đo mạng](NetworkMetrics.md) cho đơn vị, phân vị, số mẫu và chi phí giám sát. Tách chi phí [tuần tự hóa](SerializationBenchmarkPlan.md), truyền tải và gameplay khỏi thời gian đóng gói và phân tích.

## Kịch bản và kết quả mong đợi

| Kịch bản | Điều cần kiểm tra |
| --- | --- |
| Thông điệp nhỏ, tần suất cao | So sánh tỷ trọng Header, lưu lượng, tốc độ xử lý, CPU và hàng đợi theo nhịp gửi. |
| Thông điệp lớn | Theo dõi cấp phát và độ trễ. Đối chiếu ca L1, L2 theo [mốc thử Server Admin](../../05-Network/ServerAdminTrialSettings.md). |
| Nhiều thông điệp trong một lần đọc | Tách đủ, đúng thứ tự, mỗi thông điệp đúng một lần. Thử thêm phần đầu của thông điệp tiếp theo ở cuối lần đọc. |
| Một thông điệp qua nhiều lần đọc | Chia ở giữa Base Header, ngay sau Header và trong Payload. Chỉ chuyển tiếp sau khi đủ dữ liệu, kết quả giống khi đọc liền. |
| Ngắt kết nối giữa chừng | Ngắt khi đang đọc Header hoặc Payload. Phần thiếu không gây thay đổi gameplay hay lẫn vào kết nối mới. |
| Thông điệp không hợp lệ | Thử độ dài gây tràn khi tính tổng, cờ chưa hỗ trợ, Header và Payload không khớp. Kiểm tra mã không hợp lệ theo [kế hoạch kiểm tra MessageId](../README.md) và phiên bản sai theo [ca V2a](BenchmarkPlan.md). Không cấp phát theo độ dài chưa kiểm tra hoặc áp dụng dữ liệu lỗi. |
| Nhiều Client đồng thời | Theo [kế hoạch tải](LoadTestPlan.md), giữ cùng hỗn hợp thông điệp mỗi phiên. Đo từng chiều và kiểm tra không trộn dữ liệu giữa các kết nối. |

## Quy trình và bằng chứng

1. Dùng cùng chuỗi byte hợp lệ, thay đổi cách chia các lần đọc trong bài kiểm tra cục bộ. Với thử nghiệm qua TCP, ghi cách dữ liệu thực sự đến. Một lần gửi có thể tương ứng với nhiều lần đọc và ngược lại.
2. Áp dụng [quy trình benchmark chung](BenchmarkPlan.md). Cố định Payload, phiên bản phần mềm, phần cứng, điều kiện mạng, kịch bản, nhịp gửi và tải khi so sánh các biến thể Header. Đối chiếu số lượng, thứ tự và nội dung trước khi so sánh tốc độ.
3. Dùng [mẫu báo cáo chung](BenchmarkReportTemplate.md). Ghi riêng **tính toán lý thuyết** từ công thức, **mô phỏng** với giả định và cấu hình đã dùng, **kết quả benchmark thực tế** từ bản triển khai kèm môi trường và số mẫu. Đánh dấu phần chưa chạy hoặc chưa đo được. Không suy ra sức chứa Server từ phép tính kích thước.

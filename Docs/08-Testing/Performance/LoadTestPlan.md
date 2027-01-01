# Kế hoạch kiểm thử tải Game Server

Cập nhật 2027-01-01 · **Proposed** · Chưa chạy, chưa có Client mô phỏng. Các mức dưới đây là mục tiêu khảo sát, không phải cam kết sức chứa.

## Phạm vi và mức tải

Chỉ thử trên môi trường thuộc quyền quản lý của chủ dự án, được phép kiểm thử và phù hợp với phần cứng. Dùng dữ liệu thử cách ly. Không dùng tài khoản hay dữ liệu người chơi thật. Giữ nguyên giới hạn truy cập của Server Admin. Một tài khoản Admin không mặc nhiên cho phép tạo nhiều phiên thử.

| Số người chơi đồng thời dự kiến | Mục tiêu khảo sát |
| --- | --- |
| 1 | Xác nhận kịch bản đúng và lấy mốc đơn lẻ. |
| 10 | Kiểm tra nhiều phiên và đồng bộ cơ bản. |
| 50 | Quan sát biến động theo mật độ người chơi. |
| 100 | Theo dõi thời lượng tick và tải xử lý thông điệp. |
| 200 | Kiểm tra hàng đợi, bộ nhớ và thời gian truy cập dữ liệu. |
| 500 | Chỉ thử nếu cả Server và bộ tạo tải còn đủ tài nguyên. |
| 1000 | Mức khảo sát cao nhất trong kế hoạch, có thể bỏ qua nếu môi trường không đáp ứng. |

## Kịch bản đề xuất

Chỉ chạy từng kịch bản sau khi chức năng tương ứng được xác nhận và triển khai. Lưu chuỗi hành động và thời điểm thực hiện để phát lại. Không coi danh sách này là quyết định thiết kế gameplay.

| Mã | Hành động mô phỏng | Đối chiếu |
| --- | --- | --- |
| LOAD-01 | Đứng yên sau khi vào game. | Chi phí duy trì phiên, lưu lượng nền, bộ nhớ. |
| LOAD-02 | Di chuyển liên tục theo đường cố định. | Trễ di chuyển, số thông điệp, mức sửa vị trí. |
| LOAD-03 | Nhảy và đổi hướng theo lịch cố định. | Thứ tự đầu vào, hiệu chỉnh vị trí và thời lượng tick. |
| LOAD-04 | Tập trung nhiều người trong cùng bản đồ, đối chứng bằng cùng số người phân bố trên nhiều bản đồ nếu có. | Lưu lượng gửi ra, CPU và hàng đợi theo bản đồ. |
| LOAD-05 | Sử dụng kỹ năng và cổ trùng theo chuỗi hợp lệ. | Thời gian xác nhận, số lần chấp nhận và từ chối. |
| LOAD-06 | Nhiều người chiến đấu với cùng Boss. | Trễ chiến đấu, tính thống nhất của trạng thái và tải tick. |
| LOAD-07 | Chuyển bản đồ theo thứ tự lặp lại. | Thời gian sẵn sàng, phiên còn sót và cập nhật sai bản đồ. |
| LOAD-08 | Thực hiện giao dịch bằng dữ liệu thử, ghi mã đối chiếu từng thao tác. | Độ trễ Database, kết quả cuối, giao dịch thiếu hoặc lặp. |
| LOAD-09 | Mất kết nối và kết nối lại theo NET-007, thử từng nhóm rồi đồng thời nếu an toàn. | Số phiên thật, thời gian phục hồi và đồng bộ lại. |

## Cách tăng tải và dừng

1. Chọn cặp mã NET và LOAD theo [quy trình benchmark](BenchmarkPlan.md). Chạy riêng từng hành động trước. Nếu trộn, lưu tỷ lệ, lịch, hạt giống và nhịp hành động mỗi người. Không dùng bài một người cho kịch bản đòi hỏi nhiều người.
2. Bắt đầu thấp nhất có thể. Đề xuất thêm một phiên mỗi giây, ghi tốc độ thực tế. Cho mỗi mức tải thời gian ổn định, làm nóng, đo và lặp như benchmark. Ghi số phiên yêu cầu, kết nối thành công và thực sự hoạt động.
3. Theo dõi riêng máy tạo tải, Client có đồ họa, Game Server và Database bằng [bộ chỉ số](NetworkMetrics.md). Với máy dùng chung, báo rõ tranh chấp tài nguyên. Nếu bộ tạo tải không giữ đúng nhịp, kết quả chưa thể đại diện sức chứa Server.
4. Trước mỗi lượt, đặt giới hạn CPU, RAM và thời gian chờ phù hợp máy thử. Dừng tăng tải khi chạm giới hạn, hàng đợi tăng không hồi phục, ngắt phiên hàng loạt hoặc sai trạng thái. Khi có rủi ro dữ liệu, dừng bài, lưu bằng chứng đã lọc và phục hồi môi trường thử.
5. Hạ tải, kiểm tra số phiên và tài nguyên trở về mức ổn định. Ghi mức đạt được, thời lượng, nguyên nhân dừng và các mức chưa chạy vào [báo cáo](BenchmarkReportTemplate.md). Không ngoại suy sức chứa từ mức thấp hơn.

## Client mô phỏng không đồ họa — Proposed

Dự kiến dùng Client không kết xuất hình ảnh để tái hiện kết nối, thông điệp và hành động hợp lệ theo lịch, đồng thời kiểm tra kết quả do Server xác nhận. Mỗi phiên có trạng thái thử riêng và chỉ được cấp quyền cần thiết. Ghi cả nhịp hành động dự kiến và nhịp thực để phát hiện bộ tạo tải chậm.

Đối chiếu hành vi một phiên với Client Unity trước khi nhân tải. Dùng một Client có đồ họa để đo FPS và thời điểm hiển thị nếu cần, ghi rõ phiên đó có nằm trong tổng số người hay không. Client mô phỏng chỉ đo được tới lúc nhận kết quả. Chưa lựa chọn công nghệ hoặc xây dựng công cụ này.

# ADR-006 — Dùng TCP trước, đánh giá UDP sau

Bước 9.1.6 · Cập nhật 2027-01-01 · **Approved** — chủ dự án chọn phương án E.

## Phạm vi và quyết định

[Game Client và Game Server](../../PROJECT.md) sẽ giao tiếp qua TCP trong giai đoạn đầu. Tách giao thức khỏi gameplay để có thể bổ sung UDP sau này. Chưa triển khai TCP hay UDP, chưa đo hiệu năng. Lựa chọn thư viện TCP được ghi riêng tại bước 9.1.7 trong [ADR-007](ADR-007-Network-Library.md). Giao thức giữa Server Manager và Game Server vẫn chưa được chọn.

## Các phương án đã cân nhắc

| Phương án | Ưu điểm | Hạn chế |
| --- | --- | --- |
| A. TCP | Cung cấp luồng byte tin cậy, đúng thứ tự. | Cần tự xác định ranh giới thông điệp. Khi thiếu byte, các dữ liệu sau trên cùng luồng có thể phải chờ. |
| B. UDP | Có thể xử lý từng gói độc lập và bỏ cập nhật đã lỗi thời. | Phải xử lý mất, trùng, sai thứ tự và kiểm soát tắc nghẽn phù hợp với ứng dụng. |
| C. WebSocket | Có sẵn khung thông điệp và khả năng tích hợp với trình duyệt. | Dạng WebSocket trên TCP vẫn chịu ảnh hưởng của việc chờ dữ liệu trước đó. Dự án chưa đặt yêu cầu chạy trong trình duyệt. |
| D. TCP và UDP ngay từ đầu | Có thể tách luồng theo yêu cầu từng nhóm thông điệp. | Cần phối hợp hai kênh, bảo vệ phiên và kiểm thử nhiều tình huống hơn trước khi có số đo. |
| E. TCP trước, đánh giá UDP sau | Có một đường truyền ban đầu để kiểm thử và làm mốc so sánh. | Phải tách lớp truyền tải ngay từ đầu. Nếu cần UDP, sẽ phát sinh thêm công việc tích hợp và kiểm tra tương thích. |

## Lý do và hệ quả

Ưu tiên sớm có bản thử nghiệm trên [Server Admin](ADR-001.md). Với một giao thức, nhóm có thể tập trung kiểm tra tính đúng đắn của thông điệp và cách Server xác nhận thao tác. Phương án E giữ chi phí ban đầu gần phương án A, đồng thời yêu cầu chuẩn bị khả năng thay đổi giao thức và đo hiệu năng.

TCP không tự xác nhận một thao tác game đã được xử lý. Khi mất kết nối, phải đối chiếu trạng thái với Server trước khi lặp lại thao tác có hệ quả. Áp dụng [chiến lược mạng](../05-Network/NetworkStrategy.md) để phân loại thông điệp và theo dõi thời gian chờ.

## Khi nào xem xét lại

Chỉ đề xuất thử UDP khi [benchmark](../08-Testing/Performance/BenchmarkPlan.md) lặp lại cho thấy độ trễ ảnh hưởng gameplay, đã loại trừ các nguyên nhân khác và tối ưu TCP nhưng vấn đề vẫn còn ở thông điệp có thể bỏ bản cũ. Cần so sánh cùng điều kiện, đánh giá chi phí, tính đúng đắn và khả năng quay lại TCP. Việc bổ sung UDP cần kết quả đo, kiểm thử, phê duyệt của chủ dự án và ADR mới theo [kế hoạch đánh giá UDP](../05-Network/UDP-Migration-Plan.md).

Căn cứ kỹ thuật gồm [RFC 9293 về TCP](https://www.rfc-editor.org/rfc/rfc9293.html#section-2.2), [RFC 8085 về UDP](https://www.rfc-editor.org/rfc/rfc8085.html) và [RFC 6455 về WebSocket trên TCP](https://www.rfc-editor.org/rfc/rfc6455.html#section-1.2).

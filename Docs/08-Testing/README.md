# Kiểm thử

Giúp người khác lặp lại phép thử và phân biệt kết quả mong đợi với kết quả thực tế.

## Kiểm tra MessageId — Proposed

Cập nhật 2027-01-02. Các tình huống sau dựa trên [ADR-010](../10-Decisions/ADR-010-MessageId.md). Hiện có thể đối chiếu tài liệu. Chưa có bản ghi chức năng hoặc mã nguồn để kiểm thử khi chạy.

| Phạm vi | Điều cần kiểm tra và kết quả mong đợi |
| --- | --- |
| [Quy hoạch](../05-Network/MessageIdStrategy.md) | So sánh tên nhóm và hai đầu từng khoảng với quy hoạch ban đầu. Các khoảng phải phủ đủ 0–65535, không chồng lấn hoặc bỏ sót. Kiểm tra riêng các biên Invalid, Reserved, GM và Testing. |
| [Registry](../05-Network/MessageRegistry.md) | Đối chiếu cả thay đổi đồng thời. Phát hiện mã trùng, tên trùng, sai nhóm, xung đột với mã đã giữ chỗ hoặc đã ngừng sử dụng. Kiểm tra liên kết tới Response khi có. |
| [Vòng đời](../05-Network/MessageLifecycle.md) | Đối chiếu lịch sử trước và sau thay đổi. Phát hiện đổi nghĩa hoặc dùng lại mã đã phát hành. Theo [chính sách v1](../10-Decisions/ADR-011-Protocol-Version.md), thử với Client cũ trong phạm vi hỗ trợ và ghi riêng trường hợp chưa kiểm tra. |
| Triển khai hai phía | Với thông điệp đang sử dụng, đối chiếu Handler, hướng truyền, loại, Payload và trạng thái kết nối với Registry. Mã không hợp lệ hoặc sai quyền không được làm thay đổi gameplay. |
| GM và Testing | Xác nhận Server kiểm tra quyền từng hành động, Client thông thường không có chức năng quản trị nội bộ và Server chính thức mặc định tắt chức năng chỉ dùng để thử. |

## Giao thức v1 — Proposed

Xem [kế hoạch kiểm thử V1–C1](Performance/BenchmarkPlan.md) cho phiên bản, giới hạn, đóng khung, Ping/Pong, kết nối lại và tắt nén. Dùng [mốc thử Server Admin](../05-Network/ServerAdminTrialSettings.md). Chưa chạy các ca này.

## Hiệu năng mạng và tuần tự hóa

Các phương pháp dưới đây ở trạng thái **Proposed**. Chưa chạy kiểm thử.

1. [NetworkMetrics](Performance/NetworkMetrics.md) — 20 chỉ số, cách đo và giới hạn.
2. [BenchmarkPlan](Performance/BenchmarkPlan.md) — Điều kiện mạng, quy trình lặp lại và so sánh phiên bản.
3. [LoadTestPlan](Performance/LoadTestPlan.md) — Mức tải, hành động và giới hạn thử nghiệm.
4. [SerializationBenchmarkPlan](Performance/SerializationBenchmarkPlan.md) — Đo riêng chi phí chuyển đổi dữ liệu và so sánh định dạng.
5. [PacketStructureBenchmarkPlan](Performance/PacketStructureBenchmarkPlan.md) — Kích thước Header, chi phí đóng gói và phân tách thông điệp TCP.
6. [BenchmarkReportTemplate](Performance/BenchmarkReportTemplate.md) — Mẫu chung cho mạng, cấu trúc thông điệp và tuần tự hóa.

Xem [chiến lược mạng](../05-Network/NetworkStrategy.md) để xác định phạm vi cần đo.

## Nội dung lưu tại đây

Test Plan, Test Cases, Unit Test, Integration Test, Gameplay Test, Regression Test, Performance Test, danh sách lỗi và kết quả kiểm thử.

## Khi nào cần tạo hoặc cập nhật

Tạo ca kiểm thử khi đã xác định hành vi cần kiểm tra. Cập nhật khi yêu cầu thay đổi, sau mỗi lần kiểm thử liên quan hoặc khi phát hiện và kiểm tra lại lỗi.

[Trở về mục lục tài liệu](../README.md)

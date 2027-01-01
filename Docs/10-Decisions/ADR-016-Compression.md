# ADR-016 — Tắt nén dữ liệu gameplay trong v1

Bước 9.1.9.8 · Cập nhật 2027-01-02 · **Approved** cho v1 · Chưa triển khai hoặc đo hiệu năng.

## Quyết định và lý do

Tắt nén toàn bộ đường truyền gameplay, kể cả nén tự động của [thư viện tuần tự hóa](../05-Network/SerializationStrategy.md). V1 luôn dùng `Flags = 0`. Không giải nén đầu vào v1. Từ chối cờ lạ theo [đặc tả khung TCP](../05-Network/PacketStructure.md). Chưa cấp bit, chọn thuật toán hay cài thư viện nén.

Giữ một cách đọc Payload giúp Client và Server thống nhất, tránh thêm chi phí xử lý và bộ nhớ giải nén khi chưa có số đo. Đổi lại, dữ liệu lớn có thể cần nhiều băng thông hơn. Dùng [ca C1](../08-Testing/Performance/BenchmarkPlan.md) để lập mốc v1.

## Điều kiện xem xét lại và tương thích

Chỉ đề xuất thử nén khi đã đo được chi phí băng thông đáng kể và đã xem xét thu gọn dữ liệu, chia trang, giảm tần suất gửi. Loại khỏi thử nghiệm dữ liệu đăng nhập, token, bí mật, Ping/Pong và bản tin di chuyển nhỏ.

**Proposed** cho thử nghiệm tương lai. So sánh cùng tập dữ liệu lớn như trang túi đồ hoặc bản chụp trạng thái với cấu hình không nén trong cùng điều kiện. Đo số byte trước và sau kể cả phần phụ trội, CPU hai phía, bộ nhớ, thu gom bộ nhớ (GC), thời gian nén và giải nén, RTT P95/P99 và thời lượng khung hình trên máy yếu.

Nếu có lợi ích đo được, trình ADR mới về tương thích với Client cũ, thỏa thuận tính năng giữa hai đầu, giới hạn kích thước trước và sau giải nén, giới hạn tài nguyên và cách tắt an toàn. Không tự kích hoạt hoặc đổi [quy tắc phiên bản](ADR-011-Protocol-Version.md).

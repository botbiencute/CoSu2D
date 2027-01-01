# Vòng đời MessageId

Cập nhật 2027-01-02 · **Approved** về trạng thái và nguyên tắc quản lý theo [ADR-010](../10-Decisions/ADR-010-MessageId.md). Chưa có mã cụ thể trong [Message Registry](MessageRegistry.md).

## Trạng thái của từng mã

| Trạng thái | Ý nghĩa |
| --- | --- |
| Proposed | Mã hoặc thông điệp đang được đề xuất. |
| Reserved | Đã giữ chỗ mã cho một thông điệp cụ thể. |
| Active | Mã đang được sử dụng. |
| Deprecated | Mã đang được chuẩn bị để ngừng hỗ trợ. |
| Retired | Mã đã ngừng sử dụng. Lịch sử vẫn được giữ lại. |

Trạng thái trên thuộc từng bản ghi trong Registry. [Trạng thái tài liệu](../../AGENTS.md) phản ánh việc duyệt, triển khai và kiểm thử tài liệu hoặc thiết kế. Ví dụ, ADR-010 được duyệt không làm phát sinh mã `Active`. Một mã `Deprecated` cũng chưa mặc nhiên ngừng hỗ trợ Client cũ.

## Khi thay đổi một mã

- Đối chiếu bản ghi và lịch sử trước khi thay đổi. Giữ nguyên lịch sử của mã đã phát hành. Không tự ý thay đổi ý nghĩa của mã đã phát hành. Không dùng lại mã đã phát hành hoặc mã `Retired` cho chức năng khác.
- Đánh giá tương thích ngược trước khi thay đổi. Xem xét Client cũ còn gửi hoặc nhận loại thông điệp nào và có còn hiểu đúng Payload, hướng truyền, phản hồi tương ứng hay không. Không tự ý loại bỏ khả năng tương thích với Client cũ.
- Ghi lại thay đổi theo [mẫu lịch sử của Registry](MessageRegistry.md). Giữ liên kết tới căn cứ thay đổi và [kết quả kiểm thử](../08-Testing/README.md) khi có. Ghi rõ những trường hợp chưa kiểm tra.

Bước 9.1.9.3 đã duyệt [chính sách tương thích v1](../10-Decisions/ADR-011-Protocol-Version.md). Chính sách này giữ nguyên vòng đời mã và chưa ấn định lịch ngừng hỗ trợ bản phát hành cụ thể.

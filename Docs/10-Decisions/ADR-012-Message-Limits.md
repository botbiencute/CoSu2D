# ADR-012 — Giới hạn kích thước theo ngữ cảnh

Bước 9.1.9.4 · Cập nhật 2027-01-02 · **Approved** về chính sách · Chưa triển khai hoặc kiểm thử.

## Quyết định

Áp dụng đồng thời giới hạn toàn cục, trạng thái kết nối và từng `MessageId`. Lấy mức nhỏ nhất đang áp dụng cho `BodyLength`, tính bằng byte sau [Base Header](../05-Network/PacketStructure.md). Một mã phải hợp lệ theo [Registry](../05-Network/MessageRegistry.md) trước khi được áp dụng mức mặc định. Đủ quyền và đúng độ dài vẫn phải qua kiểm tra nội dung.

Từ chối độ dài bằng 0, vượt giới hạn hoặc gây tràn khi tính tổng. Kiểm tra trước khi cấp phát theo độ dài khai báo. Khi giải mã, yêu cầu đúng một giá trị MessagePack hợp lệ, kể cả với thông điệp không có trường dữ liệu. Từ chối dữ liệu thừa hoặc thiếu trong thân. Kiểm tra tiếp theo [quy tắc tuần tự hóa](../05-Network/SerializationStrategy.md).

## Lý do và đánh đổi

Một trần chung quá rộng cho kết nối chưa xác thực, còn một trần nhỏ cho mọi loại tin có thể cản trở đồng bộ dữ liệu lớn. Nhiều lớp giới hạn giảm nguy cơ cấp phát quá mức nhưng đòi hỏi hai đầu nhất quán về trạng thái và loại tin. Không đẩy tệp tài nguyên lớn qua khung gameplay.

## Tương thích và điều kiện xem xét lại

Trước khi đổi giới hạn, đối chiếu phân bố kích thước, số lần bị từ chối và bộ nhớ trên Client cũ và Server. Kiểm tra cả hai chiều với [ca L1 và L2](../08-Testing/Performance/BenchmarkPlan.md). Các [mốc thử Server Admin](../05-Network/ServerAdminTrialSettings.md) là **Proposed**, chưa phải giới hạn phát hành.

**Proposed** cho dữ liệu lớn như túi đồ hoặc danh sách nhân vật. Chia trang ở tầng ứng dụng, đánh số trang, nhận diện các trang thuộc cùng bản chụp và giới hạn tổng bộ nhớ khi ghép.

# CoSu2D

## Thông tin dự án

- Game nhập vai tu luyện cổ sư 2D, góc nhìn đi ngang (side-scrolling).
- Client dùng Unity 6.7 LTS (6000.7.1f1), mẫu Universal 2D và ngôn ngữ C#.
- Phát triển trước cho Windows PC, hướng tới Android và iOS sau này.
- Máy phát triển dùng Intel Core i5 dòng U thế hệ 8, RAM 16 GB.
- Mục tiêu là có bản thử nghiệm chơi được trong khoảng 1 tháng.

## Định hướng thiết kế

- Gameplay dễ hiểu, dễ tiếp cận. Bản đồ dễ ghi nhớ.
- Tham khảo cơ chế di chuyển và cách tổ chức bản đồ đơn giản của *Ngọc Rồng Online*.
- Tham khảo không khí tu luyện cổ sư của *Cổ Tiên Lộ* và tác phẩm *Cổ Chân Nhân*.
- Xây dựng thế giới, nhân vật, cốt truyện và tài nguyên riêng.

## Định hướng Online

- CoSu2D là game Online ngay từ đầu, theo mô hình Client và Server.
- Phát triển Server Admin trước để kiểm thử nội bộ bằng nhân vật Admin. Ban đầu chỉ có một tài khoản Admin, về sau có thể cấp quyền cho thêm tài khoản kiểm thử.
- Chỉ người được phép mới được truy cập. Mục tiêu ban đầu là chỉ máy tính chính truy cập được. Server Admin không xuất hiện trong danh sách máy chủ của người chơi thông thường.
- Các máy chủ chính thức như Server 1 và Server 2 sẽ được phát triển và triển khai sau.

Xem [ADR-001](Docs/10-Decisions/ADR-001.md) để biết lý do và những lựa chọn kỹ thuật còn mở. Cập nhật [tài liệu](Docs/README.md) theo từng giai đoạn, cùng với tiến độ phát triển chức năng.

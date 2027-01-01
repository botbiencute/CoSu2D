# Thiết kế game CoChanNhan2D — Cổ Chân Nhân 2D

## Tổng quan trò chơi

CoChanNhan2D là game nhập vai tu luyện cổ sư 2D đi ngang, Online ngay từ đầu. Gameplay dễ hiểu, dễ tiếp cận.

## Bối cảnh thế giới

Xây dựng thế giới riêng, tham khảo không khí tu luyện cổ sư của *Cổ Tiên Lộ* và *Cổ Chân Nhân*.

## Cốt truyện

Chưa thiết kế

## Nhân vật chính

Chưa thiết kế

## Hệ thống bản đồ

Bản đồ đơn giản, dễ ghi nhớ. Tham khảo cách tổ chức bản đồ của *Ngọc Rồng Online*.

## Hệ thống di chuyển

Di chuyển theo góc nhìn đi ngang. Tham khảo cơ chế di chuyển của *Ngọc Rồng Online*.

## Hệ thống cảnh giới tu luyện

Chưa thiết kế

## Hệ thống cổ trùng

Chưa thiết kế

## Hệ thống chân nguyên

Chưa thiết kế

## Hệ thống chiến đấu

Chưa thiết kế

## Hệ thống kỹ năng

Chưa thiết kế

## Hệ thống trang bị

Chưa thiết kế

## Hệ thống túi đồ

Chưa thiết kế

## Hệ thống NPC

Chưa thiết kế

## Hệ thống nhiệm vụ

Chưa thiết kế

## Hệ thống quái vật và Boss

Chưa thiết kế

## Hệ thống kinh tế

Chưa thiết kế

## Giao diện người chơi

Chưa thiết kế

## Phong cách đồ họa

Chưa thiết kế

## Âm thanh

Chưa thiết kế

## Lưu dữ liệu

Chưa thiết kế

## Định hướng multiplayer

Theo [ADR-001](Docs/10-Decisions/ADR-001.md), game dùng mô hình Client và Server. Ưu tiên phát triển Server Admin để kiểm thử trước khi phát triển và triển khai các máy chủ chính thức như Server 1 và Server 2.

- Ban đầu có một tài khoản Admin và nhân vật Admin để kiểm thử chức năng game. Sau này có thể cấp quyền kiểm thử cho thêm tài khoản.
- Chỉ người được phép mới được truy cập Server Admin. Mục tiêu ban đầu là giới hạn truy cập ở máy tính chính.
- Danh sách máy chủ của người chơi thông thường không hiển thị Server Admin.

Chưa thiết kế chi tiết cách người chơi tương tác với nhau. Xem [mục lục thiết kế](Docs/01-GameDesign/README.md) khi cần tra cứu từng hệ thống.

## Phạm vi bản thử nghiệm đầu tiên

Chưa thiết kế

# Bảo mật và quyền truy cập

Xác định ai được phép thực hiện từng thao tác và dữ liệu nào cần được bảo vệ.

Xem [chiến lược tuần tự hóa](../05-Network/SerializationStrategy.md) về kiểm tra dữ liệu từ Client, giới hạn tài nguyên và bảo vệ bí mật theo [ADR-008](../10-Decisions/ADR-008-Data-Serialization.md).

Xem [cấu trúc thông điệp TCP](../05-Network/PacketStructure.md) về kiểm tra Header, độ dài trước khi cấp phát, tràn số và dữ liệu chưa đầy đủ.

Xem [quy tắc GM và Testing](../05-Network/MessageIdStrategy.md) về quyền thực hiện hành động, giới hạn của bản phát hành và phân tách giao tiếp quản trị.

## Nội dung lưu tại đây

Kiến trúc bảo mật, xác thực (Authentication), cấp quyền (Authorization), phân quyền tài khoản, ranh giới tin cậy giữa Client và Server, Threat Model, bảo vệ dữ liệu, nhật ký quản trị và phân tách môi trường phát triển với môi trường chính thức.

## Khi nào cần tạo hoặc cập nhật

Tạo khi có yêu cầu bảo mật cần đặc tả. Cập nhật khi quyền truy cập, rủi ro, dữ liệu hoặc môi trường thay đổi. Không ghi bí mật hay thông tin đăng nhập thật.

[Trở về mục lục tài liệu](../README.md)

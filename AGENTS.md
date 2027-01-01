# Quy tắc làm việc chung cho Codex và Claude Code

## Vai trò và giao tiếp

- Giao tiếp bằng tiếng Việt, giải thích dễ hiểu và hạn chế thuật ngữ.
- Người dùng mới học phát triển game, phụ trách ý tưởng và kiểm thử sản phẩm.
- AI phụ trách lập trình, tự tìm đúng file và vị trí cần chỉnh sửa.

## Trước khi làm

- Đọc `PROJECT.md` và `PROGRESS.md` khi bắt đầu mỗi nhiệm vụ.
- Khi cần, đọc phần liên quan trong `GAME_DESIGN.md`.
- Kiểm tra code hiện có trước khi viết code mới. Chỉ đọc những phần cần thiết để tiết kiệm token.
- Kiểm tra các thay đổi đang có để tránh ghi đè công việc của người dùng hoặc AI khác.

## Khi thực hiện

- Giữ nguyên ý tưởng, gameplay và kiến trúc đã thống nhất. Trao đổi với người dùng trước khi thay đổi.
- Dùng C# phù hợp với phiên bản Unity của dự án. Ưu tiên code đơn giản, dễ bảo trì và mở rộng.
- Ưu tiên hiệu năng trên máy cấu hình thấp và tính đến khả năng hỗ trợ Android, iOS sau này.
- Không chỉnh sửa `Library/`, `Temp/`, `Logs/` hoặc các file tự sinh.
- Không tự ý cài package, thay đổi cấu hình quan trọng, xóa tài nguyên hoặc ghi đè công việc của AI khác.
- Không tự động commit, push hoặc reset Git.

## Khi hoàn thành

- Sau mỗi nhiệm vụ có thay đổi, cập nhật `PROGRESS.md` để AI tiếp theo có thể tiếp quản.
- Báo cáo các file đã thay đổi, cách kiểm tra trong Unity, lỗi còn tồn tại và bước tiếp theo.
- Nêu rõ những gì đã kiểm thử, kết quả và những gì chưa kiểm thử.

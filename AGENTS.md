# Quy tắc làm việc chung cho Codex và Claude Code

## Vai trò và giao tiếp

- Giao tiếp bằng tiếng Việt, giải thích dễ hiểu và hạn chế thuật ngữ.
- Người dùng mới học phát triển game, phụ trách ý tưởng và kiểm thử sản phẩm.
- AI phụ trách lập trình, tự tìm đúng file và vị trí cần chỉnh sửa.
- Chỉ thực hiện nội dung người dùng cho phép. Không quyết định thay người dùng.
- Giữ [CLAUDE.md](CLAUDE.md) chỉ chứa `@AGENTS.md` để Codex và Claude Code dùng chung quy tắc.

## Trước khi làm

- Đọc [PROJECT.md](PROJECT.md) và [PROGRESS.md](PROGRESS.md) khi bắt đầu mỗi nhiệm vụ.
- Khi cần, đọc phần liên quan trong [GAME_DESIGN.md](GAME_DESIGN.md) và tra [mục lục](Docs/README.md) để tìm đúng tài liệu.
- Kiểm tra các thay đổi đang có để tránh ghi đè công việc của người dùng hoặc AI khác.
- Trước khi lập trình hoặc sửa lỗi, kiểm tra code hiện có, phân tích yêu cầu, phạm vi ảnh hưởng và các module liên quan.
- Trước khi viết chức năng mới, xác định tài liệu và sơ đồ cần thiết, ghi lại thiết kế đã thống nhất. Lập [Architecture Decision Record (ADR)](Docs/10-Decisions/README.md) cho quyết định kiến trúc quan trọng.

## Khi thực hiện

- Giữ nguyên ý tưởng, gameplay và kiến trúc đã thống nhất. Trao đổi với người dùng trước khi thay đổi.
- Không tự mở rộng phạm vi chức năng hoặc sửa file ngoài nhiệm vụ.
- Dùng C# phù hợp với phiên bản Unity của dự án. Ưu tiên code đơn giản, dễ bảo trì và mở rộng.
- Ưu tiên hiệu năng trên máy cấu hình thấp và tính đến khả năng hỗ trợ Android, iOS sau này.
- Không chỉnh sửa `Library/`, `Temp/`, `Logs/` hoặc các file tự sinh.
- Không tự ý cài package, thay đổi cấu hình quan trọng, xóa tài nguyên hoặc ghi đè công việc của AI khác.
- Không tự động commit, push hoặc reset Git.

## Quy tắc cho repository Public

- Không tự thay đổi trạng thái Public của repository.
- Không commit thông tin đăng nhập cơ sở dữ liệu, mật khẩu, API key, token hoặc khóa bí mật.
- Không commit file dữ liệu người chơi hoặc bản sao lưu cơ sở dữ liệu thực tế.
- Dùng cấu hình mẫu không chứa bí mật hoặc dữ liệu thật.
- Trước khi đề xuất commit, kiểm tra danh sách file và nội dung thay đổi để phát hiện file nhạy cảm, kể cả file mới và file đã đưa vào vùng chờ commit.

## Mạng và hiệu năng

- Khi thêm hoặc sửa thông điệp mạng, AI và lập trình viên cùng làm theo [quy trình Message Registry](Docs/05-Network/MessageRegistry.md) và [quy tắc vòng đời MessageId](Docs/05-Network/MessageLifecycle.md).
- Khi phát triển mạng, xem xét cách đo và giám sát hiệu năng theo [chiến lược mạng](Docs/05-Network/NetworkStrategy.md). Giữ chi phí CPU, bộ nhớ, lưu lượng và dung lượng log hợp lý. Kiểm tra cả chi phí thu thập số liệu.
- Mỗi thay đổi ảnh hưởng hiệu năng mạng cần có [kế hoạch kiểm thử](Docs/08-Testing/Performance/BenchmarkPlan.md) phù hợp. Khi thay đổi kiến trúc mạng, cập nhật tài liệu đo hiệu năng và các kịch bản liên quan.
- Chỉ kết luận về hiệu năng khi có số đo và điều kiện kiểm thử cụ thể. Tách số minh họa, cấu hình mô phỏng và ngưỡng đề xuất khỏi kết quả thực tế.
- Không tự thay đổi giao thức mạng. Tuân thủ [ADR-006](Docs/10-Decisions/ADR-006-Network-Protocol.md) và trình chủ dự án phê duyệt trước khi thay đổi.
- Hạn chế ghi log nội dung thông điệp. Ưu tiên số đếm, kích thước và thời lượng. Không ghi nội dung nhạy cảm, bí mật hoặc dữ liệu cá nhân.

## Quản lý tài liệu

- Mỗi chức năng quan trọng phải có tài liệu tương ứng. Phát triển đến đâu, cập nhật đến đó.
- Chỉ viết về tính năng đã thảo luận, ngoại trừ mục lục và kế hoạch đã xác nhận. Phân biệt rõ đề xuất với quyết định.
- Khi thay đổi logic, cấu trúc dữ liệu, giao thức hoặc kiến trúc, cập nhật ngay tài liệu liên quan. Đối chiếu mô tả triển khai với code thực tế.
- Mỗi nội dung chi tiết có một nơi lưu chính. Dùng liên kết tương đối thay vì sao chép giữa các thư mục. Cập nhật mục lục liên quan khi thêm hoặc chuyển tài liệu.
- Ưu tiên Markdown. Chỉ vẽ sơ đồ khi giúp hiểu vấn đề, ưu tiên Mermaid và luôn giải thích sơ đồ bằng lời.
- Viết tiếng Việt có dấu, lưu UTF-8. Dùng tiếng Anh nhất quán cho tên file, class, phương thức và thuật ngữ kỹ thuật. Giải thích biến số và đơn vị trong công thức.
- Tài liệu kỹ thuật quan trọng phải ghi trạng thái, ngày cập nhật theo dạng `YYYY-MM-DD` và liên kết tới thành phần liên quan. Dùng định dạng này cho mọi ngày.
- Không ghi mật khẩu, API key, token, khóa bí mật hoặc thông tin đăng nhập thật vào tài liệu.

## Trạng thái tài liệu

Theo dõi riêng việc phê duyệt thiết kế và việc triển khai, kiểm thử. Người dùng duyệt thiết kế chưa có nghĩa là chức năng đã chạy.

| Trạng thái | Khi sử dụng |
| --- | --- |
| Proposed | Đang đề xuất, chờ người dùng xác nhận. |
| Approved | Người dùng đã xác nhận thiết kế hoặc quyết định. |
| Implemented | Đã triển khai trong code, có thể chỉ ra phần code tương ứng. |
| Verified | Đã kiểm thử và có kết quả xác nhận. |
| Deprecated | Không còn được sử dụng. |
| Superseded | Đã có quyết định khác thay thế. Ghi lý do và liên kết tới quyết định mới. |

Chỉ dùng `Implemented` hoặc `Verified` khi có bằng chứng tương ứng. Nếu chưa triển khai hay chưa kiểm thử, ghi rõ điều đó.

## Tiết kiệm tài nguyên và bàn giao

- Chỉ đọc phần cần thiết, tránh đọc toàn bộ `Docs/` hoặc mã nguồn trong mỗi nhiệm vụ. Chỉ sửa phần bị ảnh hưởng, ưu tiên tài liệu có giá trị sử dụng thực tế.
- Giữ [PROGRESS.md](PROGRESS.md) ngắn gọn và tập trung vào hiện tại. Chuyển lịch sử dài sang [Changelog](Docs/12-Changelog/README.md) hoặc ADR phù hợp.
- Giả định người tiếp quản không có lịch sử trò chuyện. Giúp họ tìm được mục tiêu, lý do chọn kiến trúc, việc đã xong, đang dở, chưa quyết định và bước tiếp theo.
- Khi có code, chỉ rõ chức năng nằm ở file, class và phương thức nào, cách kiểm thử và kết quả mong đợi. Dùng [hướng dẫn bàn giao](Docs/11-Handover/README.md) để liên kết các phần khi cần.

## Khi kết thúc nhiệm vụ

- Sau mỗi nhiệm vụ có thay đổi, cập nhật [PROGRESS.md](PROGRESS.md). Ghi rõ phần còn dở nếu chưa hoàn thành, vấn đề tồn đọng và việc tiếp theo.
- Cập nhật tài liệu thiết kế, kỹ thuật và [kiểm thử](Docs/08-Testing/README.md) bị ảnh hưởng. Cập nhật Changelog khi thay đổi chức năng hoặc phiên bản.
- Báo cáo các file đã tạo hoặc sửa, cách kiểm tra trong Unity, lỗi còn tồn tại và bước tiếp theo.
- Nêu rõ những gì đã kiểm thử, kết quả và những gì chưa kiểm thử.

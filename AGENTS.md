# TutorTrack

Gốc dự án là thư mục chứa file này. Tra cứu hành vi, yêu cầu FR/NFR và kết quả kỳ vọng trong [đặc tả MVP](TutorTrack_MVP_Spec.md).

## Cách làm việc

- Bắt đầu hoặc tiếp tục ở [CURRENT.md](CURRENT.md). Dùng [PLAN.md](PLAN.md) để tìm thư mục module, rồi mở file của đúng bước được giao. Đọc **Cần trước** rồi mở các file ca được dẫn ở mục **Kiểm chứng**. Chỉ chạy ca hoặc biến thể thuộc bước được giao. Dùng [danh mục kiểm thử](docs/tests/README.md) để tra theo mã. Với ngày nghiệm thu, mở hàng tương ứng trong kế hoạch Ngày 7.
- Khi bước có giao diện, tra [bộ ảnh UI](docs/ui/README.md) theo mã bước và đúng trạng thái màn hình. Dùng ảnh cho bố cục và kiểu hiển thị, lấy quy tắc, trường dữ liệu và tiêu chí từ đặc tả và test của bước.
- Mỗi lượt triển khai chỉ thực hiện một bước mà người dùng giao bằng mã hoặc mô tả xác định được, ví dụ `M0.01`. Nếu yêu cầu chỉ nêu tên module, đề xuất một bước và chờ người dùng giao. Nếu bước được giao thiếu điều kiện đầu vào, báo rõ điều còn thiếu và dừng tại bước đó.
- Thực hiện phạm vi người dùng đã giao. Nếu phát hiện điểm cần đổi hành vi sản phẩm hoặc tiêu chí nghiệm thu, ghi rõ mục đặc tả và quyết định cần xác nhận.
- Trước khi sửa, xem `git status` và các thay đổi hiện có trong file liên quan. Chỉ sửa đoạn cần thiết cho bước được giao, kể cả trong file dùng chung. Bảo toàn các chỉnh sửa có sẵn của người dùng hoặc công việc khác. Nếu phần cần sửa xung đột với chỉnh sửa có sẵn và chưa thể ghép an toàn, nêu rõ chỗ xung đột để người dùng quyết định.
- Làm trong một module Android `app` theo kiến trúc mục 16.1. Giữ dữ liệu cục bộ trong Room. Dùng phiên đang hoạt động làm nguồn ID chủ sở hữu cho cả truy cập theo ID và tác vụ nền.
- Tuần bắt đầu thứ Hai, dùng `Asia/Ho_Chi_Minh` và clock có thể truyền vào. Tiền VND dùng `Long`, với một nguồn tính tiền dùng chung. Tính giá từng buổi theo mốc có hiệu lực tại `Session.startAt`. Khi đổi giá, chặn mốc chạm vào buổi cùng lớp đã có điểm danh theo §8.3. Kiểm tra chủ sở hữu, thời điểm đổi giá, điều kiện thu và khóa kỳ trong transaction ghi liên quan. Giữ nguyên khoản thu, mốc giá cũ và snapshot đã chốt.

## Kiểm chứng và bàn giao

- Trước khi bàn giao, dùng `git status --short --untracked-files=all`, `git diff` và `git diff --cached` để rà file mới và các thay đổi. Đọc trực tiếp file mới chưa được Git theo dõi. Nếu đã commit, dùng `git show` kiểm tra commit sẽ bàn giao. Đối chiếu phần mình sửa với phạm vi được giao và báo rõ các file đã sửa.
- Ghi mã bước, ca hoặc biến thể, lệnh/thao tác, môi trường, dữ liệu và kết quả thực tế. Dẫn tới code, log, báo cáo hoặc APK khi có. Dùng Room test riêng cho kiểm transaction. Ca thiếu đầu vào hoặc chưa quan sát đủ được ghi **Chưa chạy** ở phần còn thiếu. Chỉ chốt module khi qua các điều kiện trong plan.
- Khi có kết quả thực tế, ghi vào file bằng chứng được nêu ở cuối tổng quan module hoặc kế hoạch nghiệm thu. Cập nhật [CURRENT.md](CURRENT.md) khi bàn giao hoặc trước khi gián đoạn. Sau một lượt triển khai, ghi kết quả của bước vừa làm và một bước dự kiến tiếp theo, hoặc điều kiện còn thiếu nếu bước chưa hoàn tất. Dừng và chờ người dùng giao bước kế tiếp.

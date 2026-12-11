# TutorTrack

Gốc dự án là thư mục chứa file này. Tra cứu hành vi, yêu cầu FR/NFR và kết quả kỳ vọng trong [đặc tả MVP](TutorTrack_MVP_Spec.md).

## Cách làm việc

- Bắt đầu hoặc tiếp tục ở [CURRENT.md](CURRENT.md). Dùng [PLAN.md](PLAN.md) tra lịch ngày, plan module và cột **Cần trước**. Mở bước được giao, sau đó tra cột **Kiểm chứng** và [danh mục kiểm thử](docs/tests/README.md).
- Thực hiện phạm vi người dùng đã giao. Nếu phát hiện điểm cần đổi hành vi sản phẩm hoặc tiêu chí nghiệm thu, ghi rõ mục đặc tả và quyết định cần xác nhận.
- Làm trong một module Android `app` theo kiến trúc mục 16.1. Giữ dữ liệu cục bộ trong Room. Dùng phiên đang hoạt động làm nguồn ID chủ sở hữu cho cả truy cập theo ID và tác vụ nền.
- Tuần bắt đầu thứ Hai, dùng `Asia/Ho_Chi_Minh` và clock có thể truyền vào. Tiền VND dùng `Long`, với một nguồn tính tiền dùng chung. Kiểm tra chủ sở hữu, điều kiện thu và khóa kỳ trong transaction ghi liên quan. Giữ nguyên lịch sử và snapshot đã chốt.

## Kiểm chứng và bàn giao

- Ghi mã bước, ca hoặc biến thể, lệnh/thao tác, môi trường, dữ liệu và kết quả thực tế. Dẫn tới code, log, báo cáo hoặc APK khi có. Dùng Room test riêng cho kiểm transaction. Ca thiếu đầu vào hoặc chưa quan sát đủ được ghi **Chưa chạy** ở phần còn thiếu. Chỉ chốt module khi qua các điều kiện trong plan.
- Khi có kết quả thực tế, ghi vào file bằng chứng được nêu ở cuối plan module hoặc plan nghiệm thu. Cập nhật [CURRENT.md](CURRENT.md) sau một phần việc có thể bàn giao hoặc trước khi gián đoạn. Dẫn tới bằng chứng liên quan và giữ một việc tiếp theo hoặc điều kiện chờ rõ ràng.

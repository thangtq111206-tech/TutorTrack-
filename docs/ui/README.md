# Bộ thiết kế UI TutorTrack

Bộ mẫu Android dọc gồm **36 frame trong 12 ảnh PNG**, bao phủ 11 nhóm màn hình từ UI-01 đến UI-11. Mỗi ảnh có ba frame đọc từ trái sang phải. Bấm vào tên nhóm để xem ảnh ở kích thước đầy đủ.

[Đặc tả màn hình](../../TutorTrack_MVP_Spec.md#101-màn-hình-tối-thiểu) · [Lộ trình](../../PLAN.md) · [Prompt tạo ảnh](prompts.md)

## Tra ảnh theo bước được giao

| Ảnh | Trái | Giữa | Phải |
| --- | --- | --- | --- |
| [01 · Tài khoản](01-tai-khoan.png) | Đăng nhập · [M1.03](../../plans/modules/m1/m1.03.md) | Đăng ký · [M1.01](../../plans/modules/m1/m1.01.md), [M1.02](../../plans/modules/m1/m1.02.md) | Tài khoản và đăng xuất · [M1.04](../../plans/modules/m1/m1.04.md) |
| [02 · Lớp học](02-lop-hoc.png) | Danh sách lớp và bộ lọc · [M2.02](../../plans/modules/m2/m2.02.md), [M2.04](../../plans/modules/m2/m2.04.md) | Tạo lớp và lịch mẫu · [M2.01](../../plans/modules/m2/m2.01.md) | Chi tiết lớp, tab Học sinh, giá hiện hành · [M2.02](../../plans/modules/m2/m2.02.md), [M2.05](../../plans/modules/m2/m2.05.md) |
| [03 · Đổi giá và ngừng lớp](03-doi-gia-va-ngung-lop.png) | Xác nhận đổi giá · [M2.05](../../plans/modules/m2/m2.05.md) | Mốc giờ không hợp lệ · [M2.05](../../plans/modules/m2/m2.05.md) | Xác nhận ngừng hoạt động lớp · [M2.04](../../plans/modules/m2/m2.04.md) |
| [04 · Học sinh](04-hoc-sinh.png) | Tạo và sửa hồ sơ · [M2.02](../../plans/modules/m2/m2.02.md) | Tìm và chọn hồ sơ có sẵn · [M2.02](../../plans/modules/m2/m2.02.md) | Xác nhận ngừng học ở lớp này · [M2.03](../../plans/modules/m2/m2.03.md) |
| [05 · Lịch tuần](05-lich-tuan.png) | Lịch dạng danh sách theo ngày · [M3.03](../../plans/modules/m3/m3.03.md) | Chọn phạm vi đổi lịch · [M3.03](../../plans/modules/m3/m3.03.md) | Sửa hoặc hủy một buổi · [M3.04](../../plans/modules/m3/m3.04.md) |
| [06 · Điểm danh](06-diem-danh.png) | Buổi tương lai chỉ xem · [M4.01](../../plans/modules/m4/m4.01.md), [M4.02](../../plans/modules/m4/m4.02.md) | Chưa chọn đủ học sinh · [M4.02](../../plans/modules/m4/m4.02.md) | Một dòng đã khóa, dòng còn lại sửa được · [M4.03](../../plans/modules/m4/m4.03.md), [M5.05](../../plans/modules/m5/m5.05.md) |
| [07 · Học phí và ghi thu](07-hoc-phi-va-ghi-thu.png) | Danh sách học phí theo lớp và tháng · [M5.02a](../../plans/modules/m5/m5.02a.md) | Chi tiết kỳ mở có nhiều mức giá · [M5.02b](../../plans/modules/m5/m5.02b.md) | Ghi nhận khoản thu · [M5.03](../../plans/modules/m5/m5.03.md) |
| [08 · Chốt kỳ và SMS](08-chot-ky-va-sms.png) | Xác nhận chốt kỳ · [M5.04](../../plans/modules/m5/m5.04.md) | Kỳ đã chốt và số buổi theo từng mức giá · [M5.02b](../../plans/modules/m5/m5.02b.md), [M5.04](../../plans/modules/m5/m5.04.md) | Trình soạn SMS trên điện thoại · [M6.02](../../plans/modules/m6/m6.02.md) |
| [09 · Trang chủ và nhắc lịch](09-trang-chu-va-nhac-lich.png) | Trang chủ có lịch, điểm danh và tổng học phí · [M6.01](../../plans/modules/m6/m6.01.md) | Hộp thoại quyền thông báo Android · [M6.03](../../plans/modules/m6/m6.03.md) | Trang chủ khi từ chối quyền · [M6.03](../../plans/modules/m6/m6.03.md) |
| [10 · Trạng thái danh sách lớp](10-danh-sach-lop-trang-thai.png) | Danh sách rỗng · [M2.02](../../plans/modules/m2/m2.02.md) | Đang tải · [M2.02](../../plans/modules/m2/m2.02.md) | Lỗi tải và nút thử lại · [M2.02](../../plans/modules/m2/m2.02.md) |
| [11 · Lịch sử và lỗi thao tác](11-trang-thai-va-canh-bao.png) | Lớp đã ngừng, mở kỳ cũ · [M2.04](../../plans/modules/m2/m2.04.md) | Hỏi trước khi bỏ dữ liệu chưa lưu · [M2.01](../../plans/modules/m2/m2.01.md), [M2.02](../../plans/modules/m2/m2.02.md) | Điện thoại thiếu trình soạn SMS · [M6.02](../../plans/modules/m6/m6.02.md) |
| [12 · Lỗi đăng nhập, đang xử lý và buổi rỗng](12-dang-nhap-va-diem-danh-trang-thai.png) | Sai thông tin đăng nhập · [M1.03](../../plans/modules/m1/m1.03.md) | Đang băm và ghi tài khoản · [M1.02](../../plans/modules/m1/m1.02.md) | Buổi chưa có học sinh · [M4.01](../../plans/modules/m4/m4.01.md), [M4.02](../../plans/modules/m4/m4.02.md) |

## Dùng khi làm từng bước

- Dùng ảnh để lấy bố cục, thứ tự thao tác và trạng thái hiển thị. Dùng đặc tả và ca kiểm thử được gắn trong file của bước để xác định dữ liệu, điều kiện, nội dung lỗi và việc được phép thực hiện.
- Khi dựng theme ở [M0.02](../../plans/modules/m0/m0.02.md), lấy ảnh 01 và 02 làm mẫu màu, kiểu chữ và điều hướng. Bốn điểm vào chính là Trang chủ, Lớp học, Lịch học và Tài khoản. Tab Lịch và Học phí của lớp dẫn tới nội dung theo ngữ cảnh của lớp đó.
- Số liệu và ngày trong các ảnh là ví dụ để đọc bố cục. Kỳ 320.000đ minh họa hai buổi 100.000đ và một buổi 120.000đ. Khi có danh sách dài, vùng chi tiết kỳ cuộn được và vẫn giữ danh sách từng buổi, đơn giá áp dụng, số buổi chưa điểm danh và lịch sử thu. Kỳ đã chốt hiển thị số buổi theo từng mức giá từ snapshot.
- Hộp thoại quyền thông báo và trình soạn SMS minh họa trải nghiệm bàn giao cho Android. Giao diện thực tế do phiên bản Android và ứng dụng SMS trên điện thoại hiển thị. Khi từ chối thông báo, Trang chủ giữ nguyên các lớp và công việc cần xử lý.
- Chi tiết như bàn phím, ngày giờ trên thanh trạng thái, biểu tượng cạnh thẻ và nội dung phía sau hộp thoại là minh họa. Lấy trường nhập, hành động và quy tắc nghiệp vụ từ màn tương ứng trong [đặc tả](../../TutorTrack_MVP_Spec.md).

## Kiểu hiển thị đề xuất

| Thành phần | Mẫu |
| --- | --- |
| Nền và thẻ | Nền kem nhạt `#F7F8F3`, thẻ trắng và đường viền nhẹ `#D9E3DC` |
| Chữ | Chữ tối `#132A27`, kiểu sans dễ đọc và hỗ trợ đủ tiếng Việt |
| Hành động và lựa chọn | Xanh đậm `#0B665C`, nền lựa chọn xanh nhạt `#E2F0E9` |
| Trạng thái | Hổ phách cho khoản còn thiếu, tím xám kèm biểu tượng khóa cho kỳ đã chốt, đỏ kèm lời giải thích cho lỗi |
| Kích cỡ tham chiếu | Lề ngang 16 dp, bo góc 16 dp, vùng chạm tối thiểu 48 dp. Định dạng VND như `320.000đ` |

Đây là bộ ảnh thiết kế để duyệt và dùng làm mẫu khi triển khai.

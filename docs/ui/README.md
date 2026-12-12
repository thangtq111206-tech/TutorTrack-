# Bộ thiết kế UI TutorTrack

Bộ mẫu Android dọc gồm **51 frame trong 17 ảnh PNG**, đại diện 11 nhóm màn hình từ UI-01 đến UI-11 và các trạng thái nghiệp vụ, lỗi cần đối chiếu khi triển khai. Mỗi ảnh có ba frame đọc từ trái sang phải. Bấm vào tên nhóm để xem ảnh ở kích thước đầy đủ; số lượng frame không thay cho việc chạy test ứng dụng.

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
| [13 · Thu đủ và kỳ 0đ](13-thu-du-va-ky-khong-phat-sinh.png) | Đã thu đủ nhưng chưa chốt · [M5.03](../../plans/modules/m5/m5.03.md), [M5.04](../../plans/modules/m5/m5.04.md) | Kỳ 0đ đủ điểm danh, được chốt · [M5.04](../../plans/modules/m5/m5.04.md) | Kỳ 0đ đã chốt · [M5.02b](../../plans/modules/m5/m5.02b.md), [M5.04](../../plans/modules/m5/m5.04.md) |
| [14 · Lý do chưa được chốt](14-ly-do-chua-duoc-chot.png) | Tháng chưa kết thúc · [M5.04](../../plans/modules/m5/m5.04.md) | Đã thu đủ nhưng thiếu điểm danh · [M5.04](../../plans/modules/m5/m5.04.md) | Kỳ rỗng không cần chốt · [M5.04](../../plans/modules/m5/m5.04.md) |
| [15 · SMS tạm tính và số phụ huynh](15-sms-tam-tinh-va-thieu-so.png) | SMS kỳ chưa chốt có nhãn tạm tính · [M6.02](../../plans/modules/m6/m6.02.md) | Chưa có số phụ huynh · [M6.02](../../plans/modules/m6/m6.02.md) | Số phụ huynh chưa hợp lệ · [M6.02](../../plans/modules/m6/m6.02.md) |
| [16 · Lỗi nhập form](16-loi-form-dau-vao.png) | Lỗi từng trường đăng ký · [M1.01](../../plans/modules/m1/m1.01.md), [M1.02](../../plans/modules/m1/m1.02.md) | Lỗi tên, giá và khung lịch của lớp · [M2.01](../../plans/modules/m2/m2.01.md) | Ngày sinh sau hôm nay · [M2.02](../../plans/modules/m2/m2.02.md) |
| [17 · Lỗi ghi thu và đổi giờ](17-loi-ghi-thu-va-doi-gio.png) | Khoản thu vượt số còn thiếu · [M5.03](../../plans/modules/m5/m5.03.md) | Ghi lỗi giữ nguyên số tiền và ghi chú · [M5.03](../../plans/modules/m5/m5.03.md) | Dời buổi về giờ đã qua · [M3.04](../../plans/modules/m3/m3.04.md) |

## Dùng khi làm từng bước

- Dùng ảnh để lấy bố cục, thứ tự thao tác và trạng thái hiển thị. Dùng đặc tả và ca kiểm thử được gắn trong file của bước để xác định dữ liệu, điều kiện, nội dung lỗi và việc được phép thực hiện.
- Khi dựng theme ở [M0.02](../../plans/modules/m0/m0.02.md), lấy ảnh 01 và 02 làm mẫu màu, kiểu chữ và điều hướng. Bốn điểm vào chính là Trang chủ, Lớp học, Lịch học và Tài khoản. Tab Lịch và Học phí của lớp dẫn tới nội dung theo ngữ cảnh của lớp đó.
- Thanh bốn mục có thể được giữ trên trang chi tiết nằm trong nhánh Lớp học, như màn nền của hộp thoại ở ảnh 08/11/15. Màn mở riêng và form toàn màn hình dùng nút Back, không thêm một thanh điều hướng thứ hai. Hộp thoại giữ thanh của màn nền; đăng nhập/đăng ký và trình soạn SMS không dùng thanh của TutorTrack. Các prompt ghi lịch sử yêu cầu tạo/chỉnh ảnh, còn quy ước điều hướng ở đây dùng khi triển khai.
- Mẫu học phí tháng 11 của An ở ảnh 07–08 và 13–15 có ba buổi có mặt ngày 05/11, 12/11 và 19/11/2026, lần lượt 100.000đ, 100.000đ và 120.000đ; mốc đổi giá hợp lệ ngày 18/11. Thu 100.000đ sau buổi đầu ngày 05/11, thu tiếp 220.000đ ngày 20/11; ngày thu tự lấy khi ghi và chỉ đọc. Buổi 26/11 của An còn thiếu điểm danh ở ảnh 07/14, rồi được ghi Vắng mặt trước khi chốt ngày 01/12. Bình có mặt hai buổi đầu, vắng các buổi còn lại, tổng 200.000đ, chưa thu. Trang chủ ảnh 09 tổng hợp hai kỳ này: tổng 520.000đ, đã thu 100.000đ, còn phải thu 420.000đ. Các ảnh minh họa các thời điểm khác nhau của luồng, không phải dữ liệu seed Demo B giá cố định.
- Mẫu kỳ 0đ ở ảnh 13 có hai buổi Vắng mặt của Lê Chi ngày 05/11 và 12/11, tham gia trước buổi đầu và ngừng học ngày 13/11, nên đủ điểm danh của thời gian tham gia. Frame bên phải ảnh 14 dùng Phạm Dũng với dữ liệu độc lập không có buổi liên quan trong kỳ; không phải diễn biến tiếp sau kỳ đã chốt của Lê Chi. Thu đủ vẫn là kỳ chưa chốt cho đến khi xác nhận riêng. Nhãn tiền của tổng 0đ là “Không phát sinh”.
- Khi có danh sách dài, chi tiết kỳ cuộn được và giữ danh sách từng buổi, đơn giá áp dụng, số buổi chưa điểm danh và lịch sử thu. Kỳ chưa chốt hiện “Tạm tính theo điểm danh đã lưu”; kỳ đã chốt hiển thị số buổi theo từng mức giá từ snapshot. Nút Chốt bị chặn phải có lý do cụ thể. Hộp thoại xác nhận ghi rõ học sinh, lớp và tháng.
- Ảnh 05 mở sửa tuần trong ngữ cảnh một lớp đã chọn. Nếu đang lọc “Tất cả lớp”, phải chọn một lớp trước khi mở thao tác đó; không đổi mẫu nhiều lớp cùng lúc. Cảnh báo thay các buổi đã chỉnh riêng nằm chung dưới cả hai lựa chọn phạm vi, vì cả “Chỉ tuần này” và “Từ tuần này trở đi” đều thay chỉnh riêng trong phạm vi đã chọn. Sửa từng buổi kiểm giờ bắt đầu mới phải sau thời điểm lưu và trong cùng tuần. Trang chủ ảnh 09 có bộ chọn tháng độc lập với ngày hôm nay.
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

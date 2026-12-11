# Kiểm thử nghiệm thu TutorTrack MVP

[Danh mục kiểm thử](README.md) · [Plan Ngày 7](../../plans/ngay-07-qa-va-apk-demo.md) · [Spec §4, §9, §12.3, §15.2 và §16.3–§16.4](../../TutorTrack_MVP_Spec.md)

## Yêu cầu phi chức năng

| Mã · Loại | Chuẩn bị và thao tác | Kết quả mong đợi |
| --- | --- | --- |
| NFR-01 · M | Bật chế độ máy bay. Dùng app để đăng nhập cục bộ, tạo/sửa lớp và hồ sơ, xem/sửa lịch hợp lệ, điểm danh, ghi thu và chốt một tháng cũ hợp lệ. | Mọi luồng nội bộ hoạt động offline. Dừng ở trình soạn khi kiểm SMS. |
| NFR-02 · I + M | Dùng [T-02](m0.md#t-02) với DB trên đĩa, kiểm trên APK demo sau một lần ghi thành công và một lần ghi lỗi. | Dữ liệu đã commit còn sau khi mở lại, lần lỗi không ghi dở. |
| NFR-03 · U + I + M | Rà kiểu lưu/tính đơn giá, Payment và tổng. Thử số âm, số thập phân, nhập vượt `Long` và trường hợp số hợp lệ khi nhập nhưng làm tràn phép tính tổng. | Tiền dùng số nguyên `Long`. Dữ liệu sai bị từ chối và phép tính không tràn thành số tiền sai. |
| NFR-04 · M | Chuẩn bị đúng 10 lớp, 100 học sinh và 2.000 Session. Ghi thiết bị/API và bản build. Đo từ thao tác đến khi danh sách hiện hoặc lần lưu cho phản hồi cuối, lặp với dữ liệu cố định. Đo login/băm riêng và quan sát loading. | Mục tiêu khoảng ≤2 giây cho màn danh sách và thao tác lưu thông thường trên máy demo, không ANR. Ghi các số đo thực tế và trường hợp vượt mục tiêu. |
| NFR-05 · M | Rà màn lịch, học phí, lỗi form và một kỳ đã chốt. Dùng ngày, tháng và khoản tiền từ mẫu. | UI tiếng Việt, ngày `dd/MM/yyyy`, giờ `HH:mm`, tháng `MM/yyyy`, tiền phân nhóm và hậu tố đ. Lỗi và trạng thái khóa có nhãn chữ. |
| NFR-06 · I + M | Bấm liên tiếp Lưu, Thanh toán, Chốt khi xử lý đang chạy. Gây lỗi ghi DB hoặc thử đầu vào sai khi form đã có dữ liệu. | Chỉ có lần ghi hợp lệ. Chốt lặp giữ một snapshot. Form giữ dữ liệu để sửa/thử lại và hiện lỗi rõ ràng. |
| NFR-07 · I + M | Ghi nhận schema v1. Dùng DB demo đã nạp và đã ghi Payment/chốt, đóng/mở bản APK bàn giao rồi đối chiếu DB. Kiểm cấu hình Room của bản build. | Schema và dữ liệu mẫu ổn định, dữ liệu đã ghi giữ nguyên. Database cần giữ không dùng destructive migration. |
| NFR-08 · M | Kiểm seed, dữ liệu cài đặt demo và log sau đăng ký/login, xem hồ sơ, mở SMS bằng thông tin giả lập. | Dữ liệu mẫu không có thông tin học sinh thật. Log không có mật khẩu hoặc số điện thoại đầy đủ. |

## Kiểm cấu hình APK bàn giao

Xác nhận [KT-M0-04](m0.md#kt-m0-04) đạt trên APK sẽ bàn giao. Chạy lại khi đổi APK và ghi manifest, target SDK và quy tắc backup áp dụng vào evidence của bản đó.

## Demo A

**§16.3 · Dữ liệu tạo mới.** Đăng ký tài khoản gia sư mới. Tạo lớp có lịch mẫu rồi tạo An. Tạo lớp thứ hai, chọn lại An từ hồ sơ có sẵn, mở lịch tuần và sửa một buổi tương lai. Xác nhận hai lớp dùng một hồ sơ và lịch chỉ thay tại buổi vừa sửa. Ghi bản APK, thiết bị và bước đầu tiên bị chặn nếu có.

## Demo B

**§15.2 và §16.3 · Đối chiếu học phí.** Đăng nhập tài khoản demo mới, nạp seed tháng trước. Lớp Toán 8 có đơn giá 100.000đ, An/Bình tham gia trước buổi đầu, buổi 4 chưa lưu. Dùng dữ liệu mà trong tháng đang đối chiếu chỉ Toán 8 có học phí phát sinh. Chuẩn bị lớp khác dùng chung An và tài khoản B độc lập để kiểm ở bước cuối.

| Bước | Thao tác | Kết quả mong đợi |
| --- | --- | --- |
| 1 | Mở học phí trước khi điểm danh buổi 4. | An 200.000đ, Bình 100.000đ. Còn thiếu điểm danh và chưa thể chốt. |
| 2 | Điểm danh buổi 4 cả hai PRESENT. | An 300.000đ, Bình 200.000đ, tổng lớp 500.000đ. |
| 3 | Thu An 100.000đ. | An còn thiếu 200.000đ. Trang chủ đã thu 100.000đ, còn phải thu 400.000đ. |
| 4 | Thu tiếp An 200.000đ. | An đã thu đủ và vẫn OPEN. Tổng đối chiếu đã thu 300.000đ, còn phải thu 200.000đ. |
| 5 | Xác nhận chốt An. | An LOCKED, Bình OPEN. Snapshot An có ba buổi, tổng/đã thu 300.000đ và còn thiếu 0đ. |
| 6 | Thử sửa buổi 4 của An, sau đó đổi riêng Bình thành ABSENT. | An bị chặn ở UI và service. Khi Bình chưa thu, thay đổi của Bình lưu được. |
| 7 | Mở chi tiết và Trang chủ sau thay đổi. | Tổng lớp 400.000đ, đã thu 300.000đ, còn phải thu 100.000đ. Tiền của An giữ 300.000đ. |
| 8 | Mở SMS An rồi quay lại. | Đúng số phụ huynh và số 300.000đ/300.000đ/0đ theo snapshot. Tin vẫn ở trình soạn. |
| 9 | Mở lớp thứ hai dùng chung An, rồi đăng nhập B. | Lớp thứ hai có kỳ/khoản thu độc lập với Toán 8. B không thấy dữ liệu A. |

Chạy [T-26](m6.md#t-26) riêng với buổi sắp tới để kiểm lập lịch thật.

## Truy vết mục tiêu nghiệm thu

| Mục tiêu §4 | Kết quả đối chiếu |
| --- | --- |
| G-01 | NFR-01 và Demo A/B |
| G-02 | [T-12](m5.md#t-12), [T-13](m4.md#t-13) và Demo B |
| G-03 | [T-15](m5.md#t-15), [T-16](m5.md#t-16) và Demo B |
| G-04–G-05 | [T-18](m5.md#t-18) và [T-19](m5.md#t-19) |
| G-06 | [T-01](m1.md#t-01) và [T-23](m0.md#t-23) |
| G-07 | [T-02](m0.md#t-02), NFR-07 và cài APK demo |
| G-08 | [T-22](m6.md#t-22) và Demo B |

Khi ghi nghiệm thu theo §16.4, đính kèm APK và lệnh build, cách nạp seed, kết quả T-01–T-26 và NFR-01–NFR-08, kết quả Demo A/B và danh sách lỗi còn mở. Xác nhận cả cảnh báo quyền thông báo, thiếu app SMS, giới hạn tháng chốt/đơn giá/hoàn tiền và không có lỗi nghiêm trọng về sai tiền, mất dữ liệu, vượt khóa hoặc dữ liệu lẫn tài khoản.

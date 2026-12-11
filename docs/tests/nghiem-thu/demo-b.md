# Demo B — Điểm danh, thu học phí, chốt kỳ và mở SMS

[Danh mục nghiệm thu](README.md)

**§15.2 và §16.3 · Đối chiếu học phí.** Đăng nhập tài khoản demo mới, nạp seed tháng trước. Lớp Toán 8 dùng giá 100.000đ cho cả kỳ demo, An/Bình tham gia trước buổi đầu, buổi 4 chưa lưu. Dùng dữ liệu mà trong tháng đang đối chiếu chỉ Toán 8 có học phí phát sinh. Chuẩn bị lớp khác dùng chung An và tài khoản B độc lập để kiểm ở bước cuối.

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

Chạy [T-26](../m6/t-26.md) riêng với buổi sắp tới để kiểm lập lịch thật.

## Đối chiếu sớm ở M5

Trong M5.05, dùng DB test riêng có dữ liệu tháng cũ theo §15.2 và một mốc giá 100.000đ cho cả kỳ. Chạy phần học phí ở các hàng 1–7 và kiểm kỳ lớp thứ hai trên chi tiết kỳ hoặc service học phí. Ở các hàng có số tổng hợp Trang chủ, đối chiếu qua nguồn tính tiền chung. Chạy phần Trang chủ, SMS và toàn bộ kịch bản bằng seed debug ở M6.04. Kiểm kỳ có nhiều mức giá riêng bằng [T-27](../m5/t-27.md).

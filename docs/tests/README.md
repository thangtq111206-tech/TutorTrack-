# Bộ kiểm thử TutorTrack

[Đặc tả](../../TutorTrack_MVP_Spec.md) · [Roadmap](../../PLAN.md) · [Trạng thái hiện tại](../../CURRENT.md)

## Chọn ca theo module

| Module | Plan | Test gốc theo §15.1 | Kiểm bổ sung |
| --- | --- | --- | --- |
| M0 — Nền tảng | [M0](../../plans/modules/m0/README.md) | [T-02, T-23](m0/README.md) | Kiểm công cụ, cấu hình Gradle/manifest, APK chạy offline, backup và schema. Phần UI chạy ở M2.02 |
| M1 — Tài khoản | [M1](../../plans/modules/m1/README.md) | [T-01, T-03](m1/README.md) | Màn Tài khoản, lỗi từng trường/giữ form, biên mật khẩu và phiên không còn hợp lệ |
| M2 — Lớp, học sinh và đơn giá | [M2](../../plans/modules/m2/README.md) | [T-04–T-06, T-24](m2/README.md), [ghi mốc giá của T-27](m5/t-27.md#ghi-mốc-giá) | Form, giá đầu, hoàn tác, Student khác owner của T-23 và phần UI của T-02/KT-M0-05 |
| M3 — Lịch | [M3](../../plans/modules/m3/README.md) | [T-07–T-10](m3/README.md) | Lớp tạo giữa tuần, biên createdAt/archivedAt, bù lịch sử lớp ngừng, múi giờ máy, đúng lớp và rollback thay lịch |
| M4 — Điểm danh | [M4](../../plans/modules/m4/README.md) | [T-11, T-13–T-14](m4/README.md) | Rollback insert/update khi lỗi giữa các dòng, T-05/T-06 cho roster thật và T-19 cho khóa từng dòng |
| M5 — Học phí | [M5](../../plans/modules/m5/README.md) | [T-12, T-15–T-20, T-27](m5/README.md) | Biên tháng khác múi giờ máy, trạng thái tạm tính/thiếu điểm danh/0đ, lỗi ghi thu và kiểm lại T-14, T-23, T-24 khi có thu/chốt thật |
| M6 — Trang chủ, nhắc lịch, SMS | [M6](../../plans/modules/m6/README.md) | [T-21–T-22, T-25–T-26](m6/README.md) | Chọn tháng, SMS OPEN/thiếu số, từ chối quyền, nhắc hai tuần theo owner + tuần, seed, backup và Demo B |
| Nghiệm thu MVP | [Ngày 7](../../plans/ngay-07-qa-va-apk-demo.md) | [NFR-01–NFR-08, Demo A/B và truy vết G-01–G-08](nghiem-thu/README.md) | APK demo, kiểm cấu hình backup và kết quả QA |

## Chạy và ghi kết quả

1. Mở mục **Kiểm chứng** trong file của bước được giao và theo liên kết đến đúng file ca. Mỗi thư mục có `README.md` để tra ca theo mã. Chạy phần ca hoặc biến thể được chỉ định cho bước đó. Dùng **U** cho logic thuần, **I** cho Room/service hoặc worker, **M** cho thao tác thủ công hoặc rà cấu hình. Các mã T giữ nguyên đặc tả. Mã KT bổ sung phép kiểm còn thiếu. Xem [§15.3](../../TutorTrack_MVP_Spec.md) để ưu tiên phần cần tự động hóa.
2. Dùng Room test riêng, hai tài khoản A/B cho cách ly và clock truyền vào để đặt biên giờ/tuần/tháng. Ca khác múi giờ máy dùng cùng Instant, chỉ thay múi giờ mặc định, giữ `APP_ZONE = Asia/Ho_Chi_Minh` và khôi phục thiết lập sau ca; xem T-07, T-12 và T-17. Dữ liệu test có lớp và buổi tính tiền phải có giá đầu tại `createdAt`, trừ ca chủ đích kiểm thiếu mốc giá. Giữ cùng dữ liệu đầu giữa các biến thể độc lập. Với ca đồng thời, ghi kết quả từng request và trạng thái DB cuối. Dùng thiết bị hoặc emulator đích để kiểm Notification/SMS.
3. Với ca xuyên module, ghi phần thực sự đã chạy. T-02 tách phần Room/service ở M0 và phần UI ở M2.02. T-23 kiểm đường đã có ở M0.05, Student thật ở M2.02 và đủ năm nhóm class/student/session/enrollment/invoice ở M5.05 cùng QA.02. T-06 chốt phần ngừng học bằng hộp thoại/fixture/service ở M2.03, lặp roster thật qua query/UI tại M4.01–M4.02. T-24 kiểm ngừng lớp ở M2, bù tuần lịch sử còn thiếu của lớp đã ngừng ở M3.02, thu/chốt kỳ cũ ở M5 và mở SMS ở M6. T-11 kiểm rollback insert/update Attendance ở M4.03 và lặp số hiển thị trên học phí tại M5.02a. T-14 và T-19 cần kiểm lại bằng giao dịch/chốt thật sau lượt kiểm bằng fixture. [T-27](m5/t-27.md) kiểm mốc giá ở M2.05, tính bằng dữ liệu test ở M5.01, qua thao tác lưu điểm danh ở M4.03 rồi kiểm hiển thị và chốt kỳ ở M5.
4. Ghi mỗi lần chạy theo mẫu dưới đây trong file evidence của mốc, kèm đường dẫn đến log, báo cáo test hoặc ảnh quan sát khi có. Trạng thái kết quả dùng **Đạt**, **Không đạt** hoặc **Chưa chạy**. Nếu bước mới kiểm một phần ca, ghi phần còn lại và bước cần chạy lại. Chốt module theo điều kiện hoàn tất trong plan.

| Mã bước | Ca/biến thể | Phiên bản · thiết bị/API | Lệnh hoặc thao tác · dữ liệu | Kết quả thực tế | Trạng thái · bằng chứng |
| --- | --- | --- | --- | --- | --- |

Trạng thái thực thi toàn bộ bộ test xem [CURRENT.md](../../CURRENT.md).

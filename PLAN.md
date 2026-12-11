# Roadmap TutorTrack MVP

Hoàn thành ứng dụng Android chạy cục bộ, APK demo, bộ dữ liệu mẫu và kết quả QA theo [đặc tả MVP](TutorTrack_MVP_Spec.md) mục 4, 15 và 16. [Trạng thái hiện tại](CURRENT.md) · [Danh mục kiểm thử](docs/tests/README.md)

| Ngày | Case và phạm vi | Cần trước | Đầu ra để chuyển mốc |
| --- | --- | --- | --- |
| 1 | [M0 — Nền tảng Android](plans/modules/m0.md) | Repo và đặc tả MVP | Cấu hình Android, APK debug chạy offline, hướng dẫn chạy và Room v1 |
| 1 | [M1 — Tài khoản nội bộ](plans/modules/m1.md) | [M0](plans/modules/m0.md) | Đăng ký, đăng nhập, phục hồi phiên và màn Tài khoản có Đăng xuất |
| 2 | [M2 — Lớp và học sinh](plans/modules/m2.md) | Room từ M0 và phiên từ [M1](plans/modules/m1.md) | Lớp với lịch mẫu đã kiểm, hồ sơ dùng chung và quan hệ tham gia |
| 3 | [M3 — Lịch tuần](plans/modules/m3.md) | [M2](plans/modules/m2.md) | Lịch dùng dữ liệu Room, đổi đúng phạm vi, sửa/hủy buổi |
| 4 | [M4 — Điểm danh](plans/modules/m4.md) và phần tạm tính của [M5](plans/modules/m5.md) | Session từ [M3](plans/modules/m3.md) và dữ liệu tham gia M2 | Điểm danh nguyên tử và danh sách học phí kỳ OPEN |
| 5 | [M5 — Thanh toán và chốt kỳ](plans/modules/m5.md), hoàn tất chi tiết kỳ rồi làm M5.03–M5.05 | [M4](plans/modules/m4.md) và danh sách kỳ OPEN từ Ngày 4 | Thu nhiều lần, chống ghi lặp, snapshot và khóa đúng kỳ |
| 6 | [M6 — Trang chủ, nhắc lịch, SMS và seed](plans/modules/m6.md) | M1–[M5](plans/modules/m5.md) | Trang chủ, WorkManager, trình soạn SMS và Demo B chạy qua UI |
| 7 | [QA — Nghiệm thu và bàn giao](plans/ngay-07-qa-va-apk-demo.md) | M0–M6 đã qua điều kiện hoàn tất | APK, seed, báo cáo QA và hai kịch bản demo đã kiểm |

## Cách chuyển mốc

- Chọn case theo cột **Cần trước** rồi giao bằng mã step, ví dụ `M0.01`. Ngày 4 thực hiện M4.01–M4.02 → M5.01 → M4.03–M4.04 → danh sách kỳ OPEN của M5.02. Chi tiết kỳ và thao tác thu/chốt tiếp tục ở Ngày 5.
- Dùng cột **Kiểm chứng** trong từng case để mở ca hoặc biến thể cần chạy. Ca xuyên mốc ghi phần đã kiểm và phần cần lặp khi luồng thật đã nối. [Bộ kiểm thử](docs/tests/README.md)
- [T-02](docs/tests/m0.md#t-02) kiểm Room/service ở M0 trong Ngày 1. Phần UI và [KT-M0-05](docs/tests/m0.md#kt-m0-05) chạy trong Ngày 2 ở M2.02 khi có form và danh sách lớp thật.
- Dành 60–90 phút cuối mỗi ngày cho kiểm tra và sửa lỗi theo mục 16.2. Hai mốc kiểm soát là lịch thật vào cuối Ngày 3 và toàn bộ phần thu/chốt vào cuối Ngày 5. Ngày 7 dành cho tích hợp, sửa lỗi và demo.
- Ưu tiên hoàn thành P0. Khi chậm, giảm trang trí hoặc gộp màn hình trong giới hạn mục 14. Xử lý kiểm tra chưa đạt của phần đang triển khai trước khi mở rộng UI.

## Giả định dùng để duyệt

- Giữ khung 7 ngày theo mục 6 và 16. Chọn bộ Gradle/AGP/Kotlin/JDK/SDK tương thích và thiết bị demo vào Ngày 1. Dùng `minSdk = 26`.
- Giữ mặc định mục 17. Chốt tháng đã kết thúc, ngừng học theo từng lớp, giữ đơn giá cố định và khoản thu bất biến. MVP vận hành offline và mở trình soạn SMS cho gia sư.

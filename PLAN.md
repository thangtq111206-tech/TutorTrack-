# Roadmap TutorTrack MVP

Hoàn thành ứng dụng Android chạy cục bộ, APK demo, bộ dữ liệu mẫu và kết quả QA theo [đặc tả MVP](TutorTrack_MVP_Spec.md) mục 4, 15 và 16. [Trạng thái hiện tại](CURRENT.md) · [Danh mục kiểm thử](docs/tests/README.md)

| Ngày | Case và phạm vi | Cần trước | Đầu ra để chuyển mốc |
| --- | --- | --- | --- |
| 1 | [M0 — Nền tảng Android](plans/modules/m0/README.md) | Repo và đặc tả MVP | Cấu hình Android, APK debug chạy offline, hướng dẫn chạy và Room v1 |
| 1 | [M1 — Tài khoản nội bộ](plans/modules/m1/README.md) | [M0](plans/modules/m0/README.md) | Đăng ký, đăng nhập, phục hồi phiên và màn Tài khoản có Đăng xuất |
| 2 | [M2 — Lớp, học sinh và đơn giá](plans/modules/m2/README.md) | Room từ M0 và phiên từ [M1](plans/modules/m1/README.md) | Lớp có lịch và giá đầu, hồ sơ dùng chung, quan hệ tham gia và lịch sử đổi đơn giá |
| 3 | [M3 — Lịch tuần](plans/modules/m3/README.md) | [M2](plans/modules/m2/README.md) | Lịch dùng dữ liệu Room, đổi đúng phạm vi, sửa/hủy buổi |
| 4 | [M4 — Điểm danh](plans/modules/m4/README.md) và [M5.01](plans/modules/m5/m5.01.md), [M5.02a](plans/modules/m5/m5.02a.md) | Session từ [M3](plans/modules/m3/README.md) và dữ liệu tham gia M2 | Điểm danh nguyên tử và danh sách học phí kỳ OPEN |
| 5 | [M5 — Thanh toán và chốt kỳ](plans/modules/m5/README.md), làm [M5.02b](plans/modules/m5/m5.02b.md) rồi M5.03–M5.05 | [M4](plans/modules/m4/README.md) và danh sách kỳ OPEN từ Ngày 4 | Thu nhiều lần, chống ghi lặp, chốt đúng số tiền với nhiều mức giá và khóa đúng kỳ |
| 6 | [M6 — Trang chủ, nhắc lịch, SMS và seed](plans/modules/m6/README.md) | M1–[M5](plans/modules/m5/README.md) | Trang chủ, WorkManager, trình soạn SMS và Demo B chạy qua UI |
| 7 | [QA — Nghiệm thu và bàn giao](plans/ngay-07-qa-va-apk-demo.md) | M0–M6 đã qua điều kiện hoàn tất | APK, seed, báo cáo QA và hai kịch bản demo đã kiểm |

## Cách chuyển mốc

- Giao từng bước theo mã, ví dụ [M0.01](plans/modules/m0/m0.01.md). Mỗi module có một thư mục, `README.md` của module là danh mục dẫn tới các file bước. Sau khi bàn giao bước được giao, chờ lệnh cho bước kế tiếp.
- Ngày 4 giữ thứ tự M4.01 → M4.02 → M5.01 → M4.03 → M4.04 → M5.02a (danh sách kỳ OPEN). Ngày 5 tiếp tục từ M5.02b (chi tiết kỳ) rồi M5.03–M5.05. Mỗi mã trong trình tự được giao riêng.
- Mở mục **Kiểm chứng** trong file của bước và theo liên kết đến file ca hoặc nhóm ca được giao. Ca xuyên mốc ghi phần đã kiểm và phần cần lặp khi luồng thật đã nối. [Bộ kiểm thử](docs/tests/README.md)
- Khi làm giao diện, tra [bộ ảnh UI TutorTrack](docs/ui/README.md) theo mã bước để mở đúng màn và trạng thái. M0.02 dùng bộ mẫu làm tham chiếu cho theme và điều hướng.
- [T-02](docs/tests/m0/t-02.md) kiểm Room/service ở M0 trong Ngày 1. Phần UI và [KT-M0-05](docs/tests/m0/kt-m0-05.md) chạy trong Ngày 2 ở M2.02 khi có form và danh sách lớp thật.
- Dành 60–90 phút cuối mỗi ngày cho kiểm tra và sửa lỗi theo mục 16.2. Hai mốc kiểm soát là lịch thật vào cuối Ngày 3 và toàn bộ phần thu/chốt vào cuối Ngày 5. Ngày 7 dành cho tích hợp, sửa lỗi và demo.
- Ưu tiên hoàn thành P0. Khi chậm, giảm trang trí hoặc gộp màn hình trong giới hạn mục 14. Xử lý kiểm tra chưa đạt của phần đang triển khai trước khi mở rộng UI.

## Giả định dùng để duyệt

- Giữ khung 7 ngày theo mục 6 và 16. Chọn bộ Gradle/AGP/Kotlin/JDK/SDK tương thích và thiết bị demo vào Ngày 1. Dùng `minSdk = 26`.
- Chốt học phí của tháng đã kết thúc khi đủ điều kiện. Ngừng học theo từng lớp. Nhập giá lúc tạo lớp và cho đổi giá cho buổi bắt đầu từ mốc xác nhận, giữ giá cũ cho buổi trước mốc. Khoản thu đã lưu giữ nguyên. MVP vận hành offline và mở trình soạn SMS cho gia sư.

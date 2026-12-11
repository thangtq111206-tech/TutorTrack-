# Bằng chứng thiết lập context

## Kiểm kê ngày 11/12/2026

- Khi bắt đầu, gốc repo có [README.md](../README.md) được Git theo dõi và [đặc tả MVP](../TutorTrack_MVP_Spec.md) có sẵn ở working tree. Nhánh `main` ở commit `4bfd756`. Chưa có mã nguồn Android, cấu hình Gradle, test hoặc APK. Kết quả từ `git status --short --branch`, `git ls-files` và kiểm kê thư mục.
- Bản đặc tả dùng làm đầu vào được viết ngày 10/12/2026. Git blob ID tại thời điểm đọc là `50a2fd636a858e5a96b46372f823220d6134495c` theo `git hash-object TutorTrack_MVP_Spec.md`. Các mốc theo mục 16.2, kỳ vọng dựa trên FR/NFR và mục 15, 16.4.
- Máy có thư mục Android Studio và JBR 25.0.4. SDK tại `%USERPROFILE%/AppData/Local/Android/Sdk` có platform và system image `android-37.0`, cùng tệp thực thi ADB và emulator. Chưa chạy thử emulator, xác nhận thiết bị đích hay build thử bộ công cụ. Ngày 1 sẽ xác nhận khả năng dùng trong môi trường phát triển thực tế.
- [Quy tắc dự án](../AGENTS.md), [roadmap](../PLAN.md) và các hướng dẫn từng mốc đã được soạn. [CURRENT.md](../CURRENT.md) ghi điều kiện bắt đầu thực hiện sau khi người dùng duyệt.

## Kiểm chứng tài liệu ngày 11/12/2026

- `check_context.py` của skill trả về OK khi chọn lần lượt từng kế hoạch mốc và tài liệu kiểm kê. Kiểm tra bao gồm cấu trúc điều hướng, đích các liên kết cục bộ và một mục `Next action`.
- Đã đối chiếu 7 mục roadmap với 7 file hướng dẫn. Các kế hoạch triển khai tham chiếu đủ 52 mã FR và T-01–T-26. Git blob ID của đặc tả khớp với lúc kiểm kê.
- Phạm vi kiểm chứng là cấu trúc và độ bao phủ của kế hoạch. Các ca ứng dụng, build và nghiệm thu chưa được thực hiện.

## Bổ sung kế hoạch theo module và bộ kiểm thử ngày 11/12/2026

- Đã tham khảo `PLAN.md`, `plans/sprint-1/cl-01-create-class.md` và `docs/tests/sprint-1/cl-01.md` ở `C:/LMS-SE/learning-management-application`. Áp dụng mã bước, phụ thuộc, đầu ra để review và định dạng điều kiện chuẩn bị/thao tác/kỳ vọng. Cấu trúc TutorTrack dùng 7 module theo đặc tả hiện có và không đưa nhóm stabilization vào phạm vi.
- [Roadmap](../PLAN.md) dẫn tới 7 plan module gồm 29 bước. [Bộ kiểm thử](../docs/tests/README.md) giữ đủ 26 mã T và loại U/I/M gốc, bổ sung biến thể theo FR, 8 NFR và hai kịch bản demo. Bản đặc tả dùng cùng Git blob ID đã ghi ở trên.
- Checker context đã kiểm 24 file đích cùng ba file điều hướng ở gốc. Đối chiếu riêng xác nhận đủ 52 mã FR trong plan và test, mỗi mã T có đúng một định nghĩa chứa chuẩn bị, thao tác và kỳ vọng. Đã kiểm các liên kết tới ca và kịch bản bằng anchor.
- Kết quả ghi ở đây là kiểm tra tài liệu. Build, ca kiểm thử ứng dụng và nghiệm thu trên thiết bị chưa chạy.

## Rà soát lại kế hoạch và test ngày 11/12/2026

- [M0](../plans/modules/m0.md) có 6 bước. M0.01–M0.03 lần lượt kiểm bộ công cụ/thiết bị, tạo cấu hình Android và xác nhận APK build/cài/mở được. Các bước Room, kiểm owner và trạng thái UI được chuyển thành M0.04–M0.06.
- Đã gắn ca hoặc biến thể kiểm chứng cho cả 31 bước M0–M6. Thêm [KT-M0-04](../docs/tests/m0.md#kt-m0-04) để kiểm backup trên APK và nối lại ở M6 cùng nghiệm thu Ngày 7. [M6](../plans/modules/m6.md) yêu cầu ca bắt buộc đạt và có kết quả quan sát T-26 trên thiết bị demo trước khi chốt.
- Đã chạy checker context cho 24 file đích cùng ba file điều hướng ở gốc. Đối chiếu riêng xác nhận 31 bước đều có liên kết đến đúng ca, giữ đủ 26 mã T và loại U/I/M, đủ 52 mã FR trong plan và test. Bản đặc tả có cùng Git blob ID đã ghi ở trên.
- Chưa build APK hoặc chạy ca ứng dụng. [CURRENT.md](../CURRENT.md) ghi điều kiện chờ duyệt kế hoạch và điểm bắt đầu M0.01.

## Gộp kế hoạch theo cấu trúc LMS-SE ngày 11/12/2026

- Đối chiếu `PLAN.md`, `plans/sprint-1/README.md` và `plans/sprint-1/cl-01-create-class.md` trên nhánh chính tham chiếu cục bộ của LMS-SE. [PLAN.md](../PLAN.md) của TutorTrack nay giữ chung lịch 7 ngày, danh mục case và cột **Cần trước**. Trình tự M4/M5 ở Ngày 4 và các lần kiểm xuyên mốc nằm ở roadmap hoặc plan module tương ứng.
- Đã gộp nội dung sáu file ngày riêng vào roadmap và các case. `plans/` còn bảy plan module và [plan nghiệm thu Ngày 7](../plans/ngay-07-qa-va-apk-demo.md). Mỗi case ghi phạm vi, đầu vào, đầu ra, bước, ca kiểm, điều kiện hoàn tất và vị trí evidence.
- Đã xác nhận đủ 8 file plan, 31 bước module, 3 bước QA, 26 mã T gốc và 8 NFR. Checker và phép kiểm anchor không phát hiện liên kết cục bộ bị hỏng. Bản đặc tả giữ nguyên nội dung.
- [CURRENT.md](../CURRENT.md) đang chờ duyệt kế hoạch đã gộp. Các kết quả ở mục này là kiểm tra tài liệu.

## Sửa năm điểm sau khi rà soát đặc tả ngày 11/12/2026

- Đã tách dữ liệu kiểm UUID lặp khỏi ca tranh số dư trong [T-16](../docs/tests/m5.md#t-16). Mô phỏng số dư cơ bản cho ra một khoản 50.000đ khi có kiểm UUID và hai khoản khi chỉ xét số dư. Đây là phép đối chiếu dữ liệu test.
- Đã chuyển phần UI của [T-02](../docs/tests/m0.md#t-02) và KT-M0-05 sang M2.02 trên màn lớp thật, giữ phần Room/service ở M0. Quy tắc kiểm lịch được áp dụng khi tạo lớp. [M3.03](../plans/modules/m3.md) bổ sung transaction thay lịch và KT-M3-02 gây lỗi giữa các thao tác.
- [M5](../plans/modules/m5.md) quy định tạo đúng một Invoice khi thu hoặc chốt kỳ chưa có bản ghi. T-15, T-17 và T-20 kiểm khoản thu đầu tiên, chốt độc lập theo học sinh và kỳ 0đ. [M1](../plans/modules/m1.md) có màn Tài khoản. [M6](../plans/modules/m6.md) có bước xin quyền nhắc lịch và T-22 dùng số hợp lệ cho nhánh thiếu ứng dụng SMS.
- Checker và phép kiểm riêng đã kiểm toàn bộ 21 file, gồm 8 plan, 34 bước, 52 mã FR, 26 mã T với loại U/I/M gốc và 8 NFR. Các liên kết cục bộ và anchor trỏ đúng. Git blob ID của đặc tả giữ nguyên.
- [CURRENT.md](../CURRENT.md) chờ duyệt bản cập nhật. Chưa triển khai mã ứng dụng, build APK hoặc chạy ca trên ứng dụng.

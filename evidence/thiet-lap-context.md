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

- [M0](../plans/modules/m0/README.md) có 6 bước. M0.01–M0.03 lần lượt kiểm bộ công cụ/thiết bị, tạo cấu hình Android và xác nhận APK build/cài/mở được. Các bước Room, kiểm owner và trạng thái UI được chuyển thành M0.04–M0.06.
- Đã gắn ca hoặc biến thể kiểm chứng cho cả 31 bước M0–M6. Thêm [KT-M0-04](../docs/tests/m0/kt-m0-04.md) để kiểm backup trên APK và nối lại ở M6 cùng nghiệm thu Ngày 7. [M6](../plans/modules/m6/README.md) yêu cầu ca bắt buộc đạt và có kết quả quan sát T-26 trên thiết bị demo trước khi chốt.
- Đã chạy checker context cho 24 file đích cùng ba file điều hướng ở gốc. Đối chiếu riêng xác nhận 31 bước đều có liên kết đến đúng ca, giữ đủ 26 mã T và loại U/I/M, đủ 52 mã FR trong plan và test. Bản đặc tả có cùng Git blob ID đã ghi ở trên.
- Chưa build APK hoặc chạy ca ứng dụng. [CURRENT.md](../CURRENT.md) ghi điều kiện chờ duyệt kế hoạch và điểm bắt đầu M0.01.

## Gộp kế hoạch theo cấu trúc LMS-SE ngày 11/12/2026

- Đối chiếu `PLAN.md`, `plans/sprint-1/README.md` và `plans/sprint-1/cl-01-create-class.md` trên nhánh chính tham chiếu cục bộ của LMS-SE. [PLAN.md](../PLAN.md) của TutorTrack nay giữ chung lịch 7 ngày, danh mục case và cột **Cần trước**. Trình tự M4/M5 ở Ngày 4 và các lần kiểm xuyên mốc nằm ở roadmap hoặc plan module tương ứng.
- Đã gộp nội dung sáu file ngày riêng vào roadmap và các case. `plans/` còn bảy plan module và [plan nghiệm thu Ngày 7](../plans/ngay-07-qa-va-apk-demo.md). Mỗi case ghi phạm vi, đầu vào, đầu ra, bước, ca kiểm, điều kiện hoàn tất và vị trí evidence.
- Đã xác nhận đủ 8 file plan, 31 bước module, 3 bước QA, 26 mã T gốc và 8 NFR. Checker và phép kiểm anchor không phát hiện liên kết cục bộ bị hỏng. Bản đặc tả giữ nguyên nội dung.
- [CURRENT.md](../CURRENT.md) đang chờ duyệt kế hoạch đã gộp. Các kết quả ở mục này là kiểm tra tài liệu.

## Sửa năm điểm sau khi rà soát đặc tả ngày 11/12/2026

- Đã tách dữ liệu kiểm UUID lặp khỏi ca tranh số dư trong [T-16](../docs/tests/m5/t-16.md). Mô phỏng số dư cơ bản cho ra một khoản 50.000đ khi có kiểm UUID và hai khoản khi chỉ xét số dư. Đây là phép đối chiếu dữ liệu test.
- Đã chuyển phần UI của [T-02](../docs/tests/m0/t-02.md) và KT-M0-05 sang M2.02 trên màn lớp thật, giữ phần Room/service ở M0. Quy tắc kiểm lịch được áp dụng khi tạo lớp. [M3.03](../plans/modules/m3/m3.03.md) bổ sung transaction thay lịch và KT-M3-02 gây lỗi giữa các thao tác.
- [M5](../plans/modules/m5/README.md) quy định tạo đúng một Invoice khi thu hoặc chốt kỳ chưa có bản ghi. T-15, T-17 và T-20 kiểm khoản thu đầu tiên, chốt độc lập theo học sinh và kỳ 0đ. [M1](../plans/modules/m1/README.md) có màn Tài khoản. [M6](../plans/modules/m6/README.md) có bước xin quyền nhắc lịch và T-22 dùng số hợp lệ cho nhánh thiếu ứng dụng SMS.
- Checker và phép kiểm riêng đã kiểm toàn bộ 21 file, gồm 8 plan, 34 bước, 52 mã FR, 26 mã T với loại U/I/M gốc và 8 NFR. Các liên kết cục bộ và anchor trỏ đúng. Git blob ID của đặc tả giữ nguyên.
- [CURRENT.md](../CURRENT.md) chờ duyệt bản cập nhật. Chưa triển khai mã ứng dụng, build APK hoặc chạy ca trên ứng dụng.

## Tách kế hoạch theo từng bước ngày 11/12/2026

- [Roadmap](../PLAN.md) dẫn tới 7 thư mục module với 32 file bước. Mỗi thư mục có một `README.md` làm danh mục và giữ điều kiện hoàn tất của module. Phần M5.02 được tách thành [danh sách tạm tính](../plans/modules/m5/m5.02a.md) ở Ngày 4 và [chi tiết kỳ](../plans/modules/m5/m5.02b.md) ở Ngày 5.
- Đã kiểm chứng thứ tự phụ thuộc, điều kiện hoàn tất từng module, 26 định nghĩa ca kiểm thử gốc và các liên kết cục bộ cùng anchor. Bản đặc tả khớp với nội dung trong Git.
- [AGENTS.md](../AGENTS.md) quy định mỗi lượt triển khai một bước. [CURRENT.md](../CURRENT.md) chờ người dùng duyệt và giao M0.01. Kết quả ghi ở đây là kiểm tra tài liệu.

## Tách tài liệu theo từng ca kiểm thử ngày 11/12/2026

- [Danh mục kiểm thử](../docs/tests/README.md) dẫn tới 7 thư mục module và [thư mục nghiệm thu](../docs/tests/nghiem-thu/README.md). Có 50 file riêng cho 26 ca gốc, 14 ca bổ sung, 8 ca phi chức năng và hai kịch bản demo.
- Đã đối chiếu thao tác và kỳ vọng với tài liệu trước khi tách, kiểm các liên kết cục bộ và xác nhận cả 32 bước đều dẫn tới file ca tương ứng. Ví dụ [M0.01](../plans/modules/m0/m0.01.md) dẫn thẳng tới [KT-M0-02](../docs/tests/m0/kt-m0-02.md). Ca dùng qua nhiều bước như [T-02](../docs/tests/m0/t-02.md) giữ một file chung và từng bước chỉ định phần ca cần chạy.
- Phép kiểm trên áp dụng cho tài liệu. [CURRENT.md](../CURRENT.md) tiếp tục ghi trạng thái chờ duyệt kế hoạch và giao bước đầu tiên.

## Đồng bộ quy tắc đổi đơn giá ngày 12/12/2026

- [Đặc tả](../TutorTrack_MVP_Spec.md) thêm FR-02.9 về giá có hiệu lực từ lúc xác nhận. Hai mặc định về chốt tháng và ngừng học theo lớp được đối chiếu với bản trước. Khoản thu đã ghi giữ nguyên.
- [M2.05](../plans/modules/m2/m2.05.md) ghi mốc giá. [M5.01](../plans/modules/m5/m5.01.md) tính theo giờ bắt đầu và [M5.04](../plans/modules/m5/m5.04.md) lưu nhóm giá khi chốt. [T-27](../docs/tests/m5/t-27.md) kiểm các phần tương ứng. Phép đối chiếu số liệu cho kết quả 320.000đ với hai buổi 100.000đ và một buổi 120.000đ, còn 220.000đ sau khi thu 100.000đ.
- Đã kiểm tra thứ tự và liên kết của 33 bước, phạm vi 53 FR, 27 ca theo đặc tả và các điều kiện nghiệm thu. Đã đối chiếu cả ca đăng ký, lớp/học sinh và kiểm sao lưu trước Ngày 7 với bước chịu trách nhiệm tương ứng.
- Kho chưa có cấu hình build Android. Cấu hình IDE cục bộ đang hiển thị JDK 26. Bộ JDK/Gradle/AGP thực tế được xác nhận ở M0.01. Kết quả của lượt này là kiểm tài liệu và phép đối chiếu số liệu, chưa phải kết quả chạy ứng dụng.

## Chốt cách bảo vệ đơn giá khi giờ máy bị lùi ngày 12/12/2026

- Người dùng đồng ý chặn lần đổi giá có thể áp ngược vào buổi cũ. [Đặc tả §8.3](../TutorTrack_MVP_Spec.md#83-m2--lớp-học-học-sinh-và-tham-gia-lớp) và [M2.05](../plans/modules/m2/m2.05.md) yêu cầu so mốc đề xuất với lịch sử giá và thời điểm bắt đầu của buổi cùng lớp đã có điểm danh. Phép kiểm dùng dữ liệu cục bộ.
- Đã mô phỏng mốc giá ngày 01/11 và buổi đã điểm danh ngày 08/11. Mốc sai ngày 07/11 hoặc đúng giờ buổi bị từ chối. Mốc hợp lệ ngày 09/11 giữ buổi cũ ở 100.000đ và áp 50.000đ cho buổi ngày 10/11. Buổi khác lớp hoặc buổi chỉ có trong lịch không làm chặn mốc hợp lệ. [Ca T-27](../docs/tests/m5/t-27.md)
- Đã đồng bộ điều kiện hoàn tất M0/M1 và các ca [sửa điểm danh khi có nhiều mức giá](../docs/tests/m4/t-14.md#kỳ-nhiều-mức-giá), [chốt kỳ sau sinh bù](../docs/tests/m5/t-17.md#phát-hiện-thiếu-điểm-danh-sau-khi-sinh-bù) và [phạm vi đổi lịch](../docs/tests/m3/t-08.md). T-27 tách rõ tính bằng dữ liệu test ở M5.01 và kiểm qua service ở M4.03.
- Đã kiểm 33 bước, 53 mã FR, 27 ca theo đặc tả và các liên kết nội bộ. Kết quả của lượt này là rà tài liệu và mô phỏng quy tắc. [CURRENT.md](../CURRENT.md) chờ người dùng giao M0.01.

## Bộ ảnh tham chiếu giao diện ngày 12/12/2026

- Đã dùng ImageGen tạo 12 ảnh PNG chứa 36 frame Android dọc từ UI-01 đến UI-11. [Danh mục ảnh](../docs/ui/README.md) ghi vị trí của từng frame và liên kết tới bước liên quan. [Prompt tạo ảnh](../docs/ui/prompts.md) ghi nội dung đã dùng.
- Đã xem các ảnh, đối chiếu đủ 36 vị trí trong danh mục, kiểm kích thước 1536 × 1024 và xác nhận 12 tệp PNG nguyên vẹn sau khi lưu vào dự án. Hình xin quyền và trình soạn SMS dùng để minh họa tương tác với Android.
- [PLAN.md](../PLAN.md), [AGENTS.md](../AGENTS.md) và [CURRENT.md](../CURRENT.md) dẫn tới bộ ảnh để tra khi làm bước được giao. Đây là bằng chứng thiết kế giao diện. Ứng dụng vẫn chờ giao bước M0.01.

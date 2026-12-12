# TutorTrack-

TutorTrack là dự án ứng dụng Android chạy ngoại tuyến để gia sư quản lý lớp, học sinh, lịch dạy, điểm danh và học phí. Dự án đang ở giai đoạn duyệt kế hoạch trước khi dựng ứng dụng. Xem [đặc tả MVP](TutorTrack_MVP_Spec.md) và [tiến độ hiện tại](CURRENT.md).

Gia sư có thể đổi đơn giá của lớp đang hoạt động. Giá mới áp dụng cho buổi bắt đầu từ lúc xác nhận, còn các buổi bắt đầu trước mốc đó giữ giá cũ. Nếu giờ máy có thể khiến giá mới áp ngược vào buổi đã điểm danh, TutorTrack nhắc kiểm tra ngày giờ và giữ giá hiện tại.

Xem [51 frame thiết kế UI](docs/ui/README.md) để tra màn hình, trạng thái và bước triển khai tương ứng, gồm các trạng thái học phí, điều kiện chốt và lỗi thao tác.

## Cấu trúc đã có trong kho

```text
TutorTrack-/
├── README.md                    Giới thiệu dự án và cây thư mục
├── TutorTrack_MVP_Spec.md        Yêu cầu, quy tắc nghiệp vụ và tiêu chí nghiệm thu
├── AGENTS.md                    Hướng dẫn cách làm việc trong dự án
├── CURRENT.md                   Tiến độ và bước tiếp theo
├── PLAN.md                      Lộ trình tổng thể 7 ngày
├── plans/                       Kế hoạch thực hiện chi tiết
│   ├── modules/                 Kế hoạch chia theo thư mục module
│   │   ├── m0/                  Nền tảng Android, ví dụ một module
│   │   │   ├── README.md         Danh mục bước và điều kiện hoàn tất M0
│   │   │   ├── m0.01.md          Kiểm bộ công cụ và thiết bị
│   │   │   └── m0.02.md … m0.06.md  Mỗi file hướng dẫn một bước
│   │   └── m1/ … m6/            Các module còn lại, tổ chức theo cùng cách
│   └── ngay-07-qa-va-apk-demo.md  Kế hoạch nghiệm thu và bàn giao APK
├── docs/                        Tài liệu dự án
│   ├── ui/                      Ảnh UI và bảng tra theo bước triển khai
│   └── tests/                   Ca kiểm thử và kết quả mong đợi
│       ├── README.md             Danh mục tra cứu ca kiểm thử
│       ├── m0/                   Ví dụ một thư mục kiểm thử module
│       │   ├── README.md          Danh mục ca của M0
│       │   └── kt-m0-02.md        Ví dụ một file ca kiểm thử riêng
│       ├── m1/ … m6/             Các module kiểm thử còn lại, mỗi ca một file
│       └── nghiem-thu/           Kiểm thử nghiệm thu và kịch bản demo
└── evidence/                    Kết quả kiểm tra thực tế
    ├── thiet-lap-context.md      Lịch sử thiết lập và tổ chức tài liệu
    └── ra-soat-plan-test-ui-2026-12-12.md  Kết quả sửa, rà plan/test/UI và giới hạn kiểm chứng
```

Mỗi lượt triển khai ứng với một bước được giao. Ví dụ, giao [M0.01](plans/modules/m0/m0.01.md) để kiểm bộ công cụ và thiết bị. Sau khi bàn giao kết quả, chờ lệnh mới cho [M0.02](plans/modules/m0/m0.02.md).

## Cấu trúc dự kiến khi triển khai ứng dụng

Các tệp và thư mục dưới đây sẽ được thêm vào cùng thư mục gốc. `<package>` đại diện cho tên gói Android sẽ chọn khi dựng bộ khung. Cách tổ chức dựa trên [kế hoạch nền tảng Android](plans/modules/m0/README.md) và mục 16.1 của [đặc tả MVP](TutorTrack_MVP_Spec.md).

```text
TutorTrack-/
├── settings.gradle.kts          Khai báo dự án và module app
├── build.gradle.kts             Cấu hình build ở cấp dự án
├── gradlew, gradlew.bat          Script chạy Gradle trên Linux/macOS và Windows
├── gradle/                      Tệp hỗ trợ Gradle
│   └── wrapper/                 Gradle Wrapper và phiên bản Gradle của dự án
├── .gitignore                   Quy định các tệp Git bỏ qua
├── local.properties             Tệp cục bộ chỉ vị trí Android SDK trên máy
└── app/                         Module Android tạo APK
    ├── build.gradle.kts         Cấu hình app và thư viện
    └── src/                     Mã nguồn, tài nguyên và mã kiểm thử
        ├── main/                Mã và tài nguyên chính của ứng dụng
        │   ├── AndroidManifest.xml  Khai báo màn hình khởi động, quyền và chính sách sao lưu
        │   ├── res/                 Tài nguyên như văn bản, biểu tượng và chủ đề
        │   └── java/<package>/      Mã Kotlin trong gói của ứng dụng
        │       ├── ui/              Màn hình và trạng thái giao diện
        │       │   ├── auth/        Đăng ký, đăng nhập và tài khoản
        │       │   ├── classes/     Quản lý lớp
        │       │   ├── students/    Quản lý học sinh
        │       │   ├── schedule/    Lịch tuần và buổi học
        │       │   ├── attendance/  Điểm danh
        │       │   ├── tuition/     Học phí, thu tiền và chốt kỳ
        │       │   └── home/        Trang chủ
        │       ├── domain/          Quy tắc về lịch, điểm danh và tính tiền
        │       ├── data/            Đọc, ghi và quản lý dữ liệu
        │       │   ├── local/       Cơ sở dữ liệu Room trên điện thoại
        │       │   └── repository/  Lớp truy cập dữ liệu cho ứng dụng
        │       └── worker/          Tác vụ nhắc lịch chạy nền
        ├── test/                    Mã kiểm thử chạy trên máy phát triển
        └── androidTest/             Mã kiểm thử chạy trên máy ảo hoặc điện thoại
```

Ví dụ, chức năng điểm danh có [kế hoạch thực hiện](plans/modules/m4/README.md) và [ca kiểm thử](docs/tests/m4/README.md). Mã màn hình sẽ nằm trong `ui/attendance/`. Sau khi chạy kiểm thử, kết quả và đường dẫn đến báo cáo được ghi trong `evidence/`.

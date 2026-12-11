# TutorTrack-

TutorTrack là dự án ứng dụng Android chạy ngoại tuyến để gia sư quản lý lớp, học sinh, lịch dạy, điểm danh và học phí. Dự án đang ở giai đoạn duyệt kế hoạch trước khi dựng ứng dụng. Xem [đặc tả MVP](TutorTrack_MVP_Spec.md) và [tiến độ hiện tại](CURRENT.md).

## Cấu trúc đã có trong kho

```text
TutorTrack-/
├── README.md                    Giới thiệu dự án và cây thư mục
├── TutorTrack_MVP_Spec.md        Yêu cầu, quy tắc nghiệp vụ và tiêu chí nghiệm thu
├── AGENTS.md                    Hướng dẫn cách làm việc trong dự án
├── CURRENT.md                   Tiến độ và bước tiếp theo
├── PLAN.md                      Lộ trình tổng thể 7 ngày
├── plans/                       Kế hoạch thực hiện chi tiết
│   ├── modules/                 Kế hoạch từng nhóm việc, từ m0.md đến m6.md
│   └── ngay-07-qa-va-apk-demo.md  Kế hoạch nghiệm thu và bàn giao APK
├── docs/                        Tài liệu dự án
│   └── tests/                   Ca kiểm thử và kết quả mong đợi
│       ├── README.md             Danh mục tra cứu ca kiểm thử
│       ├── m0.md … m6.md          Ca kiểm thử theo từng nhóm việc
│       └── nghiem-thu.md          Ca nghiệm thu toàn ứng dụng
└── evidence/                    Kết quả kiểm tra thực tế
    └── thiet-lap-context.md      Kết quả rà soát bộ tài liệu hiện tại
```

## Cấu trúc dự kiến khi triển khai ứng dụng

Các tệp và thư mục dưới đây sẽ được thêm vào cùng thư mục gốc. `<package>` đại diện cho tên gói Android sẽ chọn khi dựng bộ khung. Cách tổ chức dựa trên [kế hoạch nền tảng Android](plans/modules/m0.md) và mục 16.1 của [đặc tả MVP](TutorTrack_MVP_Spec.md).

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

Ví dụ, chức năng điểm danh có [kế hoạch thực hiện](plans/modules/m4.md) và [ca kiểm thử](docs/tests/m4.md). Mã màn hình sẽ nằm trong `ui/attendance/`. Sau khi chạy kiểm thử, kết quả và đường dẫn đến báo cáo được ghi trong `evidence/`.

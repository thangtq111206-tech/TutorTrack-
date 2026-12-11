# Ngày 7 — Tích hợp, nghiệm thu và APK demo

- **Nguồn** [Đặc tả MVP](../TutorTrack_MVP_Spec.md), §4, §9, §12.3, §15 và §16.3–§16.4.
- **Cần trước** M0–M6 đã qua điều kiện hoàn tất, gồm APK và seed debug từ [M6](modules/m6.md).
- **Đầu ra** APK debug demo cài được, bộ dữ liệu mẫu tái tạo theo hướng dẫn, kết quả QA cho T-01–T-26 và NFR-01–NFR-08, kịch bản A/B đã tập và danh sách lỗi còn mở nếu có.

## Các bước

| Bước | Việc thực hiện | Kết quả để review | Kiểm chứng |
| --- | --- | --- | --- |
| `QA.01` | Dựng APK demo có công cụ seed debug, cài và mở trên thiết bị đích. Ghi bản build, lệnh, đường dẫn APK, thiết bị/API và cách nạp seed theo §16.3. | APK dự kiến bàn giao cài và mở được, có kết quả kiểm cấu hình backup của chính bản APK đó. | [KT-M0-01](../docs/tests/m0.md#kt-m0-01), [KT-M0-04](../docs/tests/m0.md#kt-m0-04) |
| `QA.02` | Chạy các ca module T-01–T-25 trên bản build bàn giao theo loại U/I/M tương ứng. Chạy lại phần bị ảnh hưởng sau khi sửa lỗi. | Có kết quả và đường dẫn báo cáo theo mã ca, gồm khóa kỳ, cách ly tài khoản và dữ liệu sau khi mở lại. | [T-01–T-25](../docs/tests/README.md) |
| `QA.03` | Chạy kiểm thử phi chức năng, diễn tập demo A/B và chạy ca lập lịch thật bằng buổi sắp tới. | Có kết quả NFR, hai kịch bản demo và bằng chứng thông báo mở đúng buổi. | [NFR-01–NFR-08 và Demo A/B](../docs/tests/nghiem-thu.md), [T-26](../docs/tests/m6.md#t-26) |

## Điều kiện hoàn tất

- APK chạy trên máy đích. Các luồng nội bộ hoàn thành trong chế độ máy bay. Đóng/mở app giữ dữ liệu đã commit. Từ chối thông báo và thiếu app SMS vẫn dùng được app.
- Kiểm độ phản hồi mục 9 với 10 lớp, 100 học sinh, 2.000 buổi trên thiết bị demo. Ghi số đo so với mục tiêu khoảng 2 giây và đo băm mật khẩu riêng. Xác nhận bản demo dùng schema ổn định và dữ liệu giả lập.
- Tất cả FR P0 có hành vi thật và toàn bộ ca T-01–T-26 có kết quả ghi nhận. Đạt đối chiếu tiền mục 15.2, khóa trên UI và service, cách ly owner qua truy cập ID. Mọi lỗi nghiêm trọng về chặn luồng, sai tiền, mất dữ liệu, chốt sai, vượt khóa hoặc lọt dữ liệu được khắc phục trước khi gọi đạt mục 16.4.
- Cả hai kịch bản demo chạy được trên đúng APK bàn giao. Các giới hạn về tháng chốt, đơn giá và khoản thu/hoàn tiền được thể hiện hoặc ghi trong tài liệu demo. Khi thiếu bằng chứng hoặc còn ca chưa đạt, ghi cụ thể điều còn thiếu trong báo cáo và [CURRENT.md](../CURRENT.md).

Ghi bằng chứng thực thi vào `evidence/ngay-07-qa-va-apk-demo.md`, dẫn tới APK, seed, báo cáo QA và kịch bản đã chạy.

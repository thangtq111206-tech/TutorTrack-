# Kiểm thử nghiệm thu TutorTrack MVP

[Danh mục kiểm thử](../README.md) · [Plan Ngày 7](../../../plans/ngay-07-qa-va-apk-demo.md) · [Spec §4, §9, §12.3, §15.2 và §16.3–§16.4](../../../TutorTrack_MVP_Spec.md)

## Yêu cầu phi chức năng

| Ca | Nội dung |
| --- | --- |
| [NFR-01](nfr-01.md) | Dùng các chức năng khi ngoại tuyến |
| [NFR-02](nfr-02.md) | Giữ dữ liệu sau khi đóng và mở app |
| [NFR-03](nfr-03.md) | Biểu diễn và tính tiền bằng số nguyên |
| [NFR-04](nfr-04.md) | Đo thời gian phản hồi với dữ liệu demo |
| [NFR-05](nfr-05.md) | Kiểm ngôn ngữ và định dạng hiển thị |
| [NFR-06](nfr-06.md) | Chặn thao tác lặp và xử lý lỗi ghi |
| [NFR-07](nfr-07.md) | Giữ schema và dữ liệu demo |
| [NFR-08](nfr-08.md) | Kiểm dữ liệu giả lập và nội dung log |

## Kiểm cấu hình APK bàn giao

Xác nhận [KT-M0-04](../m0/kt-m0-04.md) đạt trên APK sẽ bàn giao. Chạy lại khi đổi APK và ghi manifest, target SDK và quy tắc backup áp dụng vào evidence của bản đó.

## Kịch bản demo

| Ca | Nội dung |
| --- | --- |
| [Demo A](demo-a.md) | Tạo tài khoản, tạo lớp và sửa lịch |
| [Demo B](demo-b.md) | Điểm danh, thu học phí, chốt kỳ và mở SMS |

## Truy vết mục tiêu nghiệm thu

| Mục tiêu §4 | Kết quả đối chiếu |
| --- | --- |
| G-01 | NFR-01 và Demo A/B |
| G-02 | [T-12](../m5/t-12.md), [T-13](../m4/t-13.md), [T-27](../m5/t-27.md) và Demo B |
| G-03 | [T-15](../m5/t-15.md), [T-16](../m5/t-16.md) và Demo B |
| G-04–G-05 | [T-18](../m5/t-18.md), [T-19](../m5/t-19.md) và [snapshot trong T-27](../m5/t-27.md#chốt-kỳ-và-giữ-lịch-sử) |
| G-06 | [T-01](../m1/t-01.md) và đủ năm nhóm class/student/session/enrollment/invoice trong [T-23](../m0/t-23.md) |
| G-07 | [T-02](../m0/t-02.md), NFR-07 và cài APK demo |
| G-08 | [T-22](../m6/t-22.md) và Demo B |

Khi ghi nghiệm thu theo §16.4, đính kèm APK và lệnh build, cách nạp seed, kết quả T-01–T-27 và NFR-01–NFR-08, kết quả Demo A/B và danh sách lỗi còn mở. Xác nhận thời điểm áp dụng giá mới, giữ giá các buổi cũ và snapshot, điều kiện chốt tháng, giới hạn sửa/xóa/hoàn khoản thu, cảnh báo quyền thông báo và thiếu app SMS. Kiểm các lỗi nghiêm trọng về sai tiền, mất dữ liệu, vượt khóa hoặc dữ liệu lẫn tài khoản.

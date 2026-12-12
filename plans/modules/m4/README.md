# M4 — Điểm danh

[Roadmap](../../../PLAN.md) · [Kiểm thử M4](../../../docs/tests/m4/README.md)

- **Nguồn** [Spec](../../../TutorTrack_MVP_Spec.md), §8.3, §8.5, §8.6.1, §8.6.4, §10–§11. Phạm vi FR-04.1–FR-04.7.
- **Cần trước** Enrollment từ [M2](../m2/README.md) và Session từ [M3](../m3/README.md). M4.03 dùng quy tắc tính tiền của [M5.01](../m5/m5.01.md).
- **Đầu ra** Roster theo thời điểm, điểm danh bù, lưu nguyên tử và khóa theo từng dòng.

## Các bước

| Bước | Việc thực hiện |
| --- | --- |
| [M4.01](m4.01.md) | Lấy danh sách học sinh của buổi |
| [M4.02](m4.02.md) | Tạo màn điểm danh |
| [M4.03](m4.03.md) | Lưu điểm danh trong một giao dịch |
| [M4.04](m4.04.md) | Cập nhật dữ liệu sau khi lưu |

## Điều kiện hoàn tất

[T-11, T-13, T-14](../../../docs/tests/m4/README.md) đạt, gồm rollback insert/update Attendance khi lỗi giữa các dòng của T-11. [T-06](../../../docs/tests/m2/t-06.md#roster-thật-ở-m401m402) đã hoàn tất phần roster thật qua query/UI và [T-19](../../../docs/tests/m5/t-19.md) đã kiểm nhánh khóa bằng dữ liệu test. Với T-13, ghi phần nguồn dữ liệu ở M4.04 và hoàn tất phần hiển thị ở M5.02a; lặp phần số hiển thị sau lỗi của T-11 tại đó. Lặp T-14 và T-19 với khoản thu và kỳ đã chốt thật ở M5.05.

Khi có kết quả, ghi bằng chứng vào `evidence/m4.md` và cập nhật [CURRENT.md](../../../CURRENT.md).

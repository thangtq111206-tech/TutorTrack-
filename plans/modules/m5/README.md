# M5 — Học phí, thanh toán và chốt kỳ

[Roadmap](../../../PLAN.md) · [Kiểm thử M5](../../../docs/tests/m5/README.md)

- **Nguồn** [Spec](../../../TutorTrack_MVP_Spec.md), §8.6.1–§8.6.4, §10–§11, §13, §15. Phạm vi FR-05.1–FR-05.9.
- **Cần trước** Owner, Enrollment và [lịch sử đơn giá](../m2/m2.05.md) từ M2, lịch từ [M3](../m3/README.md) và hợp đồng attendance ở [M4](../m4/README.md). Thực hiện M5.01 sau M4.02 và trước khi nối kiểm tiền vào lần lưu điểm danh.
- **Đầu ra** Tổng hợp kỳ dùng chung, chi tiết học phí, nhiều Payment và snapshot LOCKED.

## Các bước

| Bước | Việc thực hiện |
| --- | --- |
| [M5.01](m5.01.md) | Tính học phí theo kỳ |
| [M5.02a](m5.02a.md) | Danh sách kỳ tạm tính |
| [M5.02b](m5.02b.md) | Chi tiết kỳ học phí |
| [M5.03](m5.03.md) | Ghi nhận khoản thu |
| [M5.04](m5.04.md) | Chốt kỳ và lưu số liệu đã chốt |
| [M5.05](m5.05.md) | Kiểm khóa kỳ và thu theo lịch sử |

## Điều kiện hoàn tất

[T-12 và T-15–T-20](../../../docs/tests/m5/README.md), các phần tính/hiển thị/chốt của [T-27](../../../docs/tests/m5/t-27.md), [T-14](../../../docs/tests/m4/t-14.md), đủ năm nhóm class/student/session/enrollment/invoice của [T-23](../../../docs/tests/m0/t-23.md) và phần thu/chốt của [T-24](../../../docs/tests/m2/t-24.md) đạt. Đối chiếu số tiền của [kịch bản B](../../../docs/tests/nghiem-thu/demo-b.md#đối-chiếu-sớm-ở-m5) trong M5.05. Chạy kịch bản đầy đủ tại M6.04.

Khi có kết quả, ghi bằng chứng vào `evidence/m5.md` và cập nhật [CURRENT.md](../../../CURRENT.md).

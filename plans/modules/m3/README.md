# M3 — Lịch mẫu và buổi theo tuần

[Roadmap](../../../PLAN.md) · [Kiểm thử M3](../../../docs/tests/m3/README.md)

- **Nguồn** [Spec](../../../TutorTrack_MVP_Spec.md), §8.4, §10.1, §11, §13. Phạm vi FR-03.1–FR-03.8.
- **Cần trước** Lớp, khung mẫu và thao tác ngừng lớp từ [M2](../m2/README.md).
- **Đầu ra** Lịch tuần có Session thật, tạo bù và đổi lịch đúng phạm vi.

## Các bước

| Bước | Việc thực hiện |
| --- | --- |
| [M3.01](m3.01.md) | Dùng chung quy tắc lịch và múi giờ |
| [M3.02](m3.02.md) | Sinh và tạo bù buổi học |
| [M3.03](m3.03.md) | Xem lịch tuần và đổi lịch mẫu |
| [M3.04](m3.04.md) | Sửa và hủy từng buổi |

## Điều kiện hoàn tất

[T-07–T-10 và KT-M3-01–KT-M3-02](../../../docs/tests/m3/README.md) đạt với lịch Room, gồm ca lớp tạo giữa tuần và đúng `createdAt`. Phần [tạo bù tuần lịch sử của lớp đã ngừng trong T-24](../../../docs/tests/m2/t-24.md#tạo-bù-tuần-lịch-sử-của-lớp-đã-ngừng-ở-m302) đạt ở M3.02. Tiếp tục kiểm việc gọi lại từ worker bằng [T-25](../../../docs/tests/m6/t-25.md) và [T-26](../../../docs/tests/m6/t-26.md).

Khi có kết quả, ghi bằng chứng vào `evidence/m3.md` và cập nhật [CURRENT.md](../../../CURRENT.md).

# M1 — Tài khoản nội bộ

[Roadmap](../../../PLAN.md) · [Kiểm thử M1](../../../docs/tests/m1/README.md)

- **Nguồn** [Spec](../../../TutorTrack_MVP_Spec.md), §8.2, §10.1–§10.2, §12.1–§12.3. Phạm vi FR-01.1–FR-01.7.
- **Cần trước** Schema User, điều hướng và session store từ [M0](../m0/README.md).
- **Đầu ra** Đăng ký, đăng nhập, khôi phục phiên và màn Tài khoản có thao tác đăng xuất.

## Các bước

| Bước | Việc thực hiện |
| --- | --- |
| [M1.01](m1.01.md) | Tạo form đăng ký |
| [M1.02](m1.02.md) | Băm và kiểm mật khẩu |
| [M1.03](m1.03.md) | Đăng nhập và khôi phục phiên |
| [M1.04](m1.04.md) | Màn Tài khoản và đăng xuất |

## Điều kiện hoàn tất

[T-01 và T-03](../../../docs/tests/m1/README.md) đạt ở mức UI/service tương ứng. Xác thực lại T-01 với lớp thật sau M2 và hủy job theo T-25 sau M6.

Khi có kết quả, ghi bằng chứng vào `evidence/m1.md` và cập nhật [CURRENT.md](../../../CURRENT.md).

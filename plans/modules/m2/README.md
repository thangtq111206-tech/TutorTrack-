# M2 — Lớp, học sinh và quan hệ tham gia

[Roadmap](../../../PLAN.md) · [Kiểm thử M2](../../../docs/tests/m2/README.md)

- **Nguồn** [Spec](../../../TutorTrack_MVP_Spec.md), §8.3, §10–§11, §13. Phạm vi FR-02.1–FR-02.9.
- **Cần trước** Room từ [M0](../m0/README.md), chủ sở hữu từ [M1](../m1/README.md).
- **Đầu ra** Tạo/sửa/lọc lớp và lịch mẫu, hồ sơ dùng chung, quan hệ tham gia, ngừng học/lớp và lịch sử đổi đơn giá.

## Các bước

| Bước | Việc thực hiện |
| --- | --- |
| [M2.01](m2.01.md) | Tạo lớp và kiểm lịch mẫu |
| [M2.02](m2.02.md) | Danh sách lớp và hồ sơ học sinh |
| [M2.03](m2.03.md) | Quản lý quan hệ tham gia lớp |
| [M2.04](m2.04.md) | Ngừng hoạt động lớp |
| [M2.05](m2.05.md) | Đổi đơn giá có hiệu lực từ lúc xác nhận |

## Điều kiện hoàn tất

[T-04–T-06, KT-M2-01, KT-M2-02 và phần ngừng lớp của T-24](../../../docs/tests/m2/README.md) đạt. Hoàn tất phần UI của [T-02](../../../docs/tests/m0/t-02.md) và [KT-M0-05](../../../docs/tests/m0/kt-m0-05.md) trên màn lớp thật. Lặp [T-01](../../../docs/tests/m1/t-01.md) để kiểm cách ly tài khoản qua UI. Kiểm T-24 lại với lịch sinh thật ở M3 và thu/chốt kỳ cũ ở M5, rồi mở trình soạn SMS từ kỳ cũ khi M6 có UI.

Phần [ghi mốc giá của T-27](../../../docs/tests/m5/t-27.md#ghi-mốc-giá) đạt ở M2.05. Phần tính học phí và chốt kỳ được kiểm ở M5.

Khi có kết quả, ghi bằng chứng vào `evidence/m2.md` và cập nhật [CURRENT.md](../../../CURRENT.md).

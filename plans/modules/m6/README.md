# M6 — Trang chủ, nhắc lịch và SMS

[Roadmap](../../../PLAN.md) · [Kiểm thử M6](../../../docs/tests/m6/README.md)

- **Nguồn** [Spec](../../../TutorTrack_MVP_Spec.md), §8.7, §9, §12.3, §15, §16.3. Phạm vi FR-06.1–FR-06.8, tích hợp FR-01.7 và FR-03.2.
- **Cần trước** Phiên từ [M1](../m1/README.md), lịch từ [M3](../m3/README.md), trạng thái buổi từ [M4](../m4/README.md), tổng kỳ từ [M5](../m5/README.md).
- **Đầu ra** Trang chủ có số thật, nhắc cục bộ, trình soạn SMS và bộ seed debug để demo.

## Các bước

| Bước | Việc thực hiện |
| --- | --- |
| [M6.01](m6.01.md) | Nối dữ liệu cho Trang chủ |
| [M6.02](m6.02.md) | Mở trình soạn SMS |
| [M6.03](m6.03.md) | Xin quyền và nhắc lịch nền |
| [M6.04](m6.04.md) | Tạo dữ liệu mẫu demo |

## Điều kiện hoàn tất

- [T-21, T-22, T-25 và T-26](../../../docs/tests/m6/README.md) cùng [KT-M6-01](../../../docs/tests/m6/kt-m6-01.md) và [KT-M6-02](../../../docs/tests/m6/kt-m6-02.md) đều **Đạt**. Với T-26, ghi kết quả đăng ký work và quan sát thông báo mở đúng buổi trên thiết bị demo theo cửa sổ hợp lệ.
- [Demo B](../../../docs/tests/nghiem-thu/demo-b.md) chạy trọn qua giao diện trên APK demo. Phần SMS của [T-24](../../../docs/tests/m2/t-24.md) đạt và [KT-M0-04](../../../docs/tests/m0/kt-m0-04.md) xác nhận backup trên cùng APK.
- Evidence ghi kết quả theo mã ca, biến thể, bản build và thiết bị/API. Nếu một ca bắt buộc **Không đạt** hoặc **Chưa chạy**, M6 vẫn đang mở. Ghi điều kiện cần để chạy lại vào CURRENT.

Khi có kết quả, ghi bằng chứng vào `evidence/m6.md` và cập nhật [CURRENT.md](../../../CURRENT.md).

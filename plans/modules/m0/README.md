# M0 — Nền tảng và dữ liệu

[Roadmap](../../../PLAN.md) · [Kiểm thử M0](../../../docs/tests/m0/README.md)

- **Nguồn** [Spec](../../../TutorTrack_MVP_Spec.md), §8.1, §9–§12, §16.1. Phạm vi FR-00.1–FR-00.5.
- **Cần trước** Repo hiện có đặc tả và tài liệu kế hoạch. Kiểm kê SDK/JDK xem [bằng chứng thiết lập](../../../evidence/thiet-lap-context.md).
- **Đầu ra** App Android khởi chạy offline, Room schema v1, điều hướng và cơ chế truy cập dữ liệu theo phiên.

## Các bước

| Bước | Việc thực hiện |
| --- | --- |
| [M0.01](m0.01.md) | Kiểm bộ công cụ và thiết bị |
| [M0.02](m0.02.md) | Tạo bộ khung Android |
| [M0.03](m0.03.md) | Build, cài và mở APK ngoại tuyến |
| [M0.04](m0.04.md) | Tạo schema Room |
| [M0.05](m0.05.md) | Nối phiên và truy cập theo chủ sở hữu |
| [M0.06](m0.06.md) | Kiểm luồng đọc và ghi dữ liệu |

## Điều kiện hoàn tất

APK debug dựng và mở được theo README. KT-M0-01–KT-M0-04, KT-M0-06 và phần Room/service của T-02 đạt. T-23 đạt trên các đường truy cập hiện có. Kiểm T-01 ở M1 khi có đăng nhập/đăng xuất. Ghi phần UI của T-02 và KT-M0-05 cần chạy ở M2.02, rồi kiểm lại T-23 khi M2–M5 có đủ lớp, buổi, Enrollment và Invoice.

Khi có kết quả, ghi bằng chứng vào `evidence/m0.md` và cập nhật [CURRENT.md](../../../CURRENT.md).

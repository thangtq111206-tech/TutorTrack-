# Trạng thái TutorTrack

Cập nhật ngày 12/12/2026. **Đã có bộ ảnh UI theo các bước module. Chờ giao bước M0.01.**

## Phạm vi hiện tại

- [Roadmap 7 ngày](PLAN.md) dẫn tới 7 thư mục module và [kế hoạch nghiệm thu](plans/ngay-07-qa-va-apk-demo.md). Mỗi bước triển khai có một file riêng. [README.md](README.md) mô tả cây thư mục hiện có và cấu trúc Android dự kiến. M0 chốt phần Room/service của T-02. Phần UI của T-02 và KT-M0-05 chạy ở M2.02 trên màn lớp thật.
- [Đặc tả](TutorTrack_MVP_Spec.md), [M2.05](plans/modules/m2/m2.05.md) và [T-27](docs/tests/m5/t-27.md) ghi điều kiện chặn mốc đổi giá chạm vào buổi đã lưu điểm danh. Khoản đã thu, kỳ đã chốt và hai mặc định về chốt tháng/ngừng học theo lớp được giữ nguyên.
- [Tài liệu kiểm thử](docs/tests/README.md) tách rõ phần tính tiền bằng dữ liệu test ở M5.01 và phần lưu điểm danh ở M4.03. Đã bổ sung các trường hợp sửa điểm danh khi có nhiều mức giá, chốt kỳ sau sinh bù và đổi mẫu lịch từ tuần khác.
- [Bộ ảnh UI](docs/ui/README.md) gồm 36 frame trong 12 ảnh, có bảng tra theo mã bước. Dùng khi triển khai theme, màn hình, hộp thoại và trạng thái trong từng module.
- [Bằng chứng](evidence/thiet-lap-context.md) ghi kết quả kiểm tài liệu. Chưa có mã ứng dụng, APK hay kết quả chạy test ứng dụng.
- [Hướng dẫn làm việc](AGENTS.md) yêu cầu thực hiện đúng một bước được giao, kiểm chứng, cập nhật trạng thái rồi chờ lệnh tiếp theo.

## Next action

Chờ người dùng giao [M0.01 — kiểm bộ công cụ và thiết bị](plans/modules/m0/m0.01.md). Sau khi bàn giao M0.01, chờ lệnh riêng cho bước tiếp theo.

# Trạng thái TutorTrack

Cập nhật ngày 12/12/2026. **Đã bổ sung các khoảng trống từ lượt rà soát; tài liệu sẵn sàng để bắt đầu M0.01 khi được giao. Chưa triển khai ứng dụng.**

## Phạm vi hiện tại

- [Roadmap 7 ngày](PLAN.md) dẫn tới 7 thư mục module và [kế hoạch nghiệm thu](plans/ngay-07-qa-va-apk-demo.md). Mỗi bước triển khai có một file riêng. [README.md](README.md) mô tả cây thư mục hiện có và cấu trúc Android dự kiến. M0 chốt phần Room/service của T-02. Phần UI của T-02 và KT-M0-05 chạy ở M2.02 trên màn lớp thật.
- [Đặc tả](TutorTrack_MVP_Spec.md), [M2.05](plans/modules/m2/m2.05.md) và [T-27](docs/tests/m5/t-27.md) ghi điều kiện chặn mốc đổi giá chạm vào buổi đã lưu điểm danh. Khoản đã thu, kỳ đã chốt và hai mặc định về chốt tháng/ngừng học theo lớp được giữ nguyên.
- [Tài liệu kiểm thử](docs/tests/README.md) giữ 51 file ca và 33 bước. Đã thêm kiểm Student khác tài khoản vào T-23, tạo lớp giữa tuần/đúng createdAt vào T-07, bù lịch sử lớp đã ngừng vào T-24, lỗi DB giữa dòng insert/update điểm danh vào T-11 và nhắc qua hai tuần/hai tài khoản vào T-25. T-06 tách phần hộp thoại/fixture ở M2.03 khỏi query/roster UI thật ở M4.01–M4.02. Gate và liên kết kiểm lại đã đồng bộ với các bước nhận phần việc.
- [Bộ ảnh UI](docs/ui/README.md) giữ 51 frame trong 17 ảnh. Các trạng thái thu đủ chưa chốt, kỳ 0đ, lý do chưa chốt, SMS và lỗi form đã đối chiếu. Ảnh 05 mới đặt cảnh báo thay chỉnh riêng ở vị trí chung cho cả hai phạm vi; danh mục và prompt thực đã dùng được cập nhật. Không thêm frame hoặc mã quản lý.
- [Bằng chứng rà soát lần này](evidence/ra-soat-plan-test-ui-2026-12-12.md) ghi phạm vi sửa, dữ liệu đối chiếu, ảnh và kết quả kiểm. [Lịch sử thiết lập](evidence/thiet-lap-context.md) được giữ nguyên. Chưa có mã ứng dụng, APK hay kết quả chạy test ứng dụng; các ca app vẫn **Chưa chạy**.
- [Hướng dẫn làm việc](AGENTS.md) yêu cầu thực hiện đúng một bước được giao, kiểm chứng, cập nhật trạng thái rồi chờ lệnh tiếp theo.

## Next action

Chờ giao [M0.01 — kiểm bộ công cụ và thiết bị](plans/modules/m0/m0.01.md). Các điểm thiếu đã báo được bổ sung và không còn điểm chặn đã biết trong tài liệu; chưa có bước triển khai Android nào được giao. Sau khi hoàn thành bước được giao, kiểm chứng và bàn giao rồi dừng theo AGENTS.md.

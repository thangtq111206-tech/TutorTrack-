# PRD / SPEC: TutorTrack — MVP Android trong 7 ngày

**Trạng thái:** Bản đặc tả đề xuất để triển khai và kiểm thử.  
**Ngày soạn:** 10/12/2026.  
**Đầu ra:** Ứng dụng Android chạy cục bộ, APK demo và bộ dữ liệu mẫu.  
**Nguyên tắc:** Hoàn thành luồng nghiệp vụ, tính đúng tiền, bảo vệ dữ liệu đã chốt; giữ giao diện và kiến trúc đơn giản.

## 1. Tóm tắt

TutorTrack giúp một gia sư quản lý lớp, hồ sơ học sinh dùng chung giữa nhiều lớp, lịch học theo tuần, điểm danh và học phí theo tháng. Mỗi tài khoản chỉ truy cập dữ liệu của chính mình trên cùng thiết bị.

Luồng chính: **Đăng ký → Đăng nhập → Tạo lớp và lịch mẫu → Thêm học sinh → Xem/mở buổi học → Điểm danh → Xem học phí → Ghi nhận nhiều lần thanh toán → Chốt kỳ → Mở ứng dụng SMS với nội dung soạn sẵn.**

Đặc tả chia thành 7 module M0–M6. Mỗi module có các bước làm, yêu cầu có mã FR và điều kiện hoàn thành. Mục 15 cung cấp ca kiểm thử; mục 16 chia công việc thành 7 ngày. Đây là các module nghiệp vụ trong một ứng dụng, không phải 7 Gradle module.

## 2. Vấn đề cần giải quyết

Gia sư thường quản lý học sinh, lịch và tiền học bằng sổ hoặc bảng tính rời rạc. Khi học sinh nghỉ, lịch đổi hoặc phụ huynh đóng nhiều đợt, việc đối chiếu buổi có mặt với tiền đã thu dễ sai.

MVP phải trả lời được bốn câu hỏi:

1. Hôm nay dạy lớp nào và buổi nào còn thiếu điểm danh?
2. Học sinh này thực sự có mặt bao nhiêu buổi trong lớp và tháng đang xem?
3. Phụ huynh đã đóng bao nhiêu, còn thiếu bao nhiêu?
4. Khoản đã chốt có giữ nguyên khi gia sư thao tác ở các màn hình khác không?

## 3. Người dùng

| Đối tượng | Vai trò trong MVP |
| --- | --- |
| Gia sư | Người duy nhất thao tác: tạo tài khoản, quản lý lớp/học sinh, điểm danh, ghi nhận tiền và chốt kỳ |
| Học sinh | Hồ sơ dữ liệu; không có tài khoản đăng nhập |
| Phụ huynh | Thông tin liên hệ trong hồ sơ học sinh; nhận SMS do gia sư chủ động gửi từ ứng dụng SMS |

Một tài khoản tương ứng một gia sư. Không có quản trị viên, phân quyền nhân viên hoặc lớp được chia sẻ giữa các tài khoản.

## 4. Mục tiêu và tiêu chí thành công

| Mã | Tiêu chí đo được |
| --- | --- |
| G-01 | Thực hiện được toàn bộ luồng chính bằng dữ liệu trong Room, không cần mạng |
| G-02 | Tổng học phí bằng tổng đơn giá của từng buổi có mặt, lấy giá có hiệu lực lúc buổi bắt đầu. Buổi vắng, chưa điểm danh hoặc đã hủy không tính tiền |
| G-03 | Một kỳ nhận được ít nhất 2 lần thanh toán và hiển thị đúng tổng/đã thu/còn thiếu |
| G-04 | Chốt một học sinh/lớp/tháng không khóa học sinh khác, lớp khác hoặc tháng khác |
| G-05 | Không thể sửa dữ liệu tài chính đã chốt qua UI hoặc lời gọi repository/service thông thường |
| G-06 | Hai tài khoản trên cùng thiết bị không xem hoặc ghi dữ liệu của nhau |
| G-07 | Đóng/mở lại ứng dụng vẫn giữ dữ liệu đã lưu; bản demo không có lỗi làm dừng luồng chính |
| G-08 | Mở được trình soạn SMS với đúng số phụ huynh và số liệu kỳ đang xem; không tự gửi |

## 5. Không thuộc phạm vi

Giữ nguyên các loại trừ trong đề xuất: Google Login/Firebase/xác thực bên thứ ba; máy chủ, Internet và đồng bộ; tài khoản phụ huynh; cổng thanh toán/ngân hàng/QR thực; tự gửi SMS; nhiều gia sư quản lý chung lớp; hoàn tiền/chuyển dư/công nợ phức tạp; xuất Excel/PDF; biểu đồ nâng cao.

Để hoàn thành trong một tuần, MVP cũng không làm:

- Quên/đổi mật khẩu, xác minh email, chỉnh sửa hoặc xóa tài khoản.
- Đặt giá có hiệu lực lùi ngày hoặc hẹn giờ đổi giá, sửa/xóa lịch sử giá; học bổng, giảm giá, học phí theo gói hoặc theo từng học sinh.
- Mở khóa kỳ đã chốt; sửa/xóa giao dịch thanh toán đã ghi nhận.
- Học sinh nghỉ rồi quay lại cùng lớp; quản lý nhiều đợt nhập học trong một lớp.
- Chỉnh ngày tham gia/ngừng học về quá khứ; thêm/sửa buổi quá khứ bằng UI.
- Lịch kéo thả, lịch tháng dạng lưới, phát hiện trùng lịch giữa các lớp.
- Buổi học qua đêm, điểm danh hàng loạt, nhập/xuất dữ liệu.
- UI tablet, nhiều ngôn ngữ, tùy biến giao diện, phát hành Play Store.

Các mục trên là giới hạn sản phẩm của bản demo, không phải lỗi cần xử lý trong tuần triển khai.

## 6. Giả định và quyết định để giữ phạm vi nhỏ

Các quyết định dưới đây bổ sung chỗ chưa rõ trong mô tả gốc. Có thể dùng để lập kế hoạch ngay; cần thống nhất trước khi code nếu muốn hành vi khác.

| Mã | Quyết định đề xuất | Lý do / hệ quả |
| --- | --- | --- |
| A-01 | Một người đã biết Kotlin/Compose/Room, làm khoảng 6–8 giờ/ngày trong 7 ngày | Nếu còn phải học nền tảng, lịch này có rủi ro cao |
| A-02 | Tiền VND lưu bằng `Long`. Đơn giá > 0. Giá đầu có hiệu lực từ lúc tạo lớp, giá mới có hiệu lực từ lúc xác nhận đổi giá thành công | Một kỳ có thể có nhiều mức giá. Giá của buổi đã bắt đầu được giữ lại kể cả khi điểm danh bù |
| A-03 | “Ngừng học” áp dụng cho quan hệ học sinh–lớp, không vô hiệu hóa hồ sơ học sinh toàn cục | Học sinh vẫn có thể học lớp khác |
| A-04 | Tuần từ thứ Hai đến Chủ nhật; múi giờ nghiệp vụ cố định `Asia/Ho_Chi_Minh` | Kỳ học phí và thông báo cùng sử dụng một cách xác định ngày |
| A-05 | “Buổi đã diễn ra” được hiểu là buổi đã đến giờ bắt đầu | Từ thời điểm đó không sửa ngày/giờ/hủy buổi; vẫn có thể điểm danh bù nếu kỳ chưa chốt |
| A-06 | Chỉ chốt **tháng đã kết thúc**, khi đủ điểm danh liên quan và đã thu đủ | Tránh khóa tháng khi còn buổi tương lai hoặc bỏ sót buổi chưa điểm danh; dùng dữ liệu tháng trước để demo chốt |
| A-07 | Không nhận số tiền vượt số còn thiếu; sửa điểm danh bị từ chối nếu làm tổng mới nhỏ hơn số đã thu | MVP không có hoàn tiền hoặc chuyển tiền dư |
| A-08 | Mỗi lần lưu điểm danh phải chọn đủ các học sinh có thể chỉnh sửa trong buổi | Không phải xây dựng luồng lưu nháp/điểm danh một phần |
| A-09 | Nhắc học bằng thông báo cục bộ, có thể trễ do hệ điều hành; không cam kết đúng từng phút | Dùng WorkManager và nhắc trong ứng dụng; chưa làm exact alarm |
| A-10 | `minSdk = 26`; ưu tiên một điện thoại dọc và một emulator đã chọn | Giảm xử lý tương thích; PBKDF2-HMAC-SHA256 có sẵn từ API 26 [S6] |
| A-11 | Tài khoản chỉ tồn tại trên máy đã tạo; xóa dữ liệu/gỡ ứng dụng có thể mất toàn bộ dữ liệu | Không có cơ chế khôi phục từ máy chủ |

**Phân biệt:** “Đã thu đủ” là trạng thái tiền được tính tự động; “Đã chốt” chỉ xuất hiện sau thao tác xác nhận riêng. Thu đủ không tự khóa kỳ.

## 7. User stories và luồng chính

| Mã | Nhu cầu | Kết quả quan sát được |
| --- | --- | --- |
| US-01 | Là gia sư, tôi muốn có tài khoản riêng trên điện thoại dùng chung | Đăng nhập A/B cho hai bộ dữ liệu tách biệt |
| US-02 | Tôi muốn tạo lớp có đơn giá và lịch mẫu, sau đó có thể điều chỉnh giá | Lớp có các buổi cụ thể. Các buổi bắt đầu từ lúc đổi dùng giá mới, các buổi bắt đầu trước đó giữ giá cũ |
| US-03 | Tôi muốn dùng một hồ sơ học sinh ở nhiều lớp | Không phải nhập lại phụ huynh; mỗi lớp có lịch sử và học phí riêng |
| US-04 | Tôi muốn đổi lịch tuần này hoặc từ tuần này trở đi | Phạm vi được xác nhận; buổi đã bắt đầu được giữ nguyên |
| US-05 | Tôi muốn đánh dấu có mặt/vắng mặt | Học phí chưa chốt thay đổi đúng sau khi lưu |
| US-06 | Tôi muốn ghi nhận phụ huynh đóng nhiều đợt | Có lịch sử từng lần đóng và số còn thiếu |
| US-07 | Tôi muốn khóa khoản đã quyết toán | Không sửa được điểm danh liên quan của đúng kỳ đó |
| US-08 | Tôi muốn gửi số liệu học phí cho phụ huynh | Ứng dụng SMS mở với người nhận và nội dung đúng |

### 7.1. Luồng vận hành

1. Đăng ký và đăng nhập tài khoản gia sư.
2. Tạo lớp bằng form gồm thông tin lớp và ít nhất một khung lịch tuần.
3. Tạo học sinh mới hoặc chọn hồ sơ đang có để thêm vào lớp.
4. Mở lịch tuần, kiểm tra và điều chỉnh nếu cần.
5. Khi buổi đến giờ bắt đầu, mở buổi, chọn trạng thái từng học sinh và lưu.
6. Mở học phí tháng để xem số buổi có mặt và công nợ.
7. Nhập một hoặc nhiều khoản thanh toán, mỗi lần không vượt số còn thiếu.
8. Với tháng đã kết thúc: hoàn tất điểm danh, thu đủ, chọn Chốt và xác nhận.
9. Chọn Gửi thông báo để mở SMS; gia sư kiểm tra và chủ động gửi.

## 8. Yêu cầu chức năng theo module

**Ưu tiên:** P0 bắt buộc để đạt MVP; P1 chỉ làm khi P0 đã hoàn tất. Tất cả FR bên dưới là P0 nếu không ghi khác.

### 8.1. M0 — Nền tảng và dữ liệu

**Đầu vào:** Dự án Android trống.  
**Đầu ra:** App điều hướng được, Room hoạt động, dữ liệu tồn tại sau khi mở lại.

| Mã | Yêu cầu |
| --- | --- |
| FR-00.1 | Dùng Kotlin, Compose, Room; không có backend hoặc yêu cầu kết nối mạng trong luồng chính |
| FR-00.2 | Mọi thao tác ghi trả về thành công hoặc lỗi rõ ràng; UI chỉ báo đã lưu sau khi DB commit |
| FR-00.3 | Mọi truy vấn dữ liệu nghiệp vụ phải giới hạn theo tài khoản hiện tại; tra cứu bằng ID vẫn kiểm tra chủ sở hữu |
| FR-00.4 | Các thao tác nhiều bước ảnh hưởng tiền, điểm danh, lịch hoặc nạp dữ liệu mẫu phải nguyên tử bằng transaction |
| FR-00.5 | Không chạy truy vấn DB hoặc băm mật khẩu trên luồng UI; màn hình có trạng thái đang tải, rỗng và lỗi |

**Các bước làm:**

1. Tạo một `app` module, theme Material 3 và điều hướng tối thiểu.
2. Tạo entities/DAO/database schema v1 theo mục 11; viết converter ngày/giờ cần dùng.
3. Tạo `AppContainer` để cung cấp database, repositories, clock và session store.
4. Tách các thao tác có quy tắc thành `ScheduleService`, `AttendanceService`, `BillingService`; không đặt công thức tiền trong Composable.
5. Thêm kiểm tra `currentUserId` dùng chung và kết quả lỗi nghiệp vụ.

**Hoàn thành khi:** Lưu/đọc được dữ liệu thật, khởi động lại còn dữ liệu và service từ chối ID của tài khoản khác. Kiểm phần Room/service của T-02 và các đường đã có của T-23 ở M0. Kiểm T-01 ở M1 sau khi có đăng nhập và đăng xuất. Chạy phần UI của T-02 ở M2.02.

### 8.2. M1 — Tài khoản nội bộ

**Đầu vào:** M0.  
**Đầu ra:** Tạo tài khoản, đăng nhập, duy trì phiên và đăng xuất.

| Mã | Yêu cầu |
| --- | --- |
| FR-01.1 | Đăng ký bằng tên hiển thị, tên đăng nhập, mật khẩu và xác nhận mật khẩu |
| FR-01.2 | Tên đăng nhập được trim và chuẩn hóa chữ thường để kiểm tra duy nhất; đề xuất 3–30 ký tự `a-z`, `0-9`, `_`, `.` |
| FR-01.3 | Mật khẩu 8–128 ký tự, phân biệt hoa/thường, không tự trim; xác nhận phải khớp |
| FR-01.4 | Lưu hash và salt riêng từng tài khoản; không lưu hoặc ghi log mật khẩu thô |
| FR-01.5 | Đăng nhập sai hiển thị “Tên đăng nhập hoặc mật khẩu không đúng”; không chuyển vào màn hình nghiệp vụ |
| FR-01.6 | Phiên chỉ lưu ID tài khoản; mở lại app phục hồi phiên nếu tài khoản còn tồn tại |
| FR-01.7 | Đăng xuất xóa phiên, xóa back stack nghiệp vụ, hủy thông báo/job của phiên; tài khoản và dữ liệu vẫn còn |

**Các bước làm:**

1. Tạo Register/Login và kiểm tra dữ liệu nhập.
2. Viết `PasswordHasher` và `AuthRepository`.
3. Lưu `currentUserId` bằng Preferences DataStore; màn hình khởi động chọn Login hoặc Trang chủ.
4. Kiểm tra lại chủ sở hữu khi mở từ notification hoặc quay lại ứng dụng.

**Hoàn thành khi:** A đăng ký/đăng nhập/đăng xuất được, B không thấy dữ liệu A, nút Back không quay về dữ liệu đã đăng xuất. Test T-01 và T-03. Kiểm lại cách ly bằng lớp thật ở M2.02 và hủy job theo T-25 ở M6.03.

### 8.3. M2 — Lớp học, học sinh và tham gia lớp

**Đầu vào:** M1.  
**Đầu ra:** Có lớp, có danh sách học sinh và quan hệ tham gia độc lập giữa các lớp.

| Mã | Yêu cầu |
| --- | --- |
| FR-02.1 | Tạo lớp gồm tên, môn, đơn giá ban đầu/học sinh/buổi, mô tả tùy chọn và ít nhất một khung lịch tuần. Lưu lớp, lịch mẫu và bản ghi giá đầu tiên trong một transaction |
| FR-02.2 | Tên lớp/môn sau trim không được rỗng. Đơn giá ban đầu và đơn giá mới là số nguyên VND > 0 trong giới hạn `Long` |
| FR-02.3 | Danh sách mặc định hiện lớp đang hoạt động; có bộ lọc để xem lớp ngừng hoạt động; có thể sửa tên/môn/mô tả |
| FR-02.4 | Hồ sơ học sinh có họ tên bắt buộc; ngày sinh, số học sinh, tên/số phụ huynh và ghi chú tùy chọn; sửa hồ sơ dùng chung cập nhật ở mọi lớp |
| FR-02.5 | Khi thêm vào lớp, có hai lựa chọn: tạo hồ sơ mới hoặc chọn hồ sơ hiện có của tài khoản; thao tác tạo mới và tham gia lớp phải cùng thành công hoặc cùng thất bại |
| FR-02.6 | Một hồ sơ có thể ở nhiều lớp; không cho thêm trùng cùng học sinh vào cùng lớp; trùng tên không mặc nhiên là trùng hồ sơ |
| FR-02.7 | Ngừng học chỉ kết thúc quan hệ với lớp đang chọn tại thời điểm xác nhận; không xóa hồ sơ, attendance, kỳ học phí hoặc khoản thu |
| FR-02.8 | Ngừng hoạt động lớp cần xác nhận; ngừng sinh lịch và hủy các buổi chưa bắt đầu, giữ nguyên lịch sử, điểm danh bù, công nợ, thanh toán và SMS |
| FR-02.9 | Gia sư được đổi đơn giá của lớp đang hoạt động thuộc tài khoản hiện tại. Sau khi xác nhận, ghi thêm mốc giá sau khi kiểm thời điểm trong transaction. Buổi bắt đầu từ mốc hợp lệ dùng giá mới, kể cả buổi đã sinh lịch trước. Buổi bắt đầu trước mốc giữ giá lúc bắt đầu. Từ chối lần đổi giá nếu mốc đề xuất chạm một buổi cùng lớp đã có điểm danh |

**Quy tắc học sinh tham gia:**

- `joinedAt` được gán khi thêm vào lớp; `leftAt` rỗng khi đang học và được gán một lần khi ngừng học.
- Thuộc danh sách một buổi khi `joinedAt <= session.startAt` và (`leftAt` rỗng hoặc `session.startAt < leftAt`).
- Tra cứu buổi cũ theo khoảng thời gian tham gia, không lọc bằng trạng thái “đang học” ở hiện tại.
- Ngừng học lúc 18:00 không làm mất buổi đã bắt đầu lúc 17:00; không xuất hiện ở buổi bắt đầu lúc 19:00.
- Học sinh thêm sau giờ bắt đầu không được thêm ngược vào danh sách buổi đó.
- Ngừng hoạt động lớp đặt `archivedAt`, kết thúc các quan hệ đang học tại thời điểm đó và hủy buổi tương lai. Các thay đổi này không tính lại lịch sử.
- Hồ sơ phụ huynh nằm trong `Student`; không tạo entity hoặc tài khoản phụ huynh.

**Các bước làm:**

1. Làm danh sách lớp, form lớp và màn hình chi tiết lớp.
2. Làm form hồ sơ và picker chọn học sinh hiện có; picker cho phép tìm theo tên.
3. Tạo quan hệ Enrollment và ngăn thêm trùng ở cả service lẫn ràng buộc DB.
4. Làm Ngừng học, Ngừng hoạt động lớp và bộ lọc lịch sử.
5. Làm thao tác Đổi đơn giá riêng ở chi tiết lớp, hiển thị giá đang áp dụng và giải thích giá mới áp dụng từ lúc xác nhận. Trong transaction, kiểm phiên, owner, trạng thái lớp và lấy mốc đề xuất từ clock. Mốc mới phải sau mốc giá cuối và sau `startAt` của mọi buổi cùng owner và lớp đã có dòng điểm danh được lưu, kể cả dòng Vắng mặt. Khi mốc không đạt, giữ dữ liệu cũ và báo “Vui lòng kiểm tra ngày giờ trên điện thoại rồi thử lại.” Buổi chỉ có trong lịch vẫn nhận giá mới khi bắt đầu từ mốc hợp lệ. Phép kiểm offline dựa trên dữ liệu đã ghi nhận trên thiết bị.

**Hoàn thành khi:** Dùng cùng An ở hai lớp được, ngừng ở lớp A giữ nguyên lớp B và lịch sử vẫn xem được. Đổi giá ghi thêm được mốc đúng thời điểm và bảo toàn các mốc cũ. Test T-04–T-06, T-24 và phần tạo/đổi giá của T-27.

### 8.4. M3 — Lịch mẫu và buổi học theo tuần

**Đầu vào:** M2 có lịch mẫu hợp lệ.  
**Đầu ra:** Sinh buổi học không trùng, sửa đúng phạm vi và giữ lịch sử.

| Mã | Yêu cầu |
| --- | --- |
| FR-03.1 | Mỗi khung lịch gồm thứ trong tuần, giờ bắt đầu và giờ kết thúc; kết thúc phải sau bắt đầu trong cùng ngày; không cho hai khung của cùng lớp chồng nhau |
| FR-03.2 | Tự sinh buổi từ lịch mẫu khi tạo lớp, khi mở app, khi mở lịch và khi worker bảo trì chạy; gọi nhiều lần không tạo trùng |
| FR-03.3 | Tạo trước đến hết tuần kế tiếp; khi app lâu ngày chưa mở, tạo bù các tuần chưa có từ lịch mẫu đang lưu trước khi cho phép đổi mẫu |
| FR-03.4 | Khi lưu thay đổi lịch tuần hiện tại, hỏi “Chỉ tuần này” hoặc “Từ tuần này trở đi”; mặc định chọn phạm vi hẹp |
| FR-03.5 | “Chỉ tuần này” thay các buổi chưa bắt đầu của tuần hiện tại, không đổi mẫu và các tuần sau |
| FR-03.6 | “Từ tuần này trở đi” thay các buổi chưa bắt đầu của tuần hiện tại và các tuần tương lai đã tạo, đồng thời cập nhật mẫu cho tuần chưa tạo |
| FR-03.7 | Cho sửa ngày/giờ hoặc hủy một buổi chưa bắt đầu; thao tác một buổi không đổi mẫu; buổi hủy không tính phí và không bị sinh lại |
| FR-03.8 | Không sửa/hủy buổi đã bắt đầu, kể cả buổi chưa điểm danh; cập nhật mẫu không tác động tới buổi này |

**Cách triển khai nhỏ nhất:**

1. `ScheduleSlot` là mẫu hiện tại, `Session` là buổi có ngày/giờ cụ thể.
2. `ClassWeek` đánh dấu tuần đã sinh, duy nhất theo lớp + ngày thứ Hai. Marker vẫn tồn tại nếu tuần bị hủy hết buổi hoặc có chỉnh riêng.
3. `ensureWeeks` chạy trong transaction: tuần chưa sinh thì tạo các Session phù hợp và marker; tuần đã sinh thì giữ nguyên. Không dùng cách “mỗi lần mở app chèn lại từ lịch mẫu”.
4. Khi lớp vừa tạo, không sinh buổi có giờ bắt đầu trước `class.createdAt`. Khi tạo bù sau thời gian không mở app, vẫn sinh các buổi từ ngày lớp đã tồn tại theo mẫu đã lưu. Nếu lớp đã ngừng, chỉ tạo bù lịch sử có `startAt < archivedAt`, không sinh buổi từ thời điểm ngừng trở đi.
5. Trước khi đổi mẫu, tạo bù tất cả tuần còn thiếu đến tuần kế tiếp bằng mẫu cũ. Sau đó áp dụng thay đổi cho phần tương lai trong phạm vi được chọn. Vì MVP chỉ sửa mẫu từ tuần hiện tại, chưa cần bảng phiên bản mẫu.
6. Với thao tác thay cả tuần, giữ nguyên Session đã bắt đầu; đánh dấu hủy các Session sắp tới bị thay thế và tạo Session mới trong cùng transaction. Marker ngăn việc hồi sinh lịch cũ.
7. Nội dung mới có giờ trong quá khứ của tuần hiện tại được bỏ qua và hiển thị giải thích; không tự tạo buổi quá khứ qua form sửa lịch.
8. Sửa một buổi chỉ trong cùng tuần đang xem. Tuần tương lai đã sinh cho phép sửa từng buổi; thay mẫu chung thực hiện từ tuần hiện tại. Tuần quá khứ chỉ xem.
9. Trước khi lưu, kiểm tra toàn bộ lịch kết quả của lớp, kể cả buổi đã bắt đầu được giữ lại: không có hai Session không hủy bị chồng giờ hoặc trùng thời điểm. Nếu cấu hình mới đụng buổi đang diễn ra, từ chối và yêu cầu đổi giờ; không sửa buổi cũ để nhường chỗ.

Khi thay toàn bộ lịch từ tuần hiện tại, hộp thoại phải nói rõ các chỉnh riêng ở những buổi tương lai trong phạm vi đó cũng được thay thế. Không cần cơ chế giữ ngoại lệ phức tạp.

**Đầu tuần:** Worker/ứng dụng kiểm tra tuần mới và hiển thị nhắc “Kiểm tra lịch tuần này”. Không phát thông báo cũ cho từng tuần đã bỏ lỡ. Chi tiết kỹ thuật tại M6.

**Hoàn thành khi:** Mở lịch nhiều lần không tăng số buổi; lịch sửa riêng không tự quay lại; buổi đã bắt đầu không đổi; tuần mới theo mẫu đúng. Test T-07–T-10.

### 8.5. M4 — Điểm danh

**Đầu vào:** M3 có buổi đến giờ và M2 có học sinh thuộc buổi.  
**Đầu ra:** Attendance được lưu nguyên tử, học phí chưa chốt phản ánh đúng kết quả.

| Mã | Yêu cầu |
| --- | --- |
| FR-04.1 | Chỉ mở thao tác điểm danh từ giờ bắt đầu; buổi tương lai được xem danh sách dự kiến nhưng chưa ghi attendance |
| FR-04.2 | Hiện danh sách học sinh thuộc buổi theo thời gian tham gia; buổi chưa lưu có trạng thái “Chưa điểm danh”, không mặc định có mặt |
| FR-04.3 | Hai lựa chọn lưu được là Có mặt (`PRESENT`) và Vắng mặt (`ABSENT`); thiếu lựa chọn ở dòng có thể sửa thì không cho lưu |
| FR-04.4 | Lưu toàn bộ các dòng có thể sửa trong một transaction; một học sinh chỉ có một attendance trong cùng buổi |
| FR-04.5 | Sửa buổi cũ được khi kỳ tương ứng còn mở; sau lưu, học phí tự cập nhật mà không cần nút tính lại |
| FR-04.6 | Dòng có kỳ đã chốt hiện khóa và không thể đổi; các dòng khác trong cùng buổi vẫn sửa được |
| FR-04.7 | Nếu một thay đổi làm tổng học phí mới nhỏ hơn tiền đã thu, từ chối toàn bộ lần lưu và giữ nguyên dữ liệu cũ |

**Trạng thái buổi trên UI, tính từ dữ liệu:**

| Điều kiện | Nhãn |
| --- | --- |
| `cancelledAt` có giá trị | Đã hủy |
| Chưa đến giờ | Sắp diễn ra |
| Đã đến giờ, có học sinh thuộc buổi chưa có attendance | Cần điểm danh |
| Đã đến giờ, mọi học sinh thuộc buổi đã có attendance | Đã điểm danh |
| Không có học sinh thuộc buổi | Chưa có học sinh — không phát sinh học phí |

Không cần lưu một cờ “đã điểm danh” độc lập có thể lệch với danh sách. “Chưa điểm danh” là chưa có dòng Attendance, không phải một giá trị được tính phí.

**Các bước làm:**

1. Viết truy vấn roster theo `joinedAt/leftAt` và khôi phục lựa chọn đã lưu.
2. Làm màn hình danh sách với hai lựa chọn mỗi dòng và nút Lưu.
3. Viết `saveAttendance`: xác thực chủ sở hữu → kiểm tra buổi/roster → đọc lại khóa → tính tổng dự kiến → kiểm tra tiền đã thu → upsert attendance.
4. Chỉ cập nhật các dòng được phép sửa. Nếu request thực sự đổi một dòng đã khóa, trả lỗi thay vì âm thầm bỏ qua.
5. Quan sát kết quả bằng Flow để danh sách học phí và Trang chủ cập nhật.

**Hoàn thành khi:** Lưu điểm danh làm đổi đúng tiền; sửa người B được trong buổi có người A đã khóa; lời gọi service trực tiếp vẫn không đổi được A. Test T-11–T-14, T-19.

### 8.6. M5 — Học phí, thanh toán và chốt kỳ

**Đầu vào:** M4 và các quan hệ tham gia lớp.  
**Đầu ra:** Đối chiếu tiền đúng và bảo vệ được kỳ đã chốt.

#### 8.6.1. Kỳ và công thức

Một kỳ duy nhất được xác định bằng **tài khoản + Enrollment (học sinh/lớp) + tháng `YYYY-MM`**. Tháng lấy từ ngày bắt đầu của buổi theo múi giờ nghiệp vụ, không lấy ngày lưu điểm danh hoặc ngày nhận tiền.

```text
Buổi tính tiền    = Session không hủy có Attendance PRESENT của kỳ.
Giá của một buổi  = giá của lớp tại mốc gần nhất sao cho effectiveFrom <= Session.startAt.
Tổng học phí      = tổng giá của từng buổi tính tiền.
Đã thanh toán    = tổng Payment của đúng kỳ.
Còn thiếu        = tổng học phí − đã thanh toán.
```

Kỳ chưa chốt hiển thị “Tạm tính theo điểm danh đã lưu”. Buổi chưa điểm danh không tính tiền nhưng phải hiển thị số buổi còn thiếu điểm danh để không hiểu nhầm công nợ là số cuối cùng.

Ngày ghi điểm danh, ngày sinh lịch và ngày thu tiền không quyết định giá buổi. `startAt` đúng bằng mốc đổi dùng giá mới. Mỗi lớp bắt đầu có giá hợp lệ từ `createdAt`. Nếu truy vấn một buổi phải tính tiền nhưng thiếu mốc giá có hiệu lực, trả lỗi dữ liệu và dừng thao tác tài chính liên quan.

| Mã | Yêu cầu |
| --- | --- |
| FR-05.1 | Danh sách học phí lọc theo lớp và tháng, gồm tên học sinh, số buổi có mặt, tổng học phí, đã thanh toán, còn thiếu, trạng thái |
| FR-05.2 | Kỳ chưa chốt tính từ attendance hiện có và đơn giá có hiệu lực lúc mỗi buổi bắt đầu. Tổng và số buổi được tính từ dữ liệu, chỉ xem trên giao diện |
| FR-05.3 | Hiện cả học sinh đã ngừng học nếu tháng có buổi thuộc thời gian tham gia hoặc có kỳ/khoản thu đã lưu |
| FR-05.4 | Ghi nhận nhiều Payment cho cùng kỳ; mỗi khoản có số tiền nguyên > 0, thời điểm ghi nhận tự động, ghi chú tùy chọn |
| FR-05.5 | Từ chối khoản thu vượt số còn thiếu, kỳ đã chốt, hoặc request không thuộc tài khoản; lưu lặp cùng mã thao tác không tạo khoản thu thứ hai |
| FR-05.6 | Thu đủ chỉ đổi trạng thái tiền thành “Đã thu đủ”, chưa tự chốt |
| FR-05.7 | Chốt chỉ khi đủ toàn bộ điều kiện dưới đây và sau hộp thoại xác nhận; kiểm tra lại trong transaction ngay khi ghi |
| FR-05.8 | Khi chốt, lưu snapshot tổng tiền, số buổi, số buổi theo từng mức giá, đã thu và thời điểm chốt. Từ chối mọi thay đổi ảnh hưởng kết quả kỳ đó |
| FR-05.9 | Khóa theo đúng học sinh/lớp/tháng; không khóa cả buổi, cả lớp hoặc toàn bộ tài khoản |

#### 8.6.2. Điều kiện chốt

Tất cả phải đúng:

1. Tháng đã kết thúc theo múi giờ nghiệp vụ; ví dụ tháng 11 chốt được từ 00:00 ngày 01/12.
2. Đã tạo đủ các tuần liên quan trước khi tính; không bỏ qua tháng cũ chỉ vì app từng không được mở.
3. Có ít nhất một buổi không hủy thuộc thời gian tham gia trong tháng. Không cần tạo/chốt kỳ rỗng hoàn toàn.
4. Mọi buổi liên quan đã có attendance của học sinh này. Một học sinh khác thiếu điểm danh không ngăn chốt học sinh này.
5. `đã thanh toán == tổng học phí`; cho phép tổng 0 khi tất cả buổi đều vắng và không có khoản thu.
6. Kỳ chưa chốt và thuộc tài khoản hiện tại.

Hộp thoại: “Chốt học phí [học sinh] — [lớp] — [tháng]? Tổng [x]đ, đã thu [x]đ. Sau khi chốt, không thể sửa điểm danh hoặc khoản thu của kỳ này trong bản demo.”

Nếu thiếu điều kiện, hiển thị lý do cụ thể: “Tháng này chưa kết thúc”, “Còn 2 buổi chưa điểm danh” hoặc “Còn thiếu 100.000đ”. Không tự chuyển buổi chưa điểm danh thành vắng.

#### 8.6.3. Trạng thái

| Thuộc tính | Giá trị | Ý nghĩa |
| --- | --- | --- |
| `Invoice.status` | `OPEN` | Điểm danh có thể sửa theo các ràng buộc tiền |
| `Invoice.status` | `LOCKED` | Snapshot cố định; không có mở khóa trong MVP |
| Trạng thái tiền, tính khi hiển thị | Chưa thanh toán | `total > 0`, `paid = 0` |
| Trạng thái tiền, tính khi hiển thị | Thanh toán một phần | `0 < paid < total` |
| Trạng thái tiền, tính khi hiển thị | Đã thu đủ | `total > 0`, `paid = total` |
| Trạng thái tiền, tính khi hiển thị | Không phát sinh | `total = 0`, `paid = 0`; vẫn phân biệt đủ/chưa đủ điểm danh |

Không lưu riêng trạng thái tiền nếu có thể tính từ tổng để tránh lệch dữ liệu.

#### 8.6.4. Các đường phải bảo vệ khóa

| Thao tác | Xử lý |
| --- | --- |
| Đổi attendance của người đã chốt | Từ chối ở service và UI |
| Thêm attendance mới cho kỳ đã chốt | Từ chối, kể cả chưa có dòng trước đó |
| Thêm Payment vào kỳ đã chốt | Từ chối |
| Sửa/xóa Payment | Không cung cấp trong MVP |
| Đổi ngày buổi sang tháng khác hoặc hủy buổi đã diễn ra | Từ chối theo quy tắc lịch |
| Đổi đơn giá lớp | Thêm mốc hợp lệ cho buổi bắt đầu từ thời điểm đổi. Chặn mốc có thể áp giá mới vào buổi cùng lớp đã có điểm danh. Giữ nguyên số tiền đã thu và snapshot |
| Đổi khoảng tham gia về quá khứ | Không cung cấp |
| Ngừng học/ngừng lớp hôm nay | Chỉ ảnh hưởng tương lai, giữ lịch sử và kỳ cũ |
| Đổi tên/số điện thoại | Cho phép; không thay đổi con số tài chính đã chốt |
| Đổi attendance người khác hoặc tháng khác | Cho phép nếu kỳ tương ứng còn mở và hợp lệ |

**Các bước làm:**

1. Viết một hàm/truy vấn tổng hợp dùng chung cho danh sách, chi tiết, Trang chủ và SMS.
2. Tạo Invoice header duy nhất khi cần; kỳ OPEN đọc tổng động, kỳ LOCKED đọc snapshot. Không duy trì nhiều bản sao tổng tiền cho kỳ mở.
3. Làm chi tiết kỳ gồm danh sách buổi với đơn giá áp dụng, lịch sử thu, tổng/đã thu/còn thiếu và nhãn khóa. Đối với kỳ đã chốt, hiển thị tổng và số buổi theo từng mức giá từ snapshot.
4. Viết `recordPayment` có mã thao tác UUID ổn định trong một lần submit; kiểm tra và insert trong cùng transaction.
5. Viết `closeInvoice` kiểm tra toàn bộ điều kiện và ghi snapshot trong cùng transaction.
6. Thử gọi service trực tiếp để chứng minh khóa không chỉ là vô hiệu hóa nút trên UI.

**Hoàn thành khi:** Vượt qua các ví dụ tiền tại mục 15.2, thanh toán nhiều lần, chống thu dư/lưu hai lần và khóa đúng phạm vi. Test T-12–T-20 và phần tính/chốt kỳ của T-27.

### 8.7. M6 — Trang chủ, nhắc lịch và SMS

**Đầu vào:** M1–M5.  
**Đầu ra:** Gia sư có điểm vào luồng chính và mở thông báo học phí cho phụ huynh.

| Mã | Yêu cầu |
| --- | --- |
| FR-06.1 | Trang chủ hiện lịch hôm nay, các buổi đã đến giờ còn thiếu điểm danh, danh sách lớp đang hoạt động và tổng quan học phí tháng đang chọn |
| FR-06.2 | Tổng quan tháng dùng `đã thu = SUM(paid)` và `còn phải thu = SUM(total − paid)` của các kỳ thuộc tháng đó, gồm cả lớp/học sinh đã ngừng |
| FR-06.3 | “Đã thu” trên tổng quan là tiền phân bổ cho kỳ học phí đang xem, không phải tiền mặt thực nhận trong tháng; UI ghi rõ “Học phí tháng …” |
| FR-06.4 | Mỗi tuần một lần, nhắc kiểm tra lịch; mỗi buổi một nhắc mở điểm danh tại/sau giờ bắt đầu; không gửi lặp khi mở app nhiều lần |
| FR-06.5 | Từ chối quyền thông báo hoặc job chạy trễ không làm hỏng lịch/điểm danh; Trang chủ vẫn hiển thị công việc cần làm |
| FR-06.6 | Từ chi tiết kỳ, Gửi thông báo mở ứng dụng SMS bằng số phụ huynh và nội dung theo đúng kỳ hiện tại |
| FR-06.7 | Không có số phụ huynh thì đề nghị cập nhật hồ sơ; không tự thay bằng số học sinh; không có app SMS thì báo lỗi rõ ràng |
| FR-06.8 | Mở SMS không tạo Payment, không chốt kỳ, không ghi “Đã gửi”; MVP không biết người dùng có thực sự gửi hay không |

**Nhắc lịch đủ dùng cho demo:**

- WorkManager bảo trì lịch một lần mỗi ngày và kiểm tra tuần hiện tại; khi app mở cũng kiểm tra ngay. Dùng khóa `ownerId + weekStart` trong DataStore để không nhắc tuần trùng.
- Mỗi Session sắp tới có unique one-time work theo `ownerId + sessionId`, với initial delay đến giờ bắt đầu. Không đặt yêu cầu kết nối mạng.
- Worker đọc lại phiên, chủ sở hữu, Session và trạng thái lớp trước khi hiển thị. Buổi hủy/đổi giờ, đã điểm danh hoặc phiên không khớp thì không dùng dữ liệu cũ để thông báo.
- Sửa/hủy lịch phải thay/hủy work tương ứng. Đăng nhập lại đối soát các job theo lịch hiện tại; đăng xuất hủy job và notification của phiên.
- Nhắc buổi chỉ hiển thị nếu chưa điểm danh và worker chạy trong vòng 60 phút sau giờ bắt đầu; muộn hơn chuyển sang danh sách Cần điểm danh, không phát một loạt nhắc cũ.
- Nội dung thông báo chỉ cần tên lớp và lời nhắc; không đưa số điện thoại/học phí của học sinh ra màn hình khóa.
- Android 13+ yêu cầu quyền `POST_NOTIFICATIONS` cho thông báo thông thường [S2]. Xin quyền khi người dùng bắt đầu dùng nhắc lịch, có thể tiếp tục app nếu bị từ chối.
- WorkManager có thể chạy trễ do tối ưu hệ thống; không dùng yêu cầu “đúng phút tuyệt đối” làm tiêu chí nghiệm thu [S1]. Debug có công cụ kích hoạt worker để test phần xử lý, và vẫn test riêng việc lập lịch thật.

**Mẫu SMS:**

```text
TutorTrack - Thông báo học phí
Học sinh: Nguyễn An
Lớp: Toán 8
Tháng: 11/2026
Tổng học phí: 300.000đ
Đã thanh toán: 100.000đ
Còn thiếu: 200.000đ
Nhờ phụ huynh kiểm tra. Xin cảm ơn!
```

Kỳ chưa chốt thêm dòng “Tạm tính theo điểm danh đã lưu”. Kỳ đã chốt dùng số snapshot. Mẫu chứa trường thông tin giống nhau ở hai trạng thái.

Dùng `Intent.ACTION_SENDTO`, URI `smsto:` và extra `sms_body`; URI phải được tạo đúng để giữ số điện thoại, không nối dữ liệu nhập tùy tiện. Bắt trường hợp không có Activity xử lý. Đây là mở trình soạn, không dùng API gửi SMS trực tiếp [S3]. Không xin quyền `SEND_SMS` hoặc `READ_SMS`.

**Hoàn thành khi:** Các số tổng khớp chi tiết, thông báo không lẫn tài khoản, SMS đúng số/đúng kỳ và không tự gửi. Test T-21–T-22, T-25–T-26.

## 9. Yêu cầu phi chức năng

| Mã | Yêu cầu và cách kiểm tra |
| --- | --- |
| NFR-01 | Offline: bật chế độ máy bay vẫn thực hiện đăng nhập cục bộ, CRUD, lịch, điểm danh, thanh toán và chốt; việc thực sự gửi SMS phụ thuộc điện thoại/nhà mạng |
| NFR-02 | Bền dữ liệu: đóng tiến trình và mở lại sau khi UI báo thành công không mất dữ liệu; khi transaction thất bại không lưu một phần |
| NFR-03 | Đúng tiền: dùng `Long`, không `Float/Double`; nhập chỉ nhận số nguyên hợp lệ và kiểm tra vượt giới hạn kiểu số |
| NFR-04 | Mục tiêu demo: 10 lớp, 100 học sinh, 2.000 buổi; màn danh sách và thao tác lưu thông thường phản hồi khoảng ≤ 2 giây trên thiết bị demo đã chọn, không ANR; băm mật khẩu đo riêng với loading |
| NFR-05 | UI tiếng Việt, định dạng `dd/MM/yyyy`, `HH:mm`, `MM/yyyy`, tiền có phân cách hàng nghìn và hậu tố đ; trạng thái khóa/lỗi có chữ, không chỉ có màu |
| NFR-06 | Nút Lưu/Thanh toán/Chốt chống bấm liên tiếp; lỗi giữ dữ liệu form để người dùng sửa/thử lại |
| NFR-07 | Schema v1 và dữ liệu demo ổn định trước buổi trình diễn; không dùng destructive migration trên database cần giữ |
| NFR-08 | Không có thông tin học sinh thật trong dữ liệu mẫu; không log mật khẩu hoặc số điện thoại đầy đủ |

Các mốc hiệu năng là mục tiêu kiểm thử cho bộ dữ liệu và thiết bị demo, không phải cam kết cho mọi thiết bị Android.

## 10. Giao diện và hợp đồng giữa các thành phần

### 10.1. Màn hình tối thiểu

Điều hướng chính: **Trang chủ | Lớp học | Lịch học | Tài khoản**. Học phí nằm trong chi tiết lớp; tổng quan trên Trang chủ dẫn tới danh sách kỳ tương ứng. Không cần thêm màn thống kê riêng.

| Mã màn | Nội dung / thao tác |
| --- | --- |
| UI-01 Login/Register | Form đăng nhập/đăng ký, hiện lỗi từng trường, loading khi băm/xác thực |
| UI-02 Trang chủ | Lịch hôm nay, cần điểm danh, lớp hoạt động, tổng quan học phí tháng và banner kiểm tra lịch tuần |
| UI-03 Danh sách lớp | Danh sách/bộ lọc hoạt động, nút tạo lớp; empty state có nút tạo |
| UI-04 Form lớp | Tên/môn/đơn giá/mô tả + danh sách khung thứ/giờ; ít nhất một khung trước khi lưu |
| UI-05 Chi tiết lớp | Ba tab Học sinh, Lịch và Học phí. Hiện giá đang áp dụng và thao tác Đổi đơn giá ở lớp hoạt động, hoặc nhãn ngừng hoạt động và giá chỉ xem ở lớp đã ngừng |
| UI-06 Hồ sơ / Thêm học sinh | Form hồ sơ; chọn tạo mới/chọn có sẵn; xác nhận Ngừng học ở lớp này |
| UI-07 Lịch tuần | Nút tuần trước/tuần sau, lọc lớp, nhóm buổi theo ngày; dùng danh sách, không làm lịch lưới kéo thả |
| UI-08 Điểm danh | Ngày/giờ/lớp, các dòng có mặt/vắng, nhãn khóa, nút Lưu và số dòng còn thiếu |
| UI-09 Học phí tháng | Chọn tháng, danh sách học sinh và 3 con số tổng/đã thu/còn thiếu |
| UI-10 Chi tiết kỳ | Số buổi, danh sách buổi kèm đơn giá áp dụng, lịch sử thu, tổng tiền, Ghi nhận thanh toán, Chốt, Gửi thông báo. Kỳ đã chốt hiển thị số buổi theo từng mức giá từ snapshot |
| UI-11 Tài khoản | Tên gia sư, tên đăng nhập, giải thích dữ liệu cục bộ và Đăng xuất |

Form thanh toán và xác nhận chốt dùng Dialog/BottomSheet, không bắt buộc màn hình riêng. Form thông thường hỏi bỏ thay đổi khi Back nếu người dùng đã nhập mà chưa lưu.

### 10.2. Kiểm tra dữ liệu nhập

| Trường | Quy tắc tối thiểu |
| --- | --- |
| Tên gia sư/lớp/học sinh, môn | Trim; không rỗng; giới hạn hợp lý trên form, đề xuất tối đa 100 ký tự |
| Đơn giá / khoản thu | Số nguyên dương; không nhận dấu âm, phần thập phân hoặc giá trị vượt `Long`; khoản thu không vượt còn thiếu |
| Ngày sinh | Tùy chọn, không sau ngày hiện tại |
| Điện thoại | Tùy chọn; chấp nhận `+`, chữ số và dấu cách/dấu phân cách thông dụng; chuẩn hóa trước khi mở SMS; không ép duy nhất một đầu số |
| Khung giờ | Cùng ngày, bắt đầu < kết thúc; không trùng/chồng trong một lớp |
| Ghi chú/mô tả | Tùy chọn; đề xuất tối đa 1.000 ký tự |

### 10.3. Hợp đồng nội bộ cần có

Không có HTTP API. Các thao tác dưới đây là hàm nội bộ, tên có thể thay đổi khi triển khai:

| Thao tác | Trách nhiệm bắt buộc |
| --- | --- |
| `register / login / logout` | Xác thực cục bộ và cập nhật phiên |
| `createClassWithSchedule / changeClassFee` | Tạo lớp, khung mẫu và mốc giá đầu trong một transaction. Đổi giá chỉ thêm mốc sau khi kiểm phiên, owner, trạng thái lớp, giá hợp lệ và thời điểm so với lịch đã điểm danh |
| `addStudentToClass / stopEnrollment` | Kiểm tra owner, trùng quan hệ và thời điểm hiệu lực |
| `ensureWeeks / updateWeekSchedule / updateSession` | Sinh không trùng; bảo toàn quá khứ; áp dụng đúng phạm vi |
| `getSessionRoster / saveAttendance` | Roster theo thời gian; khóa và kiểm tra tổng sau sửa |
| `getMonthlyFees / getInvoiceSummary` | Một nguồn tính tiền thống nhất cho UI/Trang chủ/SMS |
| `recordPayment / closeInvoice` | Đọc lại trạng thái và kiểm tra điều kiện trong transaction |
| `composeTuitionSms` | Chỉ tạo người nhận/nội dung; UI mở ứng dụng SMS |

ID tài khoản phải lấy từ session đáng tin cậy, không tin `ownerId` do form truyền vào. DB/DAO nằm sau repository/service; Composable không gọi trực tiếp DAO để sửa attendance hoặc payment.

## 11. Mô hình dữ liệu và trạng thái

### 11.1. Entities Room đề xuất

Mô hình này lưu lịch sử đơn giá bằng `ClassFeeRate` và giữ một mẫu lịch hiện hành cho mỗi lớp.

| Entity | Trường chính | Ràng buộc / ghi chú |
| --- | --- | --- |
| `User` | `id`, `displayName`, `usernameNormalized`, `passwordHash`, `passwordSalt`, `hashAlgorithm`, `hashIterations`, `createdAt` | Username unique trên thiết bị; không có plaintext password |
| `TutorClass` | `id`, `ownerId`, `name`, `subject`, `description?`, `createdAt`, `archivedAt?` | Owner → User; đơn giá đọc từ lịch sử của lớp |
| `ClassFeeRate` | `id`, `ownerId`, `classId`, `effectiveFrom`, `feePerSession` | Unique `(ownerId, classId, effectiveFrom)`. Giá đầu có `effectiveFrom = createdAt` của lớp. Chỉ thêm mốc mới, các mốc cũ là dữ liệu lịch sử |
| `Student` | `id`, `ownerId`, `fullName`, `birthDate?`, `phone?`, `parentName?`, `parentPhone?`, `note?`, `createdAt` | Một hồ sơ được dùng ở nhiều lớp cùng owner |
| `Enrollment` | `id`, `ownerId`, `classId`, `studentId`, `joinedAt`, `leftAt?` | Unique `(ownerId, classId, studentId)`; không hard delete |
| `ScheduleSlot` | `id`, `ownerId`, `classId`, `dayOfWeek`, `startMinute`, `endMinute` | Mẫu tuần hiện tại; thứ 1–7, phút 0–1439; kiểm tra giao nhau ở service |
| `ClassWeek` | `id`, `ownerId`, `classId`, `weekStartDate`, `createdAt` | Unique `(ownerId, classId, weekStartDate)`; marker ngăn sinh lại lịch đã sửa/hủy |
| `Session` | `id`, `ownerId`, `classId`, `classWeekId`, `startAt`, `endAt`, `cancelledAt?` | Ngày/tháng tính theo múi giờ nghiệp vụ; giữ Session đã hủy |
| `Attendance` | `id`, `ownerId`, `sessionId`, `enrollmentId`, `status`, `updatedAt` | Unique `(ownerId, sessionId, enrollmentId)`; chỉ PRESENT/ABSENT |
| `Invoice` | `id`, `ownerId`, `enrollmentId`, `yearMonth`, `status`, `lockedPresentCount?`, `lockedRateBreakdown?`, `lockedTotal?`, `lockedPaid?`, `lockedAt?` | Unique `(ownerId, enrollmentId, yearMonth)`. Snapshot chỉ có khi LOCKED. `lockedRateBreakdown` lưu danh sách cặp đơn giá `Long` và số buổi ở giá đó, danh sách rỗng khi không có buổi tính tiền |
| `Payment` | `id`, `ownerId`, `invoiceId`, `amount`, `recordedAt`, `note?` | `id` là UUID dùng chống submit lặp; amount > 0; không sửa/xóa |

`ownerId` được lưu lặp có chủ đích để truy vấn/kiểm tra dễ và rõ. Service phải bảo đảm các bản ghi liên kết có cùng owner, Session cùng lớp với Enrollment, Payment cùng owner với Invoice. Chỉ thêm cột owner không tự tạo ra cách ly dữ liệu.

### 11.2. Quan hệ

| Quan hệ | Ý nghĩa |
| --- | --- |
| User 1–n TutorClass / Student | Mọi dữ liệu thuộc một tài khoản |
| Student n–n TutorClass qua Enrollment | Học sinh nhiều lớp, trạng thái ngừng học theo từng lớp |
| TutorClass 1–n ScheduleSlot / ClassWeek / Session / ClassFeeRate | Mẫu, buổi cụ thể và lịch sử giá tách biệt |
| Session n–n Enrollment qua Attendance | Một lần điểm danh mỗi học sinh trong một buổi |
| Enrollment 1–n Invoice | Một kỳ cho mỗi tháng |
| Invoice 1–n Payment | Nhiều lần thanh toán cho cùng kỳ |

Dùng foreign keys để ngăn bản ghi mồ côi; không cascade delete lịch sử học sinh/lớp. Index theo owner, classId, session startAt, enrollmentId và các khóa unique nêu trên.

### 11.3. Quy ước lưu dữ liệu

- ID có thể dùng UUID thống nhất để thuận tiện chống ghi trùng và tạo dữ liệu mẫu.
- Thời điểm lưu epoch milliseconds; chuyển sang ngày/tuần/tháng bằng `APP_ZONE`. Lịch mẫu lưu thứ và phút trong ngày.
- Ngày sinh và ngày thứ Hai của tuần dùng dạng ngày chuẩn nhất quán qua Room converter.
- `Invoice.yearMonth` dạng `YYYY-MM`, có số 0 ở đầu tháng.
- `archivedAt`, `leftAt`, `cancelledAt` được dùng thay xóa cứng.
- Trạng thái kỳ chỉ chuyển `OPEN → LOCKED`; lần chốt lặp trả trạng thái đã chốt, không ghi snapshot lần hai.
- Tổng OPEN được tính từ dữ liệu gốc; tổng LOCKED được lấy từ snapshot. Các thao tác ghi bị chặn để nguồn gốc không mâu thuẫn với snapshot.
- `ClassFeeRate.effectiveFrom` lưu epoch milliseconds. Tổng từ các nhóm giá của snapshot bằng `lockedTotal`. Ghi snapshot và mọi trường liên quan trong cùng transaction, giữ các số tiền ở dạng số nguyên `Long` khi lưu và đọc lại.
- Session và các khoảng tham gia giữ nguyên sau khi trở thành lịch sử. Sửa tên hồ sơ không nhằm tái tạo tên pháp lý tại thời điểm thu; MVP chỉ cam kết cố định con số và quan hệ tài chính.

## 12. Quyền, riêng tư và bảo mật

### 12.1. Mật khẩu

Đề xuất dùng PBKDF2-HMAC-SHA256 qua API hệ thống Android để không thêm thư viện mật mã bên ngoài. Cấu hình: salt ngẫu nhiên riêng ít nhất 16 byte bằng `SecureRandom`, derived key 32 byte, 600.000 vòng lặp; lưu thuật toán/salt/số vòng cùng hash. OWASP có hướng dẫn thông số PBKDF2-HMAC-SHA256 này [S4]; lựa chọn PBKDF2 ở đây là quyết định triển khai cho demo, không khẳng định nó là lựa chọn ưu tiên duy nhất của OWASP.

Xác thực bằng cùng thuật toán và so sánh kết quả bằng hàm so sánh phù hợp như `MessageDigest.isEqual`. Không tự xây thuật toán hash, không dùng SHA-256 đơn thuần, không lưu mật khẩu trong DataStore hoặc log. Băm chạy ngoài main thread, nút có loading và ngăn submit lặp.

### 12.2. Cách ly tài khoản

- Tất cả đọc/ghi/list/tổng hợp/worker đều có điều kiện owner.
- Khi đổi tài khoản phải hủy collector/cache dữ liệu của phiên cũ; không giữ ViewModel nghiệp vụ trong back stack chung.
- Notification và tác vụ nền phải kiểm tra phiên hiện tại trước khi truy cập hoặc hiển thị.
- Kiểm tra cả truy cập bằng ID hợp lệ của người khác, không chỉ kiểm tra danh sách rỗng.

Đây là cách ly trong logic ứng dụng trên một thiết bị. MVP không cam kết bảo vệ khỏi thiết bị root, chỉnh trực tiếp database hoặc công cụ phát triển có quyền truy cập bộ nhớ ứng dụng.

### 12.3. Quyền hệ thống và dữ liệu

- Chỉ xin quyền thông báo khi cần; không xin quyền đọc danh bạ, gọi điện, đọc hoặc gửi SMS.
- Chỉ mở trình soạn SMS; gia sư quyết định gửi. Mọi thông tin gửi ra phải có trong màn hình chi tiết để kiểm tra trước.
- Không thêm analytics, API mạng hoặc đồng bộ ngầm.
- Dữ liệu lưu trong vùng riêng ứng dụng. Bản demo không bật sao lưu đám mây; kiểm tra cấu hình backup phù hợp target SDK.
- Dữ liệu mẫu phải giả lập; gỡ app/xóa dữ liệu có thể làm mất tài khoản và dữ liệu, thông tin này hiển thị tại Tài khoản.

## 13. Tình huống biên và xử lý lỗi

| Tình huống | Hành vi bắt buộc |
| --- | --- |
| Lớp chưa có học sinh | Vẫn xem lịch; không tạo tiền hoặc attendance rỗng; gợi ý thêm học sinh |
| Có học sinh trùng tên | Cho phép hồ sơ riêng; hiển thị thêm thông tin để chọn đúng; ngăn trùng theo ID |
| Ngừng học sau một buổi nhưng trước buổi tiếp theo | Buổi cũ vẫn có học sinh; buổi tiếp theo không có |
| Học sinh ngừng lớp A nhưng còn lớp B | Lớp B không thay đổi |
| Lớp ngừng nhưng còn nợ | Xem và thu/chốt kỳ cũ qua bộ lọc lớp ngừng; không mất công nợ trên Trang chủ |
| Tuần nằm giữa hai tháng | Mỗi buổi thuộc tháng theo ngày bắt đầu, không theo ngày thứ Hai của tuần |
| Đổi giá giữa tháng hoặc điểm danh bù sau khi đổi | Buổi trước mốc dùng giá cũ, buổi tại/sau mốc dùng giá mới. Kỳ mở cộng các mức giá tương ứng, giữ khoản đã thu và giá trong kỳ đã chốt |
| Đồng hồ máy lùi về trước hoặc đúng giờ bắt đầu của buổi cùng lớp đã có điểm danh | Từ chối lưu giá mới dù mốc đề xuất vẫn sau mốc giá cuối. Báo kiểm tra ngày giờ và giữ mốc giá, điểm danh, khoản thu và kỳ đã chốt |
| Sửa lịch sau giờ bắt đầu dù chưa điểm danh | Không cho sửa lịch; cho điểm danh bù |
| Hủy hết buổi tương lai trong tuần | Tuần vẫn có marker; mở lại app không sinh lại buổi đã hủy |
| Không mở app nhiều tuần | Tạo bù bằng mẫu cuối cùng đã lưu trước khi cho đổi mẫu; những tuần có marker giữ nguyên |
| Còn buổi chưa điểm danh nhưng tiền tạm tính bằng số đã thu | Chưa chốt được; hiển thị số buổi còn thiếu điểm danh |
| Đã thu 200.000đ, sửa attendance làm tổng còn 100.000đ | Từ chối toàn bộ lần lưu, giải thích không hỗ trợ tiền dư/hoàn tiền |
| Hai lần thu gửi gần như đồng thời | Transaction thứ sau đọc lại số còn thiếu; không vượt tổng |
| A đã khóa trong buổi có B còn mở | A chỉ xem; B vẫn đổi/lưu được |
| Tổng 0 do tất cả vắng | Không cho thêm Payment; chốt được nếu tháng kết thúc và không thiếu attendance |
| Sai số điện thoại hoặc không có SMS app | Giữ dữ liệu học phí, báo để sửa hồ sơ hoặc cài/chọn app phù hợp; không crash |
| Từ chối notification hoặc app bị force-stop | Không hứa thông báo chạy; khi mở lại, đối soát lịch/job và hiển thị Cần điểm danh |
| Ghi DB lỗi hoặc app bị đóng giữa transaction | Không hiện thành công; không có trạng thái nửa lưu/nửa tính tiền |

## 14. Rủi ro và cách kiểm soát phạm vi

| Rủi ro | Mức | Cách xử lý trong tuần |
| --- | --- | --- |
| Lịch lặp, sửa theo phạm vi và giữ quá khứ tốn thời gian | Cao | Chỉ dùng mẫu hiện tại + Session + ClassWeek; không kéo thả, không sửa quá khứ, không phiên bản mẫu |
| Khóa kỳ chỉ ở UI, còn service cho sửa | Cao | Một nơi xử lý ghi; kiểm tra khóa trong transaction; test lời gọi trực tiếp |
| Đổi giá giữa kỳ làm tính lại buổi đã dạy | Cao | Tra mốc đơn giá theo giờ bắt đầu buổi, kiểm mốc bằng clock và lưu phân nhóm theo giá khi chốt |
| Thu tiền trước khi giảm attendance sinh tiền dư | Cao | Không thu dư; từ chối giảm tổng dưới số đã thu |
| Chốt khi vẫn có buổi chưa phát sinh | Cao | Chốt tháng đã kết thúc và hoàn tất attendance; dữ liệu tháng trước phục vụ demo |
| Thông báo không đến đúng phút | Trung bình | WorkManager + danh sách trong app; tách test worker và test lập lịch; không hứa exact alarm |
| Chưa quen stack hoặc ít hơn 6 giờ/ngày | Cao | Dùng giao diện Material 3 mặc định, một Gradle module và manual DI; không dành ngày cuối thêm tính năng |
| Mất dữ liệu demo do đổi schema sát giờ | Trung bình | Chốt schema sớm, giữ APK ổn định và bộ seed tái tạo; không cập nhật thư viện giữa tuần nếu không cần |

**Cắt khi chậm tiến độ:** Bỏ P1, animation, tìm kiếm nâng cao, màn thống kê riêng và tùy biến UI trước. Có thể gộp form thành dialog, dùng danh sách đơn giản và ít component riêng. Không cắt công thức tiền, tách tài khoản, điểm danh, thanh toán nhiều lần, khóa kỳ hoặc mở SMS mà vẫn gọi là đạt toàn bộ MVP.

P1 duy nhất nên cân nhắc khi còn giờ: nút chọn nhanh tất cả có mặt và lọc/tìm kiếm đẹp hơn. Không làm trước P0.

## 15. Tiêu chí nghiệm thu và bộ kiểm thử

### 15.1. Checklist có thể dùng làm test plan

Ký hiệu: **U** unit test logic thuần; **I** integration test Room/service; **M** kiểm tra thủ công trên máy demo. Cột loại là cách kiểm tra đề xuất, không yêu cầu tự động hóa toàn bộ UI.

| Test / AC | FR liên quan | Bước / dữ liệu kiểm tra | Kết quả phải đạt | Loại |
| --- | --- | --- | --- | --- |
| T-01 | 00.3, 01.1–01.7 | Đăng ký A/B; tạo dữ liệu A; đăng xuất và đăng nhập B | B không thấy dữ liệu A; Back không mở màn A | I + M |
| T-02 | 00.2, 00.4, 00.5 | Lưu dữ liệu rồi đóng tiến trình/mở lại; gây lỗi trong transaction | Dữ liệu đã commit còn; transaction lỗi không lưu một phần | I + M |
| T-03 | 01.2–01.5 | Username khác hoa/thường; sai mật khẩu; cùng mật khẩu ở hai tài khoản | Không tạo username trùng; sai login bị từ chối; salt/hash hai tài khoản khác nhau | U + I |
| T-04 | 02.4–02.6 | Tạo An ở lớp A; chọn An thêm lớp B; thêm lại A | Chỉ một hồ sơ; hai Enrollment; thêm trùng A bị từ chối | I + M |
| T-05 | 02.7, 04.2 | Có buổi trước/sau thời điểm ngừng học và tại đúng joinedAt/leftAt | Giữ buổi cũ; nhận khi startAt = joinedAt; loại khi startAt = leftAt hoặc sau đó | U + I |
| T-06 | 02.7 | Ngừng An ở A, xem B | An vẫn đang học và có mặt trong roster B nếu đủ điều kiện thời gian | I + M |
| T-07 | 03.1–03.3 | Mẫu 2 buổi/tuần; gọi ensureWeeks 3 lần | Không sinh trùng; khung chồng nhau bị từ chối | U + I |
| T-08 | 03.4–03.6 | Đổi lịch chỉ tuần này rồi kiểm tra tuần sau. Thử đổi mẫu chung khi đang xem tuần cũ hoặc tuần tương lai | Tuần hiện tại đổi phần tương lai, mẫu và tuần sau giữ nguyên. Từ chối đổi mẫu chung từ tuần khác | I + M |
| T-09 | 03.4–03.8 | Đổi lịch từ tuần này; có một buổi quá khứ và một buổi chỉnh riêng tương lai | Quá khứ giữ nguyên; phần tương lai theo phạm vi mới; các tuần chưa sinh dùng mẫu mới | I + M |
| T-10 | 03.3, 03.7 | Hủy buổi, mở lại; giả lập không mở app 3 tuần | Buổi hủy không tái sinh; tạo bù không trùng/không mất các tuần đã sửa | I |
| T-11 | 04.1–04.4 | Mở buổi tương lai; mở buổi đến giờ và chưa chọn đủ trạng thái | Tương lai không lưu; chưa chọn đủ không lưu; không mặc định có mặt | I + M |
| T-12 | 04.5, 05.1–05.3 | Ví dụ 4 buổi ở mục 15.2; thêm buổi 31/01 và 01/02 được điểm danh bù trong tháng 02 | Tiền đúng; absent/chưa điểm danh không tính; buổi 31/01 vẫn thuộc tháng 01, buổi 01/02 thuộc tháng 02 | U + I |
| T-13 | 04.5, 05.2 | Khi paid=0, đổi PRESENT ↔ ABSENT ở kỳ mở | Tổng và còn thiếu đổi đúng ngay sau lưu | U + I + M |
| T-14 | 04.7, 05.5 | Thử giảm tổng xuống dưới số đã thu. Với hai buổi 100.000đ và 60.000đ đã thu 90.000đ, thử bỏ từng buổi trong hai lần kiểm riêng | Chặn lần làm tổng dưới số đã thu và giữ mọi dòng cũ. Bỏ buổi 60.000đ được phép vì tổng vẫn là 100.000đ | U + I |
| T-15 | 05.4–05.6 | Tổng 300k; thu 100k rồi 200k | Hai Payment, paid=300k, due=0, status vẫn OPEN | I + M |
| T-16 | 05.5 | Thu 0/âm/vượt còn thiếu; submit hai lần cùng UUID; hai request khác nhau cùng tranh số dư | Dữ liệu sai bị từ chối; không ghi lặp UUID; không thu vượt tổng | I |
| T-17 | 05.7 | Thử chốt tháng chưa kết thúc, kỳ còn nợ, kỳ thiếu điểm danh và kỳ chỉ phát hiện thiếu điểm danh sau sinh bù | Từng trường hợp bị chặn với lý do đúng. Kỳ thiếu buổi mới sinh vẫn mở | U + I + M |
| T-18 | 05.7–05.9 | Tháng đã kết thúc, đủ attendance, paid=total; xác nhận chốt rồi mở lại | LOCKED và snapshot đúng, giữ nguyên sau khởi động lại | I + M |
| T-19 | 04.6, 05.8–05.9 | Gọi service sửa/thêm attendance của A đã khóa, sửa B còn mở cùng buổi, sửa A ở lớp/tháng khác | A kỳ khóa bị từ chối; B/lớp khác/tháng khác hợp lệ vẫn lưu được | I + M |
| T-20 | 05.7 | Tất cả buổi vắng, total=paid=0, tháng đã kết thúc | Chốt được khi đủ attendance; không cho ghi khoản thu >0 | U + I |
| T-21 | 06.1–06.3 | So sánh tổng Trang chủ với chi tiết, gồm lớp/học sinh ngừng | Các số khớp; không đếm khoản thu của kỳ khác do ngày thu giống tháng đang xem | I + M |
| T-22 | 06.6–06.8 | Mở SMS kỳ đang nợ và kỳ đã chốt; không số phụ huynh; không app SMS | Đúng số/tháng/tiền; không tự gửi; lỗi không crash hoặc đổi tài chính | M |
| T-23 | 00.3, 01.7 | B gọi các service với class/session/enrollment/invoice ID của A | Không đọc hoặc ghi được; DB không thay đổi | I |
| T-24 | 02.8 | Ngừng lớp còn kỳ cũ chưa thu đủ | Hủy buổi tương lai; vẫn xem điểm danh cũ, ghi thu và chốt kỳ cũ được | I + M |
| T-25 | 06.4–06.5 | Trigger worker tuần/buổi; gọi lặp; đổi/hủy buổi; đổi tài khoản; từ chối quyền | Không nhắc trùng/buổi hủy/tài khoản sai; khi từ chối vẫn dùng app bình thường | I + M |
| T-26 | 03.2, 06.4 | Lập lịch buổi thật sắp tới, đưa app ra nền trên máy demo | Work được đăng ký đúng giờ/ID; notification mở đúng buổi khi hệ thống cho chạy; app đối soát lại khi mở | M |
| T-27 | 02.1–02.2, 02.9, 05.1–05.2, 05.8 | Tạo giá 100.000đ rồi đổi thành 120.000đ. Có hai buổi trước mốc, một buổi đúng mốc đã sinh lịch trước. Điểm danh bù và chốt kỳ. Thử đổi giá với đồng hồ lùi vào buổi đã điểm danh | Ba buổi lần lượt tính 100.000đ, 100.000đ và 120.000đ, tổng 320.000đ. Từ chối mốc giờ làm áp giá ngược. Giữ khoản thu và snapshot khi đổi giá tiếp | U + I + M |

### 15.2. Dữ liệu chuẩn để đối chiếu tiền

Lớp Toán 8 dùng giá **100.000đ/buổi** trong toàn bộ kỳ của kịch bản Demo B. Tháng đã kết thúc, 4 buổi không hủy và cả hai học sinh tham gia trước buổi đầu.

| Học sinh | Buổi 1 | Buổi 2 | Buổi 3 | Buổi 4 | Tổng dự kiến |
| --- | --- | --- | --- | --- | --- |
| An | Có mặt | Có mặt | Vắng | Có mặt | 300.000đ |
| Bình | Có mặt | Vắng | Vắng | Có mặt | 200.000đ |

Trình tự kiểm tra bắt buộc:

1. Để buổi 4 chưa điểm danh: An 200.000đ, Bình 100.000đ; hiển thị còn thiếu điểm danh và không cho chốt.
2. Lưu buổi 4 cả hai có mặt: An 300.000đ, Bình 200.000đ; tổng lớp 500.000đ.
3. Thu An 100.000đ: còn thiếu 200.000đ; Trang chủ đã thu 100.000đ, còn phải thu 400.000đ.
4. Thu thêm An 200.000đ: An đã thu đủ nhưng chưa chốt; Trang chủ đã thu 300.000đ, còn phải thu 200.000đ.
5. Chốt An: An LOCKED, Bình OPEN.
6. Đổi An buổi 4 sang vắng bị từ chối. Đổi Bình buổi 4 sang vắng vẫn được nếu Bình chưa thu: Bình còn 100.000đ.
7. Sau thay đổi của Bình: tổng lớp 400.000đ, đã thu 300.000đ, còn phải thu 100.000đ; An vẫn 300.000đ.
8. Mở SMS của An: tổng 300.000đ, đã thu 300.000đ, còn thiếu 0đ.
9. Thêm lớp Tiếng Anh dùng cùng hồ sơ An: không được kế thừa trạng thái khóa hoặc khoản thu của lớp Toán.

Đối chiếu thêm bằng T-27. Đổi lớp từ 100.000đ sang 120.000đ tại mốc đã ghi. Hai buổi trước mốc và một buổi đúng mốc đều có mặt, tổng **320.000đ**. Nếu đã thu 100.000đ thì còn 220.000đ. Sau khi thu đủ và chốt, snapshot lưu hai buổi ở mức 100.000đ, một buổi ở mức 120.000đ và tổng/đã thu 320.000đ. Đổi giá tiếp ở tháng sau vẫn đọc đúng snapshot này.

### 15.3. Tự động hóa tối thiểu trong một tuần

Ưu tiên tự động hóa các nhóm có rủi ro làm sai dữ liệu:

1. Công thức học phí, kỳ tháng, total=0, ràng buộc paid ≤ total và biên áp dụng đơn giá: T-12–T-14, T-20, T-27.
2. Sinh lịch không trùng, giữ quá khứ và giữ buổi hủy: T-07, T-09, T-10.
3. Roster theo khoảng tham gia, không ảnh hưởng lớp khác: T-05–T-06.
4. Thu lặp/thu đồng thời và khóa đúng phạm vi: T-16, T-18–T-19.
5. Owner isolation và rollback transaction: T-02, T-23.

Dùng clock được truyền vào để test thời gian/đầu tuần/cuối tháng mà không sửa đồng hồ hệ thống. Với Room dùng database test riêng/in-memory; không kiểm thử bằng cách phá database demo đang cần trình diễn. Các màn hình/form và mở SMS kiểm tra thủ công; chưa cần bộ UI automation đầy đủ.

## 16. Kế hoạch triển khai trong 7 ngày

### 16.1. Kiến trúc đủ dùng

Một app module, MVVM đơn giản:

**Compose → ViewModel → Repository/Service → Room DAO.**

Các nhóm thư mục: `data/local`, `data/repository`, `domain` cho quy tắc lịch/tiền/điểm danh, `ui/auth`, `ui/classes`, `ui/students`, `ui/schedule`, `ui/attendance`, `ui/tuition`, `ui/home`, `worker`.

Dùng ViewModel + StateFlow, Navigation Compose, Room, Coroutines, Preferences DataStore và WorkManager. Manual DI bằng `AppContainer`; không bắt buộc Hilt, multi-module, MVI framework, generic base repository hoặc use case riêng cho mọi thao tác CRUD. Chọn phiên bản thư viện tương thích tại lúc tạo project và giữ ổn định trong tuần.

### 16.2. Lịch 7 ngày với cổng kiểm tra mỗi ngày

Mỗi ngày dành khoảng 60–90 phút cuối để test và sửa lỗi của phần vừa làm. Ngày 7 dành trọn cho tích hợp/demo, không thêm tính năng mới.

| Ngày | Module / thứ tự bước | Kết quả phải có cuối ngày | Kiểm tra trước khi chuyển tiếp |
| --- | --- | --- | --- |
| 1 | M0.01–M0.06 công cụ, app, Room và cơ chế owner → M1.01–M1.04 form, đăng ký thật có băm, đăng nhập/phiên và đăng xuất | App chạy, tài khoản cục bộ hoạt động, owner-scoped repositories sẵn | Đăng ký/login/logout, username trùng, A/B tách biệt và dữ liệu còn sau mở lại |
| 2 | M2.01 lớp, lịch mẫu và giá đầu → M2.02 danh sách lớp và hồ sơ → M2.03 quan hệ tham gia → M2.04 ngừng lớp → M2.05 đổi đơn giá | Tạo lớp, đổi giá theo thời điểm và thêm học sinh dùng chung nhiều lớp | T-04–T-06 và phần ghi mốc giá của T-27 |
| 3 | M3.01 quy tắc lịch → M3.02 ensureWeeks/ClassWeek → M3.03 lịch dạng danh sách và sửa tuần → M3.04 sửa/hủy từng buổi | Lịch tự sinh đúng, không trùng, giữ quá khứ | T-07–T-10 với clock test để qua tuần/tháng |
| 4 | M4.01–M4.02 roster và màn điểm danh → M5.01 phép tính theo giờ bắt đầu → M4.03–M4.04 lưu và cập nhật → M5.02a danh sách OPEN | Điểm danh được và thấy đúng học phí tạm tính | T-11–T-14, phần tính tiền của T-27 và phần danh sách trong kiểm hiển thị T-27 |
| 5 | M5.02b chi tiết kỳ → M5.03 Payment nhiều lần/chống trùng → M5.04 điều kiện chốt/snapshot → M5.05 kiểm tra khóa mọi đường ghi | Luồng tiền hoàn chỉnh, chốt đúng nhiều mức giá và đúng phạm vi khóa | T-15–T-20, T-23, T-27 và đối chiếu tiền ở §15.2. Kiểm phần Trang chủ/SMS của Demo B khi có M6 |
| 6 | M6.01 Trang chủ → M6.02 SMS → M6.03 worker/quyền notification → M6.04 seed debug và APK demo | Tất cả P0 có thể trình diễn cùng nhau | T-21, T-22, T-25, T-26 và kiểm sao lưu trên APK chạy Demo B |
| 7 | Chạy checklist → sửa lỗi ưu tiên → nạp lại dữ liệu mẫu → dựng APK ổn định → tập demo | APK cài được, seed tái tạo được, có kết quả QA và kịch bản demo | Không còn lỗi chặn luồng, sai tiền, lọt dữ liệu hoặc vượt khóa |

**Phụ thuộc:** M0 → M1 → M2 → M3 → M4 → M5; M6 dùng kết quả các module trên. Có thể dựng khung UI sớm nhưng không đánh dấu hoàn thành bằng dữ liệu hard-code.

**Mốc kiểm soát:** Cuối ngày 3 phải có lịch hoạt động thật. Cuối ngày 5 phải xong luồng tiền và khóa. Nếu trễ mốc, giảm trang trí/gộp màn hình ngay; không dồn phần khóa học phí sang cuối ngày 7.

### 16.3. Dữ liệu mẫu và kịch bản demo

Trong debug build có nút/công cụ **Nạp dữ liệu mẫu** cho tài khoản đang đăng nhập. Đây là công cụ dựng demo, không phải chức năng nhập dữ liệu cho sản phẩm.

- Chỉ tạo các lớp mẫu được gắn khóa seed riêng; gọi lại không tạo trùng và không sửa lớp do người dùng tạo.
- Tạo một lớp tháng trước, hai học sinh, bốn buổi đã qua như mục 15.2; buổi 4 chưa điểm danh để trình diễn thao tác lưu và tăng tiền.
- Tạo thời điểm lớp/học sinh tham gia trước buổi đầu; không tạo attendance khi học sinh chưa thuộc lớp.
- Tạo giá đầu tại thời điểm tạo lớp mẫu. Giữ các mốc giá khi nạp lại seed, kể cả giá gia sư đã đổi sau khi nạp.
- Có một lớp khác dùng cùng An để chứng minh hồ sơ nhiều lớp và phạm vi khóa.
- Tạo lịch tuần hiện tại có buổi sắp tới cho test sửa lịch/thông báo.
- Không chứa số phụ huynh thật; khi test mở SMS dùng số thử nghiệm hoặc số của người demo và dừng ở trình soạn.
- Nạp mẫu không có quyền mở khóa hoặc ghi đè kỳ đã chốt. Muốn tập lại dùng tài khoản demo mới; không thêm nút reset phá lịch sử trong luồng sản phẩm.

**Kịch bản A — tạo mới, khoảng 3 phút:** Đăng ký → tạo lớp có lịch mẫu → tạo An → dùng An ở lớp khác → xem lịch và sửa một buổi tương lai. Phần này chứng minh thao tác cấu hình không phụ thuộc seed.

**Kịch bản B — học phí đầy đủ, khoảng 5 phút:** Nạp mẫu tháng trước → mở buổi 4 → điểm danh → kiểm tra tổng 500.000đ → thu An 100.000đ rồi 200.000đ → chốt An → thử sửa An bị chặn → sửa Bình vẫn được → mở SMS An → đăng nhập tài khoản khác để chứng minh cách ly.

Phải nói rõ dữ liệu tháng trước được tạo sẵn để không chờ qua tháng. Seed chỉ chuẩn bị đầu vào; phép tính, thu tiền, chốt và khóa dùng đúng service của ứng dụng. Test nhắc lịch thật thực hiện riêng với buổi sắp tới, không giả là một phần của dữ liệu lịch sử.

### 16.4. Definition of Done của toàn MVP

- [ ] APK cài và mở được trên điện thoại/emulator đã chọn.
- [ ] Tất cả FR P0 có hành vi thật và các T-01–T-27 có kết quả ghi nhận.
- [ ] Chạy trọn ví dụ tính tiền mục 15.2 đúng số.
- [ ] Kiểm tra khóa qua UI và integration test service đều đạt.
- [ ] Không có tài khoản nào đọc/ghi được dữ liệu tài khoản khác.
- [ ] Đóng/mở app không mất dữ liệu đã commit.
- [ ] Từ chối notification hoặc không có SMS app không gây crash.
- [ ] Có dữ liệu mẫu tháng trước và tập được kịch bản A/B.
- [ ] Điều kiện chốt tháng đã kết thúc, thời điểm hiệu lực khi đổi giá và giới hạn sửa/xóa/hoàn khoản thu được hiển thị hoặc ghi rõ.
- [ ] Không còn lỗi mức nghiêm trọng: sai tiền, mất dữ liệu, chốt khi chưa đủ điều kiện, sửa được dữ liệu khóa hoặc lọt dữ liệu tài khoản.

## 17. Câu hỏi mở

Các quyết định dưới đây đã được dùng để lập kế hoạch. Xác nhận lại trước khi triển khai nếu kỳ vọng thay đổi.

| Câu hỏi | Mặc định trong spec | Mức ảnh hưởng |
| --- | --- | --- |
| Có cần chốt ngay trong tháng chưa kết thúc không? | Không; chỉ chốt tháng đã kết thúc | Không chặn theo mặc định. Nếu Có, phải thiết kế thời điểm kết thúc kỳ hoặc xử lý buổi tương lai; không chỉ bỏ kiểm tra ngày |
| Ngừng học là ngừng một lớp hay toàn bộ lớp? | Một lớp tại một thời điểm | Không chặn theo mặc định. UI ghi rõ tên lớp khi xác nhận |
| Có được đổi đơn giá sau khi tạo lớp không? | Có. Giá mới áp dụng cho buổi bắt đầu từ lúc xác nhận đổi giá thành công | Một kỳ có thể có nhiều mức giá, lịch sử và khoản đã chốt được giữ nguyên |
| Có được sửa hoặc xóa khoản thanh toán đã lưu không? | Không trong MVP | Mỗi lần thu được lưu riêng và bất biến |

Múi giờ, Android tối thiểu và khối lượng thời gian làm việc là giả định kỹ thuật có thể điều chỉnh trước ngày 1. Spec không mặc định có backend hoặc cơ chế khôi phục từ xa.

## 18. Bước tiếp theo

Dùng bảng mục 16.2 để lập plan 7 ngày. Mỗi task triển khai gắn module/FR tương ứng, kết quả phải có và các test T liên quan. Bắt đầu bằng M0 + M1; khi một ngày chưa qua cổng kiểm tra thì xử lý lỗi trước khi mở rộng UI.

### Tài liệu kỹ thuật tham chiếu

Các nguồn sau chỉ hỗ trợ lựa chọn triển khai; quy tắc tiền, phạm vi module và kế hoạch 7 ngày là đề xuất thiết kế của tài liệu. Đã đối chiếu ngày 10/12/2026.

| Mã | Nguồn chính thức | Phần áp dụng |
| --- | --- | --- |
| S1 | [Android Developers — Define work requests](https://developer.android.com/develop/background-work/background-tasks/persistent/getting-started/define-work) | Initial delay, unique work và giới hạn về thời điểm thực thi WorkManager; không hứa thông báo chính xác từng phút |
| S2 | [Android Developers — Notification runtime permission](https://developer.android.com/develop/ui/compose/notifications/notification-permission) | Quyền `POST_NOTIFICATIONS` trên Android 13+ |
| S3 | [Android Developers — Common intents / Text messaging](https://developer.android.com/guide/components/intents-common#Messaging) | Mở trình soạn SMS bằng intent, trường số điện thoại/nội dung và xử lý không có ứng dụng |
| S4 | [OWASP — Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) | Hash mật khẩu, salt riêng và cấu hình PBKDF2-HMAC-SHA256 |
| S5 | [Android Developers — Room Transaction](https://developer.android.com/reference/androidx/room/Transaction) | Cơ sở dùng transaction cho các bước kiểm tra/ghi cần nguyên tử; áp dụng ở M0, M4, M5 |
| S6 | [Android Developers — SecretKeyFactory](https://developer.android.com/reference/javax/crypto/SecretKeyFactory) | Mức API hỗ trợ PBKDF2-HMAC-SHA256 khi chọn minSdk 26 |


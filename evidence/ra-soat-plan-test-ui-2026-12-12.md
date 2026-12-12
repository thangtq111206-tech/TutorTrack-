# Rà soát và sửa plan, test, UI ngày 12/12/2026

## Phạm vi và nguồn

- Người dùng giao sửa các điểm đã báo khi đối chiếu đặc tả, plan, test và UI; cập nhật CURRENT rồi dừng duyệt, chưa triển khai code.
- Nguồn nghiệp vụ: [đặc tả MVP](../TutorTrack_MVP_Spec.md), Git blob `c05ce936b64a28209f79bf4a89be225bcb4ed320`, khớp bản ở commit đầu lượt `327cffd`. Không sửa đặc tả hoặc thay các quyết định đã chốt.
- Môi trường kiểm tài liệu: Windows, PowerShell và Python trên workspace TutorTrack. Dùng skill project-context-harness; dùng ImageGen tích hợp để chỉnh/tạo PNG. Không dùng CLI/API image generation.

## Các điểm đã sửa

| Phát hiện | Đầu ra và cách đối chiếu |
| --- | --- |
| Dời buổi tương lai về giờ đã qua hoặc đúng giờ hiện tại | [M3.04](../plans/modules/m3/m3.04.md), [KT-M3-01](../docs/tests/m3/kt-m3-01.md), ảnh 17 phải. Kiểm cả giờ cũ/giờ đích tại transaction, giữ DB và form khi từ chối; có đối chứng hợp lệ và biến thể clock tiến trong khi mở form. |
| Múi giờ máy khác múi giờ nghiệp vụ | [T-07](../docs/tests/m3/t-07.md), [T-12](../docs/tests/m5/t-12.md), [T-17](../docs/tests/m5/t-17.md), nối vào các bước lịch/tính tiền/chốt. Cùng Instant được kiểm với máy UTC/Los Angeles, nghiệp vụ luôn Asia/Ho_Chi_Minh. |
| Thiếu trạng thái tạm tính, thiếu điểm danh, thu đủ nhưng chưa chốt và kỳ 0đ | [T-12](../docs/tests/m5/t-12.md), [T-15](../docs/tests/m5/t-15.md), [T-17](../docs/tests/m5/t-17.md), [T-20](../docs/tests/m5/t-20.md); ảnh 07/08/13/14. Xác nhận chốt ghi đúng học sinh/lớp/tháng, có lý do khi bị chặn; kỳ rỗng khác kỳ 0đ đủ điểm danh. |
| Thiếu lỗi nhập liệu và giữ dữ liệu | [KT-M1-01](../docs/tests/m1/kt-m1-01.md), [KT-M2-01](../docs/tests/m2/kt-m2-01.md), [T-04](../docs/tests/m2/t-04.md), [T-16](../docs/tests/m5/t-16.md); ảnh 12/16/17. Đăng ký đang chờ giữ tên/username và mật khẩu được che; lỗi form/ghi thu giữ đầu vào. |
| SMS tạm tính, thiếu/sai số phụ huynh | [T-22](../docs/tests/m6/t-22.md), ảnh 15 và ảnh 11 phải. SMS OPEN có nguyên văn nhãn tạm tính; đề nghị sửa đúng hồ sơ, không dùng số học sinh, không tự gửi hoặc ghi nhận đã gửi. |
| Đổi lịch không rõ lớp, Trang chủ không rõ cách chọn tháng | [T-08](../docs/tests/m3/t-08.md), [T-21](../docs/tests/m6/t-21.md); ảnh 05/09. Sửa lịch tuần trong một lớp được chọn; đổi tháng chỉ đổi phần tổng quan học phí. |
| Hình minh họa lệch quan hệ hoặc số liệu | [T-04](../docs/tests/m2/t-04.md), [T-25](../docs/tests/m6/t-25.md), ảnh 08/09/11. Bỏ trường lớp đơn trị khỏi hồ sơ, giữ hai lớp khi từ chối thông báo, đổi ngày thu lần hai sang 20/11 sau buổi 19/11. |

## Dữ liệu được đối chiếu

- Python kiểm bốn Instant và đầu tuần: `2027-01-03T16:59:59.999Z` là Chủ nhật 03/01, tuần bắt đầu 28/12/2026; `17:00:00Z` là thứ Hai 04/01, tuần bắt đầu 04/01/2027. Tương tự, ngày 31/01 lúc `16:59:59.999Z` vẫn thuộc tháng 01 tại Việt Nam, `17:00:00Z` sang tháng 02. Tất cả giá trị kỳ vọng khớp phép chuyển UTC+7. Đây là đối chiếu dữ liệu của tài liệu, không chạy thuật toán Android.
- Dữ liệu UI: An `100.000 + 100.000 + 120.000 = 320.000đ`, đã thu `100.000đ`, còn `220.000đ`; Bình tổng `200.000đ`, chưa thu. Tổng quan của cả hai còn `420.000đ`. Thu thêm `220.000đ` ngày 20/11, điểm danh buổi 26/11 là ABSENT rồi chốt ngày 01/12. Không thu vượt tổng phát sinh tại từng lần thu.
- Lê Chi có hai buổi ABSENT trong thời gian tham gia, đủ điều kiện chốt 0đ. Phạm Dũng là dữ liệu độc lập cho kỳ không có buổi; không lấy kỳ đã chốt của Lê Chi để minh họa kỳ rỗng.

## Ảnh và kiểm chứng

- [Danh mục UI](../docs/ui/README.md) có 17 PNG, 51 vị trí frame và bước triển khai tương ứng. Sửa ảnh 05/07/08/09/11/12, thêm 13–17. [Prompt](../docs/ui/prompts.md) giữ nội dung tạo và các lượt chỉnh sau khi xem ảnh.
- Đã xem trực tiếp các ảnh thay đổi để kiểm nhãn, số tiền, ngày thu, trạng thái nút, trường hồ sơ và các lời giải thích. Các chỉnh sửa về header, nhãn “Tổng học phí” và form đang xử lý được kiểm lại sau khi tạo.
- Bản PNG được sao chép nguyên vẹn từ đầu ra ImageGen trong `.codex/generated_images/01a2615d-3be5-7d53-8942-386b62d7b2ad/` vào `docs/ui/`. Kiểm chữ ký PNG, CRC, kích thước và hash bản sao so với đầu ra được chọn; không dùng mã để vẽ đè hoặc sửa ảnh.
- Rà độc lập diff plan/test xác nhận các Instant, dữ liệu test, thứ tự M4/M5 và điều kiện hoàn tất M0/M6 không phát sinh mâu thuẫn quan trọng. Quy ước thanh điều hướng ở trang chi tiết/modal được ghi rõ trong danh mục UI.

## Kết quả kiểm tài liệu cuối lượt

- Kiểm Python trên 110 Markdown hiện có, bao gồm file bằng chứng này: **695 liên kết cục bộ và 21 anchor hợp lệ**, không phát hiện đích hoặc mục được dẫn bị thiếu. 33 bước có điều kiện đầu vào, việc làm, kết quả và liên kết đến file ca; đồ thị phụ thuộc trực tiếp không có vòng.
- Giữ 53 FR và đủ 27 mã T trong đặc tả; giữ loại U/I/M gốc của 27 ca. Vẫn 51 file kịch bản: 27 T, 14 KT, 8 NFR và 2 demo. Các biến thể mới nằm trong file ca hiện có, không tăng mã quản lý.
- 17 PNG đều có chữ ký/CRC hợp lệ và kích thước 1536 × 1024. Danh mục có đủ 51 vị trí frame, 17 phần prompt tương ứng. 11 bản ảnh thay đổi/bổ sung có SHA-256 khớp đầu ra ImageGen được chọn sau khi sao chép.
- Chạy `python C:/Users/loq/.codex/skills/project-context-harness/scripts/check_context.py --root "C:/Mobile Programming/TutorTrack-" --format json`: **OK**, không lỗi/cảnh báo, 43 liên kết của AGENTS/CURRENT/PLAN hợp lệ. Checker của skill chỉ kiểm cấu trúc trong các file được chọn; phép quét Python riêng ở trên kiểm rộng toàn bộ Markdown và PNG, không chứng nhận hành vi ứng dụng.
- `git diff --check` đạt. Đã kiểm `git status --short --untracked-files=all`, `git diff`, `git diff --cached` và đọc các file mới; không có thay đổi staged. Các file `.idea` chưa theo dõi đã có trước lượt làm được giữ nguyên.
- Hash đặc tả trong working tree vẫn bằng bản HEAD đầu lượt. Không thêm `app/`, Gradle Wrapper hoặc mã Android. Bản sửa dừng ở trạng thái chờ duyệt trong CURRENT.
- Rà độc lập bản PNG cuối của ảnh 12/13/14/16/17 và danh mục UI không phát hiện điểm chặn bàn giao; xác nhận form đang chờ giữ input, nhãn tiền/kỳ 0đ đúng, Phạm Dũng tách fixture Lê Chi và các lỗi ghi thu/đổi giờ thể hiện đúng.

## Các file đã sửa hoặc bổ sung

Danh sách 46 file thuộc lượt sửa (không gồm `.idea` có sẵn):

```text
CURRENT.md
README.md
docs/tests/README.md
docs/tests/m1/kt-m1-01.md
docs/tests/m2/kt-m2-01.md
docs/tests/m2/t-04.md
docs/tests/m3/kt-m3-01.md
docs/tests/m3/t-07.md
docs/tests/m3/t-08.md
docs/tests/m5/t-12.md
docs/tests/m5/t-15.md
docs/tests/m5/t-16.md
docs/tests/m5/t-17.md
docs/tests/m5/t-20.md
docs/tests/m6/t-21.md
docs/tests/m6/t-22.md
docs/tests/m6/t-25.md
docs/ui/05-lich-tuan.png
docs/ui/07-hoc-phi-va-ghi-thu.png
docs/ui/08-chot-ky-va-sms.png
docs/ui/09-trang-chu-va-nhac-lich.png
docs/ui/11-trang-thai-va-canh-bao.png
docs/ui/12-dang-nhap-va-diem-danh-trang-thai.png
docs/ui/13-thu-du-va-ky-khong-phat-sinh.png
docs/ui/14-ly-do-chua-duoc-chot.png
docs/ui/15-sms-tam-tinh-va-thieu-so.png
docs/ui/16-loi-form-dau-vao.png
docs/ui/17-loi-ghi-thu-va-doi-gio.png
docs/ui/README.md
docs/ui/prompts.md
evidence/ra-soat-plan-test-ui-2026-12-12.md
plans/modules/m1/m1.01.md
plans/modules/m2/m2.01.md
plans/modules/m2/m2.02.md
plans/modules/m3/m3.01.md
plans/modules/m3/m3.02.md
plans/modules/m3/m3.03.md
plans/modules/m3/m3.04.md
plans/modules/m5/m5.01.md
plans/modules/m5/m5.02a.md
plans/modules/m5/m5.02b.md
plans/modules/m5/m5.03.md
plans/modules/m5/m5.04.md
plans/modules/m6/m6.01.md
plans/modules/m6/m6.02.md
plans/modules/m6/m6.03.md
```

## Nhận diện ảnh đầu ra

| Ảnh trong docs/ui | Tệp ImageGen đã chọn | SHA-256 |
| --- | --- | --- |
| `05-lich-tuan.png` | `exec-1247ffa1-c258-4d9c-8fd5-ba9c4ec5c895.png` | `6f65acea8e587c3e284d81de3248c67e3b3fff91e16e96447ec2f69926df01b5` |
| `07-hoc-phi-va-ghi-thu.png` | `exec-441affcc-2a85-4451-b400-b4e02d1a6e43.png` | `2fced1bfbf8de71f98a8c9e18065ff6665af95db620331171b75106da68470fd` |
| `08-chot-ky-va-sms.png` | `exec-716ee8b8-ea8b-425b-8695-4d5f9355d145.png` | `ec32fc89988ea4b2f4447282dd03f66fa525e2bde93a6864e26e3442446a4e80` |
| `09-trang-chu-va-nhac-lich.png` | `exec-a63b4419-5281-4d13-89a1-7de33d8a3df8.png` | `f3b32b11b630597a629d244f43b502acbc6fe3a78a26cf3db7077a89867474cd` |
| `11-trang-thai-va-canh-bao.png` | `exec-b4c06250-ab4b-4adf-96fb-e07313039434.png` | `81f08beb064a06ef6de87c047f9e0b4f315e26af138219d444d8e680eb37d770` |
| `13-thu-du-va-ky-khong-phat-sinh.png` | `exec-e261cfac-c67c-4f6f-8a23-5beb8bd5a9c5.png` | `f3f39559b7f6b02df2844fdd5389df5d718efab7cfbf5f8d5e73b07e8c363683` |
| `14-ly-do-chua-duoc-chot.png` | `exec-e0a9c77d-3ac6-4979-9983-d046f719693e.png` | `c03439fc8d63d31386ce08b15438ddb94db0a546ce5f6b28c0ab2cd0eaf81f2b` |
| `15-sms-tam-tinh-va-thieu-so.png` | `exec-4c82c94d-9874-4012-8a1c-5389a70aa826.png` | `e70f9c710fa49e93689b6135727851e7b52bcabf175c5c774fdbf18e59df9e96` |
| `16-loi-form-dau-vao.png` | `exec-ac2d87b4-38ba-4d06-bb27-a5a27f661467.png` | `463161417c172822076c96fef99f3338461ca1516cd7730107c4c222446edfc7` |
| `17-loi-ghi-thu-va-doi-gio.png` | `exec-99a436a2-2e4d-4b57-932e-884afa0e2bfe.png` | `47d9a17ef819bb8fe9dd3f5dec52338cf59ecf374efcf46976801f28391e6be7` |
| `12-dang-nhap-va-diem-danh-trang-thai.png` | `exec-71cb2af7-2469-4728-b0a1-b202cb0e8f77.png` | `314b6e0abdd34256c8af9ef1838d7bfa8acb728a6767f5a9663e1ff0b6897efd` |

## Giới hạn và bàn giao

Đây là bằng chứng sửa và kiểm tài liệu/thiết kế. Chưa có mã Android, Gradle Wrapper, APK hoặc kết quả test ứng dụng. Tất cả ca U/I/M của app vẫn **Chưa chạy**. Không suy kết quả mô phỏng số liệu hoặc kiểm liên kết thành PASS nghiệp vụ. [CURRENT.md](../CURRENT.md) là nơi ghi trạng thái chờ người dùng duyệt; chưa bắt đầu M0.01.

## Bổ sung kiểm thử trước khi bắt đầu triển khai

Phần này ghi lượt bổ sung tiếp theo trong ngày 12/12/2026 theo yêu cầu người dùng sau lần kiểm tra độc lập. Các kết quả và hash ảnh ở phần trên là snapshot của lượt sửa trước. Không thay đặc tả, quyết định nghiệp vụ, số bước hoặc số file ca.

| Khoảng trống đã bổ sung | Đường kiểm chứng được giao |
| --- | --- |
| Hồ sơ học sinh của tài khoản khác | [T-23](../docs/tests/m0/t-23.md#hồ-sơ-học-sinh-khác-tài-khoản-ở-m202) thêm đọc/sửa Student và thêm hồ sơ của A vào lớp B, giữ DB cả hai tài khoản và có đối chứng hợp lệ. M2.02 kiểm nhánh Student thật; M5.05/QA.02 chạy đủ năm nhóm ID. |
| Ngày tạo lớp giữa tuần và đúng giờ bắt đầu | [T-07](../docs/tests/m3/t-07.md#tạo-lớp-giữa-tuần-và-biên-thời-điểm-tạo-ở-m302) có hai fixture cho đúng ba Session 10/12, 15/12, 17/12/2026 và hai marker; buổi trước createdAt bị loại, buổi đúng createdAt được giữ. Kiểm tại M3.02. |
| Lớp đã ngừng còn tuần lịch sử chưa sinh | [T-24](../docs/tests/m2/t-24.md#tạo-bù-tuần-lịch-sử-của-lớp-đã-ngừng-ở-m302) giữ buổi 05/11, sinh thêm 10/11, 12/11, 17/11; loại 03/11 trước createdAt và 19/11 đúng archivedAt. Kiểm tại M3.02, không đòi UI học phí sớm. |
| Ghi điểm danh lỗi sau dòng đầu | [T-11](../docs/tests/m4/t-11.md#hoàn-tác-khi-db-lỗi-giữa-các-dòng-ở-m403) có biến thể insert và update với lỗi DB thực sự trong phần ghi của request hợp lệ. Sau rollback giữ cả hai dòng, tổng tiền và trạng thái cũ; UI giữ lựa chọn để thử lại. M4.03 kiểm Room/service/UI; M5.02a kiểm lại số tiền hiển thị. |
| Ca ngừng học yêu cầu giao diện chưa có | [T-06](../docs/tests/m2/t-06.md) tách phần hộp thoại/fixture/service ở M2.03 và phần query/roster UI thật ở M4.01–M4.02. Gate M2 không đòi phần UI của M4; chỉ ghi T-06 đạt đầy đủ sau phần kiểm sau cùng. |
| Khóa nhắc tuần không đổi khi sang tuần hoặc đổi owner | [T-25](../docs/tests/m6/t-25.md#nhắc-tuần-mới-và-khóa-theo-owner-ở-m603) kiểm A ở tuần 07/12 và 14/12/2026, mỗi tuần một lần, rồi B nhận một lần riêng ở tuần 14/12. Giữ khóa qua mở lại/đăng xuất, không lấy cờ A để chặn B. Kiểm tại M6.03. |

### Ảnh đổi lịch và prompt

- ImageGen tích hợp đã chỉnh frame giữa của [ảnh 05](../docs/ui/05-lich-tuan.png): cảnh báo thay chỉnh riêng nằm ngoài cả hai radio, áp dụng chung theo phạm vi đã chọn. Hai frame bên, lớp, tuần, ngày/giờ, lựa chọn mặc định và các nút được giữ đúng khi xem lại.
- [Danh mục UI](../docs/ui/README.md) và [prompt thực đã dùng](../docs/ui/prompts.md#05-lich-tuanpng) được cập nhật. Không tạo thêm ảnh/frame hay mã quản lý.
- Bản chọn: `exec-e536bae1-bf01-40d6-b6b3-921ed13fe62b.png` trong thư mục ImageGen đã nêu. SHA-256 ảnh 05 mới: `c7e634083538965da83f23296454f8f5784c343db9d5d46acb1aaf4f70ae79c5`, khớp bản sao trong repo. Hash ảnh 05 cũ ở bảng trên chỉ nhận diện snapshot trước lượt bổ sung này.

### Kiểm tra cuối lượt bổ sung

- Rà độc lập sáu ca bổ sung và các bước/gate/index nhận việc không phát hiện lỗi cần sửa. Đã xác nhận dữ liệu test không đòi giao diện ở mốc chưa triển khai; phần lựa chọn chưa lưu trên form khác với dữ liệu DB đọc lại sau rollback.
- Python đối chiếu lịch mẫu thứ Ba/thứ Năm: cả hai fixture tạo lớp ở T-07 đều có ba buổi đúng ngày 10/12, 15/12, 17/12/2026. Fixture lớp đã ngừng của T-24 có bốn buổi lịch sử, trong đó ba buổi được sinh bù; hai mốc UTC của T-25 đều là 00:00 thứ Hai tại Việt Nam. Các phép kiểm này chỉ xác nhận số liệu đầu vào/kỳ vọng trong tài liệu.
- Quét lại 110 Markdown: **716 liên kết cục bộ và 40 anchor hợp lệ**, không có lỗi, không có nội dung sinh dở dạng `undefined`/`null`. Giữ 33 bước, 51 file ca, 53 FR và 27 T gốc với loại U/I/M không đổi. Kiểm phụ thuộc trực tiếp không có vòng.
- 17 PNG/51 frame và 17 phần prompt khớp danh mục; chữ ký/CRC và kích thước 1536 × 1024 đều hợp lệ. Đã kiểm hash của ảnh 05 mới khớp đầu ra ImageGen, xem trực tiếp vị trí cảnh báo chung; prompt thực đã dùng được lưu đầy đủ.
- Checker của skill trả **OK**, không lỗi/cảnh báo; `git diff --check` đạt. Đã kiểm diff, các file mới và `git diff --cached`; không có thay đổi staged. Giữ nguyên các file `.idea` đã có từ đầu lượt.
- CURRENT đã chuyển sang sẵn sàng nhận M0.01. Chưa chạy M0.01 hoặc thêm mã Android; chưa có app/Gradle Wrapper/APK. Không còn điểm chặn đã biết trong tài liệu sau khi đóng các phát hiện vừa báo, nhưng kết quả test ứng dụng vẫn **Chưa chạy** cho đến lúc triển khai và kiểm trên code/thiết bị.

Ngoài các tệp đã liệt kê ở snapshot trước, lượt bổ sung còn sửa 21 tệp dưới đây. Các ca T-07/T-25, danh mục kiểm thử, CURRENT/README, ảnh 05, danh mục/prompt UI và bằng chứng cũng được cập nhật tiếp trên các tệp đã có trong danh sách trước.

```text
docs/tests/m0/README.md
docs/tests/m0/t-23.md
docs/tests/m2/README.md
docs/tests/m2/t-06.md
docs/tests/m2/t-24.md
docs/tests/m3/README.md
docs/tests/m4/README.md
docs/tests/m4/t-11.md
docs/tests/m6/README.md
docs/tests/nghiem-thu/README.md
plans/modules/m0/README.md
plans/modules/m2/README.md
plans/modules/m2/m2.03.md
plans/modules/m3/README.md
plans/modules/m4/README.md
plans/modules/m4/m4.01.md
plans/modules/m4/m4.02.md
plans/modules/m4/m4.03.md
plans/modules/m5/README.md
plans/modules/m5/m5.05.md
plans/ngay-07-qa-va-apk-demo.md
```

# Prompt tạo ảnh TutorTrack

Công cụ sử dụng là ImageGen tích hợp. Ảnh 01 là mẫu tham chiếu bố cục, kiểu chữ và màu cho các ảnh còn lại. Mỗi prompt dưới đây tương ứng với một ảnh trong [danh mục](README.md).

## 01-tai-khoan.png

```text
Use case: ui-mockup. Asset type: high fidelity Android UX handoff board for TutorTrack, an original offline tutoring management app, in Vietnamese.
Canvas: landscape 3:2 with exactly three large, complete, straight-on Android portrait screen layouts, side by side, left to right, aligned on the same top and bottom baselines. Full screen including top Android status area and bottom gesture area. Flat exported pixels, no device bezels, no perspective, no shadows behind the screens, no extraneous text outside the screens. Use most of the board area, with quiet narrow gutters. Render at maximum available clarity. No cropped controls.
Design system: clean modern Material 3 with off-white app canvas #F7F8F3, white sections, deep teal #0B665C for main action, mint tint #E2F0E9 for selections, dark ink #132A27 for text, pale slate line #D9E3DC. Amber #A15B13 for money owed, desaturated purple-gray #554D6B for locked states, muted red #A23532 for error text. Noto Sans-like typography supporting Vietnamese diacritics, strong type hierarchy, tabular VND numbers, rounded 16dp corners, 16dp screen margins, clear 48dp actions. Simple thin stroke icons. Comfortable compact information density. Tiny original book-calendar mark only where TutorTrack name is appropriate. Design for a real native utility, no hero art, no placeholder text, no illustrations, no gradients. When visible, bottom navigation shows exactly “Trang chủ”, “Lớp học”, “Lịch học”, “Tài khoản”; no bottom navigation on full-screen auth forms or secondary forms. Use labels verbatim in Vietnamese.
Screens in order, exactly three.
LEFT — Đăng nhập. Small teal book-calendar mark and “TutorTrack”, then title “Đăng nhập”. Labeled text fields “Tên đăng nhập” and “Mật khẩu” (eye icon). Main button “Đăng nhập”. Secondary text action “Tạo tài khoản”. Relaxed, small-scale top identity, plenty of whitespace; no sign-in providers.
CENTER — Đăng ký. Small back arrow, title “Đăng ký”. Four single column empty labeled fields “Tên gia sư”, “Tên đăng nhập”, “Mật khẩu”, “Xác nhận mật khẩu”. Supporting text “8–128 ký tự” below password. Main button “Tạo tài khoản”. Secondary action “Đã có tài khoản? Đăng nhập”. Plain form, no terms checkbox, no email field.
RIGHT — Tài khoản. Title “Tài khoản”. Profile card with initials MA, display name “Minh Anh” and username “minhanh”. One calm information card titled “Dữ liệu trên thiết bị” and text “Gỡ ứng dụng hoặc xóa dữ liệu có thể làm mất thông tin đã lưu.” One outline action “Đăng xuất”. Show the four destination bottom bar, with Tài khoản selected in mint. Do not show data seeding in the regular screen.
Render every title and button with correct accents and right-side up. Keep these three screens coherent and realistic, same text scale and design.
```

## 02-lop-hoc.png

```text
Use case: ui-mockup. Asset type: high fidelity Android UX handoff board for TutorTrack, an original offline tutoring management app, in Vietnamese.
Canvas: landscape 3:2 with exactly three large, complete, straight-on Android portrait screen layouts, side by side, left to right, aligned on the same top and bottom baselines. Full screen including top Android status area and bottom gesture area. Flat exported pixels, no device bezels, no perspective, no shadows behind the screens, no extraneous text outside the screens. Use most of the board area, with quiet narrow gutters. Render at maximum available clarity. No cropped controls.
Design system: clean modern Material 3 with off-white app canvas #F7F8F3, white sections, deep teal #0B665C for main action, mint tint #E2F0E9 for selections, dark ink #132A27 for text, pale slate line #D9E3DC. Amber #A15B13 for money owed, desaturated purple-gray #554D6B for locked states, muted red #A23532 for error text. Noto Sans-like typography supporting Vietnamese diacritics, strong type hierarchy, tabular VND numbers, rounded 16dp corners, 16dp screen margins, clear 48dp actions. Simple thin stroke icons. Comfortable compact information density. Tiny original book-calendar mark only where TutorTrack name is appropriate. Design for a real native utility, no hero art, no placeholder text, no illustrations, no gradients. When visible, bottom navigation shows exactly “Trang chủ”, “Lớp học”, “Lịch học”, “Tài khoản”; no bottom navigation on full-screen auth forms or secondary forms. Use labels verbatim in Vietnamese.
Reference image: use only for the approved TutorTrack visual language, proportions, navigation icons and typography. Replace all three screen contents with the following original designs. Exactly three frames in the stated order.
LEFT — “Lớp học”. Primary action “Tạo lớp” with plus icon, filter chips “Đang hoạt động”, “Đã ngừng”. Two clean class cards “Toán 8”, “Tiếng Anh 7”. Under Toán 8 show “8 học sinh”, “T3, T5 · 18:00” and “120.000đ/buổi”; under Tiếng Anh 7 show “6 học sinh”, “T2, T6 · 17:30” and “100.000đ/buổi”. Bottom nav Lớp học active.
CENTER — “Tạo lớp” back arrow. Compact outlined fields “Tên lớp” / “Toán 8”, “Môn học” / “Toán”, “Đơn giá mỗi buổi” / “100.000đ”, “Mô tả” / “Không bắt buộc”. Heading “Lịch mẫu”. Two rows “Thứ Ba · 18:00–19:30” and “Thứ Năm · 18:00–19:30”. Outline button “Thêm khung giờ”, filled “Lưu lớp” above gesture bar.
RIGHT — Class detail “Toán 8” back arrow and overflow. Price label “Đơn giá hiện tại”, bold “120.000đ/buổi” and small outline control “Đổi đơn giá”. Exactly three tabs “Học sinh”, “Lịch”, “Học phí”, first selected. Action “Thêm học sinh”. Simple student rows “Nguyễn An” and “Trần Bình”. Show crisp status “Đang học” where useful. Do not add a second bottom bar.
```

## 03-doi-gia-va-ngung-lop.png

```text
Use case: ui-mockup. Asset type: high fidelity Android UX handoff board for TutorTrack, an original offline tutoring management app, in Vietnamese.
Canvas: landscape 3:2 with exactly three large, complete, straight-on Android portrait screen layouts, side by side, left to right, aligned on the same top and bottom baselines. Full screen including top Android status area and bottom gesture area. Flat exported pixels, no device bezels, no perspective, no shadows behind the screens, no extraneous text outside the screens. Use most of the board area, with quiet narrow gutters. Render at maximum available clarity. No cropped controls.
Design system: clean modern Material 3 with off-white app canvas #F7F8F3, white sections, deep teal #0B665C for main action, mint tint #E2F0E9 for selections, dark ink #132A27 for text, pale slate line #D9E3DC. Amber #A15B13 for money owed, desaturated purple-gray #554D6B for locked states, muted red #A23532 for error text. Noto Sans-like typography supporting Vietnamese diacritics, strong type hierarchy, tabular VND numbers, rounded 16dp corners, 16dp screen margins, clear 48dp actions. Simple thin stroke icons. Comfortable compact information density. Tiny original book-calendar mark only where TutorTrack name is appropriate. Design for a real native utility, no hero art, no placeholder text, no illustrations, no gradients. When visible, bottom navigation shows exactly “Trang chủ”, “Lớp học”, “Lịch học”, “Tài khoản”; no bottom navigation on full-screen auth forms or secondary forms. Use labels verbatim in Vietnamese.
Reference image: use only for the approved TutorTrack visual language, proportions, navigation icons and typography. Replace all three screen contents with the following original designs. Exactly three frames in the stated order.
A three-frame state progression over the same class-detail page “Toán 8”. Reuse identical page anatomy in all three backgrounds: back arrow, “Toán 8”, visible “100.000đ/buổi”, three tabs “Học sinh”, “Lịch”, “Học phí”. Matte modest translucent dim scrim, never obscure foreground text.
LEFT — A clean white rounded bottom sheet for changing price. Title “Đổi đơn giá”. Label “Đơn giá hiện tại”, value “100.000đ/buổi”, outlined field “Đơn giá mới” with “120.000đ”. Helper text verbatim “Giá mới áp dụng từ lúc xác nhận. Buổi đã bắt đầu giữ giá cũ.” Secondary “Hủy” and filled main button “Xác nhận”.
CENTER — The same sheet after invalid device time, typed 120.000đ retained. Pink-red inline alert with icon and exact Vietnamese text “Vui lòng kiểm tra ngày giờ trên điện thoại rồi thử lại.” Keep title “Đổi đơn giá”, only button “Thử lại” plus “Hủy”. No success toast. Do not draw a time picker.
RIGHT — Centered confirmation dialog title “Ngừng hoạt động lớp?”. Body “Các buổi sắp tới sẽ bị hủy. Lịch sử và học phí cũ vẫn được giữ.” Buttons “Quay lại” and a modest filled red “Ngừng lớp”. No trash can, no delete wording.
```

## 04-hoc-sinh.png

```text
Use case: ui-mockup. Asset type: high fidelity Android UX handoff board for TutorTrack, an original offline tutoring management app, in Vietnamese.
Canvas: landscape 3:2 with exactly three large, complete, straight-on Android portrait screen layouts, side by side, left to right, aligned on the same top and bottom baselines. Full screen including top Android status area and bottom gesture area. Flat exported pixels, no device bezels, no perspective, no shadows behind the screens, no extraneous text outside the screens. Use most of the board area, with quiet narrow gutters. Render at maximum available clarity. No cropped controls.
Design system: clean modern Material 3 with off-white app canvas #F7F8F3, white sections, deep teal #0B665C for main action, mint tint #E2F0E9 for selections, dark ink #132A27 for text, pale slate line #D9E3DC. Amber #A15B13 for money owed, desaturated purple-gray #554D6B for locked states, muted red #A23532 for error text. Noto Sans-like typography supporting Vietnamese diacritics, strong type hierarchy, tabular VND numbers, rounded 16dp corners, 16dp screen margins, clear 48dp actions. Simple thin stroke icons. Comfortable compact information density. Tiny original book-calendar mark only where TutorTrack name is appropriate. Design for a real native utility, no hero art, no placeholder text, no illustrations, no gradients. When visible, bottom navigation shows exactly “Trang chủ”, “Lớp học”, “Lịch học”, “Tài khoản”; no bottom navigation on full-screen auth forms or secondary forms. Use labels verbatim in Vietnamese.
Reference image: use only for the approved TutorTrack visual language, proportions, navigation icons and typography. Replace all three screen contents with the following original designs. Exactly three frames in the stated order.
LEFT — “Hồ sơ học sinh” with back arrow. Native form, concise matching fields “Họ và tên” / “Nguyễn An”, “Ngày sinh”, “Số điện thoại học sinh”, “Tên phụ huynh”, “Số điện thoại phụ huynh”, “Ghi chú”. Optional fields can be empty; no actual phone numbers. Main action “Lưu hồ sơ”. Keep all fields visible with compact spacing.
CENTER — “Thêm học sinh”. Search labeled “Tìm theo tên”, example query “An”. Small action “Tạo hồ sơ mới”. Exactly two mock matches with initials, “Nguyễn An” and “Lê An”, with short distinguishing metadata “Phụ huynh · ••• 0123” and “Phụ huynh · ••• 0456”. A selected radio ring and “Thêm vào lớp” primary action. No unrelated tabs.
RIGHT — Under student detail “Nguyễn An”, show a modal “Ngừng học ở lớp này?”. Copy “Nguyễn An sẽ ngừng học lớp Toán 8. Lịch sử của lớp vẫn được giữ.” Secondary “Quay lại” and restrained red button “Ngừng học”. The form and modal are native Android, not a device mock product shot.
```

## 05-lich-tuan.png

Ảnh chỉnh sửa: [05-lich-tuan.png](05-lich-tuan.png).

```text
Use case: ui-mockup. High fidelity native Android TutorTrack UI handoff, in Vietnamese. Landscape 3:2 canvas, exactly THREE complete straight-on portrait Android screens side by side, 1536x1024, narrow gutters, no device bezel, no perspective, no extra captions outside screens. Match reference exactly in visual language: off-white #F7F8F3 canvas, white cards, deep teal #0B665C primary, mint #E2F0E9 selected, dark ink #132A27, pale line #D9E3DC, amber money owed, desaturated purple locked, muted red errors. Legible Noto Sans Vietnamese, clear accents, 16dp margins and corners, 48dp actions. Full status and gesture areas. Root screens have four bottom destinations "Trang chủ", "Lớp học", "Lịch học", "Tài khoản"; secondary forms do not. No new product features. Use all text and exact numbers below; no clipped controls.
EDIT TARGET image: revise its three frames while preserving visual style.
LEFT: Lịch học, week arrows "07/12 – 13/12/2026", class dropdown "Toán 8" selected, clear action "Đổi lịch tuần của Toán 8". Three rows: "Thứ Ba, 08/12" 18:00–19:30 Toán 8 "Đã điểm danh"; "Thứ Bảy, 12/12" 09:00–10:30 Toán 8 "Cần điểm danh"; "Chủ Nhật, 13/12" 18:00–19:30 Toán 8 "Sắp diễn ra". Bottom nav Lịch học selected.
CENTER: same Toán8 week page dimmed, sheet "Đổi lịch tuần" explicitly identifying "Toán 8 · 07/12 – 13/12/2026". "Phạm vi áp dụng", radios "Chỉ tuần này" selected and "Từ tuần này trở đi". Helper "Các buổi đã chỉnh riêng trong phạm vi này sẽ được thay thế." Editable schedule row "Chủ Nhật · 18:00–19:30". Buttons "Hủy", "Lưu thay đổi". No all-classes context.
RIGHT: "Sửa buổi học", context "Toán 8"; rows date13/12/2026, start18:00, end19:30. Helper two lines "Chọn giờ chưa bắt đầu trong cùng tuần." Main "Lưu thay đổi", modest red "Hủy buổi học". No bottom bar.
```

Lượt chỉnh cảnh báo dùng chung cho cả hai phạm vi:

```text
Use case: precise-object-edit of a UI mockup. Edit ONLY the center frame of this three-screen TutorTrack Android board. Preserve LEFT schedule screen and RIGHT edit-session screen, and preserve center title, context Toán 8 · 07/12 – 13/12/2026, colors, radios, editable Sunday18:00–19:30 row and Hủy/Lưu thay đổi actions. Selected radio remains "Chỉ tuần này".
Make the two radio cards compact, each containing ONLY its label: "Chỉ tuần này" and "Từ tuần này trở đi". REMOVE warning/helper text from inside second radio card. Instead place a COMMON standalone, legible helper directly below BOTH radio cards and above the Sunday row:
"Các buổi đã chỉnh riêng trong phạm vi đã chọn sẽ được thay thế."
This warning applies equally to both scopes, not only the second choice. It must be visually outside either radio card with clear spacing. Adjust only center vertical spacing minimally so all controls remain fully visible. Preserve native off-white/teal visual language and clear Vietnamese accents. Exactly THREE complete portrait Android frames side by side on landscape1536x1024, no device bezels or extra text. No new controls, no number/date changes.
```

## 06-diem-danh.png

```text
Use case: ui-mockup. Asset type: high fidelity Android UX handoff board for TutorTrack, an original offline tutoring management app, in Vietnamese.
Canvas: landscape 3:2 with exactly three large, complete, straight-on Android portrait screen layouts, side by side, left to right, aligned on the same top and bottom baselines. Full screen including top Android status area and bottom gesture area. Flat exported pixels, no device bezels, no perspective, no shadows behind the screens, no extraneous text outside the screens. Use most of the board area, with quiet narrow gutters. Render at maximum available clarity. No cropped controls.
Design system: clean modern Material 3 with off-white app canvas #F7F8F3, white sections, deep teal #0B665C for main action, mint tint #E2F0E9 for selections, dark ink #132A27 for text, pale slate line #D9E3DC. Amber #A15B13 for money owed, desaturated purple-gray #554D6B for locked states, muted red #A23532 for error text. Noto Sans-like typography supporting Vietnamese diacritics, strong type hierarchy, tabular VND numbers, rounded 16dp corners, 16dp screen margins, clear 48dp actions. Simple thin stroke icons. Comfortable compact information density. Tiny original book-calendar mark only where TutorTrack name is appropriate. Design for a real native utility, no hero art, no placeholder text, no illustrations, no gradients. When visible, bottom navigation shows exactly “Trang chủ”, “Lớp học”, “Lịch học”, “Tài khoản”; no bottom navigation on full-screen auth forms or secondary forms. Use labels verbatim in Vietnamese.
Reference image: use only for the approved TutorTrack visual language, proportions, navigation icons and typography. Replace all three screen contents with the following original designs. Exactly three frames in the stated order.
Three versions of the same “Điểm danh” page, same placement of class heading, rows and bottom action. All body copy short and accurate, with clear accent marks.
LEFT — Read-only before start. “Toán 8”, “13/12/2026 · 18:00–19:30”, status “Sắp diễn ra”. Two student rows “Nguyễn An”, “Trần Bình”. Quiet info “Có thể điểm danh từ 18:00”. Disabled “Lưu điểm danh”. No default present selection.
CENTER — Editable after start. “Toán 8”, “12/12/2026 · 09:00–10:30”. Two roster cards, each with “Có mặt” and “Vắng mặt” chips. Select “Có mặt” only for Nguyễn An; both chips unselected for Trần Bình. Below show amber “Còn 1 học sinh chưa chọn”. “Lưu điểm danh” visibly disabled.
RIGHT — Mixed locked and editable from the past. “Toán 8”, “19/11/2026 · 18:00–19:30”. Row Nguyễn An shows “Có mặt” as static value with lock and pill “Đã chốt”. Row Trần Bình has live choices “Có mặt”, “Vắng mặt”, with Vắng mặt selected. Footer “Đã chọn đủ” and enabled “Lưu điểm danh”. Visually distinguish locked row, using text and lock icon. Do not lock the whole page.
```

## 07-hoc-phi-va-ghi-thu.png

Ảnh chỉnh sửa: [07-hoc-phi-va-ghi-thu.png](07-hoc-phi-va-ghi-thu.png).

```text
Use case: ui-mockup. High fidelity native Android TutorTrack UI handoff, in Vietnamese. Landscape 3:2 canvas, exactly THREE complete straight-on portrait Android screens side by side, 1536x1024, narrow gutters, no device bezel, no perspective, no extra captions outside screens. Match reference exactly in visual language: off-white #F7F8F3 canvas, white cards, deep teal #0B665C primary, mint #E2F0E9 selected, dark ink #132A27, pale line #D9E3DC, amber money owed, desaturated purple locked, muted red errors. Legible Noto Sans Vietnamese, clear accents, 16dp margins and corners, 48dp actions. Full status and gesture areas. Root screens have four bottom destinations "Trang chủ", "Lớp học", "Lịch học", "Tài khoản"; secondary forms do not. No new product features. Use all text and exact numbers below; no clipped controls.
EDIT TARGET: update all financial details, compact enough that labels/actions fit. LEFT "Học phí tháng", class Toán8, month11/2026. Visible explanation "Tạm tính theo điểm danh đã lưu". Two cards: Nguyễn An, "Thanh toán một phần", 3buổi có mặt, "Còn 1 buổi chưa điểm danh", total320.000đ paid100.000đ due220.000đ; Trần Bình, "Chưa thanh toán",2buổi có mặt,"Đã đủ điểm danh", total200.000đ paid0đ due200.000đ. Four root nav destinations.
CENTER "Chi tiết kỳ", Nguyễn An, Toán8·11/2026, small tag "Chưa chốt". Full visible line "Tạm tính theo điểm danh đã lưu". Summary total320.000đ/đã thu100.000đ/còn thiếu220.000đ. Alert "Còn 1 buổi chưa điểm danh". Compact section "Buổi có mặt" rows05/11/2026 100.000đ;12/11/2026 100.000đ;19/11/2026 120.000đ. "Lịch sử thu" row05/11/2026 100.000đ. Buttons "Ghi nhận thanh toán", disabled "Chốt kỳ", explanatory text beneath "Còn thiếu 220.000đ và 1 buổi chưa điểm danh", outline "Gửi thông báo". Keep readable compact labels, enough vertical room.
RIGHT same detail dimmed, payment bottom sheet "Ghi nhận thanh toán", context "Nguyễn An · Toán 8 · 11/2026", helper "Còn thiếu 220.000đ", amount220.000đ, optional note field, Hủy/Ghi nhận. No extra widgets.
```

## 08-chot-ky-va-sms.png

Ảnh chỉnh sửa: [08-chot-ky-va-sms.png](08-chot-ky-va-sms.png).

```text
Use case: ui-mockup. High fidelity native Android TutorTrack UI handoff, in Vietnamese. Landscape 3:2 canvas, exactly THREE complete straight-on portrait Android screens side by side, 1536x1024, narrow gutters, no device bezel, no perspective, no extra captions outside screens. Match reference exactly in visual language: off-white #F7F8F3 canvas, white cards, deep teal #0B665C primary, mint #E2F0E9 selected, dark ink #132A27, pale line #D9E3DC, amber money owed, desaturated purple locked, muted red errors. Legible Noto Sans Vietnamese, clear accents, 16dp margins and corners, 48dp actions. Full status and gesture areas. Root screens have four bottom destinations "Trang chủ", "Lớp học", "Lịch học", "Tài khoản"; secondary forms do not. No new product features. Use all text and exact numbers below; no clipped controls.
EDIT TARGET preserve three frame roles with corrected confirmation and chronology.
LEFT detailed confirmation modal, title "Chốt học phí?", explicitly INSIDE the modal "Nguyễn An", "Toán 8 · 11/2026"; total320.000đ paid320.000đ. Copy "Sau khi chốt, không thể sửa điểm danh hoặc khoản thu của kỳ này trong bản demo." Buttons Quay lại/Xác nhận chốt.
CENTER "Chi tiết kỳ" Nguyễn An Toán8·11/2026 lock "Đã chốt". Summary total320.000đ paid320.000đ due0đ. "Đơn giá đã chốt": 2buổi×100.000đ=200.000đ and1buổi×120.000đ=120.000đ; total3buổi. "Lịch sử thu": 05/11/2026 100.000đ and 20/11/2026 220.000đ. Critical second date must be20/11/2026, after last charged session19/11. Small "Chốt lúc 10:30 · 01/12/2026". Button Gửi thông báo. No edit/unlock/payment button.
RIGHT generic external Android SMS composer "Soạn SMS", masked parent phone09•••0123, exact draft:
"TutorTrack - Thông báo học phí
Học sinh: Nguyễn An
Lớp: Toán 8
Tháng: 11/2026
Tổng học phí: 320.000đ
Đã thanh toán: 320.000đ
Còn thiếu: 0đ
Nhờ phụ huynh kiểm tra. Xin cảm ơn!"
Small send arrow, no sent label, no TutorTrack bottom bar. Snapshot message no provisional line.
```

## 09-trang-chu-va-nhac-lich.png

Ảnh chỉnh sửa: [09-trang-chu-va-nhac-lich.png](09-trang-chu-va-nhac-lich.png).

```text
Use case: ui-mockup. High fidelity native Android TutorTrack UI handoff, in Vietnamese. Landscape 3:2 canvas, exactly THREE complete straight-on portrait Android screens side by side, 1536x1024, narrow gutters, no device bezel, no perspective, no extra captions outside screens. Match reference exactly in visual language: off-white #F7F8F3 canvas, white cards, deep teal #0B665C primary, mint #E2F0E9 selected, dark ink #132A27, pale line #D9E3DC, amber money owed, desaturated purple locked, muted red errors. Legible Noto Sans Vietnamese, clear accents, 16dp margins and corners, 48dp actions. Full status and gesture areas. Root screens have four bottom destinations "Trang chủ", "Lớp học", "Lịch học", "Tài khoản"; secondary forms do not. No new product features. Use all text and exact numbers below; no clipped controls.
EDIT TARGET same dashboard three-state sequence, correct month picker and retain BOTH classes in all states. In each unobscured dashboard: Trang chủ, Thứ Bảy12/12/2026; compact banner Kiểm tra lịch tuần này; card "Học phí tháng" with obvious outlined month dropdown "11/2026" plus chevron, "Đã thu 100.000đ", "Còn phải thu 420.000đ", Xem học phí. Totals aggregate An320.000đ+Bình200.000đ=520.000đ, paid100.000đ, due420.000đ. Lịch hôm nay09:00Toán8; Cần điểm danh Toán8 with Điểm danh button; Lớp đang hoạt động exactly TWO rows Toán8 AND Tiếng Anh7. Compact vertically so both rows and bottom bar fit.
LEFT normal dashboard, four nav destinations Trang chủ selected.
CENTER same dashboard dimmed behind illustrative system notification permission dialog "Cho phép TutorTrack gửi thông báo?" buttons Cho phép/Không cho phép.
RIGHT identical data and month selector plus slim banner "Thông báo đang tắt"; BOTH Toán8 and Tiếng Anh7 visible. Permission denial only affects notification banner, not class list, totals, schedules or actions.
```

## 10-danh-sach-lop-trang-thai.png

```text
Use case: ui-mockup. Asset type: high fidelity Android UX handoff board for TutorTrack, an original offline tutoring management app, in Vietnamese.
Canvas: landscape 3:2 with exactly three large, complete, straight-on Android portrait screen layouts, side by side, left to right, aligned on the same top and bottom baselines. Full screen including top Android status area and bottom gesture area. Flat exported pixels, no device bezels, no perspective, no shadows behind the screens, no extraneous text outside the screens. Use most of the board area, with quiet narrow gutters. Render at maximum available clarity. No cropped controls.
Design system: clean modern Material 3 with off-white app canvas #F7F8F3, white sections, deep teal #0B665C for main action, mint tint #E2F0E9 for selections, dark ink #132A27 for text, pale slate line #D9E3DC. Amber #A15B13 for money owed, desaturated purple-gray #554D6B for locked states, muted red #A23532 for error text. Noto Sans-like typography supporting Vietnamese diacritics, strong type hierarchy, tabular VND numbers, rounded 16dp corners, 16dp screen margins, clear 48dp actions. Simple thin stroke icons. Comfortable compact information density. Tiny original book-calendar mark only where TutorTrack name is appropriate. Design for a real native utility, no hero art, no placeholder text, no illustrations, no gradients. When visible, bottom navigation shows exactly “Trang chủ”, “Lớp học”, “Lịch học”, “Tài khoản”; no bottom navigation on full-screen auth forms or secondary forms. Use labels verbatim in Vietnamese.
Reference image: match the TutorTrack visual language, proportions, nav icons and typography. Replace the three screen contents completely with the following designs. Exactly three frames in the stated order.
Three functional states of exactly the same “Lớp học” root screen. Identical app bar and bottom navigation with “Lớp học” selected. Use plenty of whitespace, no marketing copy.
LEFT — Empty with small simple line icon of a class list, title “Chưa có lớp học”, and one filled “Tạo lớp” button. No fictitious rows, no explanatory filler.
CENTER — Loading with title “Lớp học”, 3 pale realistic skeleton row outlines and short label “Đang tải…”. Keep controls visually loading, no data rows.
RIGHT — Load failure with small outlined alert icon, exact copy “Không tải được danh sách lớp.” and a clearly visible “Thử lại” button. No fake technical stack traces. Error communicated with text, not color alone.
```

## 11-trang-thai-va-canh-bao.png

Ảnh chỉnh sửa: [11-trang-thai-va-canh-bao.png](11-trang-thai-va-canh-bao.png).

```text
Use case: ui-mockup. High fidelity native Android TutorTrack UI handoff, in Vietnamese. Landscape 3:2 canvas, exactly THREE complete straight-on portrait Android screens side by side, 1536x1024, narrow gutters, no device bezel, no perspective, no extra captions outside screens. Match reference exactly in visual language: off-white #F7F8F3 canvas, white cards, deep teal #0B665C primary, mint #E2F0E9 selected, dark ink #132A27, pale line #D9E3DC, amber money owed, desaturated purple locked, muted red errors. Legible Noto Sans Vietnamese, clear accents, 16dp margins and corners, 48dp actions. Full status and gesture areas. Root screens have four bottom destinations "Trang chủ", "Lớp học", "Lịch học", "Tài khoản"; secondary forms do not. No new product features. Use all text and exact numbers below; no clipped controls.
EDIT TARGET preserve left archived-class and right SMS-error frames with same clean style. Correct CENTER background: only shared student profile fields, REMOVE the entire "Lớp"/"Lớp 8" dropdown and do not replace with any class selector. Valid fields are Họ và tên Nguyễn An, Ngày sinh15/04/2012, Số điện thoại học sinh, Tên phụ huynh, Số điện thoại phụ huynh, Ghi chú "Học buổi tối.". Native shared student form, no class field anywhere, save at bottom. Modal "Bỏ thay đổi?" body "Thông tin vừa nhập chưa được lưu." buttons "Ở lại" / "Bỏ thay đổi".
LEFT archived Toán8, label Đã ngừng hoạt động, read-only120.000đ/buổi, three tabs Học sinh/Lịch/Học phí with Học phí selected, historical11/2026 and Xem học phí; no price edit.
RIGHT Nguyễn An Toán8·11/2026 period summary320.000đ dimmed, dialog "Không mở được SMS", "Điện thoại này chưa có ứng dụng xử lý SMS." one button Đóng.
```

## 12-dang-nhap-va-diem-danh-trang-thai.png

```text
Use case: ui-mockup. Asset type: high fidelity Android UX handoff board for TutorTrack, an original offline tutoring management app, in Vietnamese.
Canvas: landscape 3:2 with exactly three large, complete, straight-on Android portrait screen layouts, side by side, left to right, aligned on the same top and bottom baselines. Full screen including top Android status area and bottom gesture area. Flat exported pixels, no device bezels, no perspective, no shadows behind the screens, no extraneous text outside the screens. Use most of the board area, with quiet narrow gutters. Render at maximum available clarity. No cropped controls.
Design system: clean modern Material 3 with off-white app canvas #F7F8F3, white sections, deep teal #0B665C for main action, mint tint #E2F0E9 for selections, dark ink #132A27 for text, pale slate line #D9E3DC. Amber #A15B13 for money owed, desaturated purple-gray #554D6B for locked states, muted red #A23532 for error text. Noto Sans-like typography supporting Vietnamese diacritics, strong type hierarchy, tabular VND numbers, rounded 16dp corners, 16dp screen margins, clear 48dp actions. Simple thin stroke icons. Comfortable compact information density. Tiny original book-calendar mark only where TutorTrack name is appropriate. Design for a real native utility, no hero art, no placeholder text, no illustrations, no gradients. When visible, bottom navigation shows exactly “Trang chủ”, “Lớp học”, “Lịch học”, “Tài khoản”; no bottom navigation on full-screen auth forms or secondary forms. Use labels verbatim in Vietnamese.
Reference image: match the TutorTrack visual language, proportions, nav icons and typography. Replace the three screen contents completely with the following designs. Exactly three frames in the stated order.
LEFT — Same login layout from reference, title “Đăng nhập”, field “Tên đăng nhập” with “minhanh”, field “Mật khẩu” with dots, visible red text “Tên đăng nhập hoặc mật khẩu không đúng”. Main button “Đăng nhập”, action “Tạo tài khoản”. No account status leak or sign-up providers.
CENTER — Same registration form from reference, “Đăng ký”, empty or lightly filled four fields “Tên gia sư”, “Tên đăng nhập”, “Mật khẩu”, “Xác nhận mật khẩu”. Primary button disabled with a small spinner and text “Đang tạo tài khoản…”. No alternate action while submit is running.
RIGHT — An attendance empty state “Điểm danh”, context “Tiếng Anh 7 · 12/12/2026”, simple small people outline, main text “Chưa có học sinh”, secondary “Buổi này không phát sinh học phí.” Action “Về chi tiết lớp”. No save button. Align visual tone to the rest of the board.
```

Lượt chỉnh sau khi đối chiếu test giữ dữ liệu form:

```text
Use case: precise-object-edit. Edit target is the three-screen TutorTrack Android UI board. Make one precise content correction ONLY to CENTER registration-loading frame. Keep all outer layout, colors, headings, field labels, spinner and disabled "Đang tạo tài khoản…" button; preserve LEFT login error and RIGHT empty attendance frame pixel content. In CENTER fill "Tên gia sư" with "Minh Anh", fill "Tên đăng nhập" with "minhanh", and show 8 password dots in BOTH "Mật khẩu" and "Xác nhận mật khẩu". Do not reveal plaintext passwords. This demonstrates submitting a valid filled form and preserving entered fields while hashing/saving, rather than submitting empty fields. Do not add field errors, a success message, navigation or any extra elements. Preserve full1536x1024 three portrait frame composition, all Vietnamese accents crisp.
```

## 13-thu-du-va-ky-khong-phat-sinh.png

Ảnh bổ sung, tạo mới theo kiểu hiển thị chung.

```text
Use case: ui-mockup. High fidelity native Android TutorTrack UI handoff, in Vietnamese. Landscape 3:2 canvas, exactly THREE complete straight-on portrait Android screens side by side, 1536x1024, narrow gutters, no device bezel, no perspective, no extra captions outside screens. Match reference exactly in visual language: off-white #F7F8F3 canvas, white cards, deep teal #0B665C primary, mint #E2F0E9 selected, dark ink #132A27, pale line #D9E3DC, amber money owed, desaturated purple locked, muted red errors. Legible Noto Sans Vietnamese, clear accents, 16dp margins and corners, 48dp actions. Full status and gesture areas. Root screens have four bottom destinations "Trang chủ", "Lớp học", "Lịch học", "Tài khoản"; secondary forms do not. No new product features. Use all text and exact numbers below; no clipped controls.
New board, exactly3 secondary period detail screens, no bottom nav. No coding details or OPEN/LOCKED codes in UI.
LEFT "Chi tiết kỳ", Nguyễn An, Toán8·11/2026. Tags "Đã thu đủ" and "Chưa chốt". Line "Tạm tính theo điểm danh đã lưu". Summary total320.000đ paid320.000đ due0đ; "3 buổi có mặt", "Đã đủ điểm danh". Hint "Thu đủ chưa tự chốt kỳ." Enabled primary "Chốt kỳ"; secondary "Gửi thông báo"; payment action hidden/disabled because balance0. Month ended current01/12/2026.
CENTER same detail for Lê Chi, Toán8·11/2026, badges "Không phát sinh", "Chưa chốt". Full provisional line. Total0đ paid0đ due0đ; "0 buổi có mặt · 2 buổi vắng", "Đã đủ điểm danh". Two session lines05/11/2026 Vắng mặt and12/11/2026 Vắng mặt. Helper "Tháng đã kết thúc, có thể chốt kỳ." Enabled Chốt kỳ, secondary Gửi thông báo, no payment action.
RIGHT same Lê Chi period after explicit confirmation, purple lock "Đã chốt", badge "Không phát sinh". Summary0đ/0đ/0đ, section "Điểm danh đã chốt" 0buổi có mặt·2buổi vắng; "Không có khoản thu"; "Chốt lúc 10:30 · 01/12/2026". Only action Gửi thông báo. No provisional line, no unlock or editing.
```

Lượt chỉnh sau khi xem ảnh: ảnh đầu là đích chỉnh sửa, ảnh 07 là mẫu kiểu hiển thị.

```text
Use case: precise-object-edit of a UI mockup. Image1 is EDIT TARGET board13. Image2 is STYLE REFERENCE only from the same TutorTrack app. Preserve all three screen roles, texts, numbers, controls, dates, spacing and states from image1 except the specified edits. Change all teal header/status-area backgrounds to the same OFF-WHITE #F7F8F3 with dark ink titles and thin back arrows as image2. No filled teal app bars. Replace the label "Tổng thu" in ALL THREE summary cards with "Tổng học phí"; retain amounts320.000đ/320.000đ/0đ on left and0đ/0đ/0đ on center/right. Replace "Kỳ hiện tại: 01/12/2026" on left with "Hôm nay: 01/12/2026". Keep badges, provisional lines, attendance statuses, two ABSENT sessions, enabled closing controls and locked right frame exactly. Three full portrait frames, landscape1536x1024, crisp legible Vietnamese. No additional features.
```

## 14-ly-do-chua-duoc-chot.png

Ảnh bổ sung, tạo mới theo kiểu hiển thị chung.

```text
Use case: ui-mockup. High fidelity native Android TutorTrack UI handoff, in Vietnamese. Landscape 3:2 canvas, exactly THREE complete straight-on portrait Android screens side by side, 1536x1024, narrow gutters, no device bezel, no perspective, no extra captions outside screens. Match reference exactly in visual language: off-white #F7F8F3 canvas, white cards, deep teal #0B665C primary, mint #E2F0E9 selected, dark ink #132A27, pale line #D9E3DC, amber money owed, desaturated purple locked, muted red errors. Legible Noto Sans Vietnamese, clear accents, 16dp margins and corners, 48dp actions. Full status and gesture areas. Root screens have four bottom destinations "Trang chủ", "Lớp học", "Lịch học", "Tài khoản"; secondary forms do not. No new product features. Use all text and exact numbers below; no clipped controls.
New board, exactly3 secondary period-detail blocked states, show label, specific reason and disabled Chốt kỳ visibly. No bottom bars.
LEFT Nguyễn An·Toán8·12/2026, pill Chưa chốt, full line Tạm tính theo điểm danh đã lưu. Summary total100.000đ paid100.000đ due0đ, money label Đã thu đủ,0buổi chưa điểm danh. Amber explanatory alert "Tháng này chưa kết thúc". Disabled Chốt kỳ. No payment because0due. Secondary Gửi thông báo. Current12/12/2026.
CENTER Nguyễn An·Toán8·11/2026, Chưa chốt, full provisional line. Summary total320.000đ paid320.000đ due0đ, badge Đã thu đủ,3buổi có mặt. Amber alert "Còn 1 buổi chưa điểm danh", row26/11/2026 Chưa điểm danh, action "Mở điểm danh". Disabled Chốt kỳ, Gửi thông báo secondary. This demonstrates full payment still cannot close with missing attendance.
RIGHT Lê Chi·Toán8·11/2026, Chưa chốt, badge Không phát sinh, full provisional line. Summary0đ/0đ/0đ. Text "Không có buổi học thuộc kỳ này", "Kỳ rỗng không cần chốt". Disabled Chốt kỳ. No payment action. Distinguish from 0fee with actual absent sessions.
```

Lượt chỉnh sau khi xem ảnh: ảnh đầu là đích chỉnh sửa, ảnh 07 là mẫu kiểu hiển thị.

```text
Use case: precise-object-edit of UI mockup. Image1 EDIT TARGET board14, image2 STYLE REFERENCE same TutorTrack app. Preserve all content and the 3 independent blocked financial states, all exact numbers, explanations, statuses, disabled Chốt kỳ controls, other actions. Make app header/status area OFF-WHITE #F7F8F3 with dark text/back arrow as image2, no filled teal appbars. Rename all 3 screen headers "Chi tiết kỳ" (remove học). REMOVE all bottom navigation bars from these secondary detail pages and leave clean gesture area. Replace name Lê Chi in the RIGHT empty period with "Phạm Dũng", to distinguish this empty fixture from the actual zero-fee Lê Chi case in another board. Keep right month11/2026 and no-session reason unchanged. Left 100.000đ/100.000đ/0đ, center320.000đ/320.000đ/0đ, right0đ/0đ/0đ unchanged. Keep exact provisional labels. Three complete portrait frames in landscape1536x1024. No extra features.
```

## 15-sms-tam-tinh-va-thieu-so.png

Ảnh bổ sung, tạo mới theo kiểu hiển thị chung.

```text
Use case: ui-mockup. High fidelity native Android TutorTrack UI handoff, in Vietnamese. Landscape 3:2 canvas, exactly THREE complete straight-on portrait Android screens side by side, 1536x1024, narrow gutters, no device bezel, no perspective, no extra captions outside screens. Match reference exactly in visual language: off-white #F7F8F3 canvas, white cards, deep teal #0B665C primary, mint #E2F0E9 selected, dark ink #132A27, pale line #D9E3DC, amber money owed, desaturated purple locked, muted red errors. Legible Noto Sans Vietnamese, clear accents, 16dp margins and corners, 48dp actions. Full status and gesture areas. Root screens have four bottom destinations "Trang chủ", "Lớp học", "Lịch học", "Tài khoản"; secondary forms do not. No new product features. Use all text and exact numbers below; no clipped controls.
New board, exactly3 screens. LEFT illustrative EXTERNAL Android SMS composer, title Soạn SMS, recipient parent masked09•••0123. No TutorTrack bottom nav. Draft exact:
"TutorTrack - Thông báo học phí
Học sinh: Nguyễn An
Lớp: Toán 8
Tháng: 11/2026
Tổng học phí: 320.000đ
Đã thanh toán: 100.000đ
Còn thiếu: 220.000đ
Tạm tính theo điểm danh đã lưu
Nhờ phụ huynh kiểm tra. Xin cảm ơn!"
One small send arrow, no sent state.
CENTER dimmed Chi tiết kỳ Nguyễn An·Toán8·11/2026; dialog "Chưa có số phụ huynh", body "Cập nhật số điện thoại phụ huynh để mở SMS." helper "Không dùng số học sinh thay thế." Buttons Quay lại/Cập nhật hồ sơ. No composer opened.
RIGHT same period behind dialog "Số phụ huynh chưa hợp lệ", body "Vui lòng kiểm tra số điện thoại trong hồ sơ học sinh." helper "Không dùng số học sinh thay thế." Buttons Quay lại/Cập nhật hồ sơ. No alternative channel.
```


## 16-loi-form-dau-vao.png

Ảnh bổ sung, tạo mới theo kiểu hiển thị chung.

```text
Use case: ui-mockup. High fidelity native Android TutorTrack UI handoff, in Vietnamese. Landscape 3:2 canvas, exactly THREE complete straight-on portrait Android screens side by side, 1536x1024, narrow gutters, no device bezel, no perspective, no extra captions outside screens. Match reference exactly in visual language: off-white #F7F8F3 canvas, white cards, deep teal #0B665C primary, mint #E2F0E9 selected, dark ink #132A27, pale line #D9E3DC, amber money owed, desaturated purple locked, muted red errors. Legible Noto Sans Vietnamese, clear accents, 16dp margins and corners, 48dp actions. Full status and gesture areas. Root screens have four bottom destinations "Trang chủ", "Lớp học", "Lịch học", "Tài khoản"; secondary forms do not. No new product features. Use all text and exact numbers below; no clipped controls.
New board, exactly3 native secondary form error screens. Every error appears immediately below corresponding field in muted red. Retain entered data. No bottom nav.
LEFT Đăng ký. Name Minh Anh, username "minh anh!" error "Chỉ dùng chữ thường, số, dấu _ hoặc ."; password masked7dots error "Mật khẩu phải có 8–128 ký tự"; confirmationmasked8dots error "Mật khẩu xác nhận chưa khớp". Main Tạo tài khoản disabled. Do not display password plaintext.
CENTER Tạo lớp. Tên lớp empty error "Vui lòng nhập tên lớp"; Môn học Toán; Đơn giá mỗi buổi0đ error "Đơn giá phải là số nguyên lớn hơn 0"; optional Mô tả empty; Lịch mẫu row Thứ Ba19:30–18:00 error "Giờ kết thúc phải sau giờ bắt đầu"; Thêm khung giờ; disabled Lưu lớp.
RIGHT Hồ sơ học sinh. Họ và tên Nguyễn An; Ngày sinh13/12/2026 with error "Ngày sinh không được sau hôm nay". Current12/12/2026. Remaining OPTIONAL valid labels: Số điện thoại học sinh, Tên phụ huynh, Số điện thoại phụ huynh, Ghi chú. Keep several visible with compact spacing, no class selector. Disabled Lưu hồ sơ.
```

Lượt chỉnh sau khi xem ảnh: ảnh đầu là đích chỉnh sửa, ảnh 07 là mẫu kiểu hiển thị.

```text
Use case: precise-object-edit of UI mockup. Image1 EDIT TARGET board16, image2 STYLE REFERENCE same TutorTrack app. Keep the 3 form error states, every value, every inline error, every invalid value and disabled save button intact. Change all filled teal header/status bars to OFF-WHITE #F7F8F3 with dark ink titles and thin back arrows as image2. Remove the graduation-cap logo and "Quản lý lớp học gia sư" subtitle from left registration; no hero card, use simple auth form layout matching reference, no logo invention. On LEFT only change field label "Họ và tên" to "Tên gia sư"; keep Minh Anh. No bottom nav. Preserve all invalid username/password/confirmation errors, class0đ and reversed19:30–18:00, studentfuturebirth13/12/2026 while today12/12/2026. Support full Vietnamese diacritics. Three complete portrait frames1536x1024.
```

## 17-loi-ghi-thu-va-doi-gio.png

Ảnh bổ sung, tạo mới theo kiểu hiển thị chung.

```text
Use case: ui-mockup. High fidelity native Android TutorTrack UI handoff, in Vietnamese. Landscape 3:2 canvas, exactly THREE complete straight-on portrait Android screens side by side, 1536x1024, narrow gutters, no device bezel, no perspective, no extra captions outside screens. Match reference exactly in visual language: off-white #F7F8F3 canvas, white cards, deep teal #0B665C primary, mint #E2F0E9 selected, dark ink #132A27, pale line #D9E3DC, amber money owed, desaturated purple locked, muted red errors. Legible Noto Sans Vietnamese, clear accents, 16dp margins and corners, 48dp actions. Full status and gesture areas. Root screens have four bottom destinations "Trang chủ", "Lớp học", "Lịch học", "Tài khoản"; secondary forms do not. No new product features. Use all text and exact numbers below; no clipped controls.
New board exactly3 error states, no bottom nav. LEFT dimmed Chi tiết kỳ Nguyễn An·Toán8·11/2026 behind payment sheet Ghi nhận thanh toán. Due220.000đ. Entered amount220.001đ, red inline "Số tiền vượt số còn thiếu 220.000đ". Optional note field "Đợt 2". Hủy + disabled Ghi nhận. Retain value.
CENTER same payment sheet due220.000đ, entered220.000đ, noteĐợt2. Red alert "Chưa lưu được khoản thu. Vui lòng thử lại." Summary remains Đã thu100.000đ/Còn thiếu220.000đ. Hủy + enabled Thử lại. Show no success badge. No date-entry control; payment timestamp automatic.
RIGHT Sửa buổi học, context Toán8. InputNgày12/12/2026, Bắt đầu09:00, Kết thúc10:30. Small helper "Hiện tại: 12/12/2026 · 10:30". Error "Giờ bắt đầu mới phải sau thời điểm hiện tại." Helper "Chỉ đổi trong cùng tuần." Disabled Lưu thay đổi, action Quay lại. This original future session13Dec is being moved into past; no successful save.
```

Lượt chỉnh sau khi xem ảnh: ảnh đầu là đích chỉnh sửa, ảnh 07 là mẫu kiểu hiển thị.

```text
Use case: precise-object-edit of UI mockup. Image1 EDIT TARGET board17, image2 STYLE REFERENCE same TutorTrack app. Only replace filled teal header/status bars with OFF-WHITE #F7F8F3 backgrounds, dark ink title text and thin back arrows, matching image2. Preserve all three error states, every field value and every action state exactly; payment fields220.001đ and220.000đ, balance220.000đ, notesĐợt2, failed save keeps paid100.000đ/due220.000đ. Right future-session reschedule rejected for target12/12/2026 09:00–10:30 while current12/12/2026 10:30; exact error and disabled save unchanged. Secondary screens no bottom nav. Keep 3 complete portrait frames,1536x1024, crisp readable Vietnamese. Do not invent controls.
```

# Kiểm chứng Wallta

Đối chiếu mã nguồn và bằng chứng thực thi; CI build không thay thế kiểm tra trên thiết bị. Windows chưa ký Authenticode; APK từ 0.1.2 dùng khóa phát hành cố định.

## Windows OAuth verification submission, 2026-11-30

- [Unlisted evidence video](https://www.youtube.com/watch?v=rUffgWzPl9o) (1:32) records real consent and app operation on Wallta Windows 0.1.17. It shows Google Drive folder access with `drive.readonly`, selected photo import through Google Photos Picker with `photospicker.mediaitems.readonly`, and the separate Self Pass encrypted backup flow with `drive.file`. Private account details are obscured in the edited copy.
- The same video URL was saved in Google Auth Platform Data Access for project `wallta` and sent in a reply to Google's existing OAuth verification email thread on 2026-11-30. The scopes configured there are `drive.readonly`, `photospicker.mediaitems.readonly`, `drive.file`, `openid`, and `userinfo.email`. The desktop client requests scopes for the feature used; Self Pass requests `drive.file` for its backup files.
- Only the Wallta Windows OAuth client remains in this project. The Android and Android TV clients were removed at the owner's direction; old APK Google sign-in may no longer work. Google approval is pending.

## Android Drive folder selection in 0.1.13

The installed Android APK sent the literal `pageToken=null` when opening the first folder page. Android's `JSONObject.optString` converts an explicit JSON null to the string `"null"`; the frontend intentionally sends JSON null when there is no continuation token. The native bridge now normalizes absent/null tokens to an empty first-page token and preserves real continuation tokens exactly. This applies to phone and TV, including TV connections authorized by scanning QR on another device. Existing accounts and folder selections require no migration or reauthorization.

- A regression using Android JSON on SDK 26/28 reproduced the old result (`"null"` instead of empty) before the fix. Additional coverage exercises a persisted QR connection through root, shared, nested and continuation folder requests.
- Local checks passed 150 Android tests on SDK 26/28, with four existing FileProvider tests skipped on Windows because they require Unix path separators. All 115 frontend tests, the production web build, 17 Apps Script tests, 12 release-tool tests, version validation and tracked-file privacy checks passed.
- [Android CI](https://github.com/mawta/wallta/actions/runs/42206009154) passed all **154 tests**, with zero failures or skips, and built the APK. The signed release APK was verified separately: package `app.wallta`, version `0.1.13`/versionCode `14`, minSdk `26`, and the existing release certificate. All 29 bundled web assets and the LAN page match the production sources after HTML/SVG line-ending normalization.
- Live Google consent and broker token delivery succeeded. The exact old folder request returned **HTTP 400 / Invalid Value**; changing only its first-page token to empty or omitting it returned **HTTP 200**. Root, nested, shared and real continuation-page requests succeeded. The temporary test connection was disconnected afterward.
- No physical Android TV/phone is connected for installation or remote-control acceptance testing.

## Android Google accounts and TV QR in 0.1.12

- Local verification passed **148 Android tests** on SDK 26/28, debug APK build, **115 frontend tests**, production build, **17 Apps Script protocol tests** and **12 release-tool tests**.
- Regressions cover account-first Drive persistence, multiple folders, saved/unsaved cancellation, account-bound silent renewal, promotion during renewal, corrupt selected photos, asynchronous imports, stale completion polls and replacement import preservation.
- Live Apps Script checks completed Google consent callbacks and access-token delivery for Drive and Photos. The resulting tokens successfully listed Drive folders and created/deleted a Photos Picker session. Temporary test connections were removed. A JVM smoke check ran the production Kotlin/OkHttp broker transport through pair, pending poll and cancel.
- Spec and independent quality review passed after fixing long-import recovery and cancellation races. Official APK signing certificate/package were registered as an Android OAuth client. The service's Web client secret remains in Script Properties, outside Git and the APK; the public privacy policy describes broker token storage.
- **Not validated on a physical phone or TV:** release-signed native chooser/consent, end-to-end Photos selection/import on Android, installation/upgrade, firmware wallpaper and reboot behavior. No ADB device was connected. Google verification remains pending, including homepage ownership propagation; live consent still shows the unverified-app warning.

[Signed release workflow](https://github.com/mawta/wallta/actions/runs/42202687298) · [Google setup](setup-google.md) · [Privacy policy](https://wallta.mawta.store/privacy.html).

## Google sign-in and source dialog in 0.1.11

- **172 Rust tests** (155 library and 17 behavior tests), zero failures or skips, and Windows installer build passed in [Windows CI](https://github.com/mawta/wallta/actions/runs/42193249833).
- **122 Android tests**, zero failures or skips, and APK build passed in [Android CI](https://github.com/mawta/wallta/actions/runs/42193249757).
- **110 frontend tests**, production build and **12 release-tool tests** passed. Regressions cover retrying a pending Google connection, stale poll responses, optional Advanced controls and imported Photos saving.
- Browser checks covered the imported Photos card in English/Vietnamese at desktop and 390px widths. Windows sign-in and Photos selection/import were exercised with a real account during preparation.
- Official Windows releases embed the Desktop OAuth client in native code. CI receives its JSON from an Actions secret; runtime demo files and account credentials are excluded from Git. Google verification is pending.

Native Windows release checks cover fractional picker polling, expiration, recovery after a temporary server failure and protected saved imports. Live Android/TV Google flows, real-device install/upgrade and wallpaper/reboot were not rerun for this release. [Google setup and platform differences](setup-google.md).

## Photo preview in 0.1.10

- **170 Rust tests** (153 library and 17 behavior tests) and Windows installer build passed in [Windows CI](https://github.com/mawta/wallta/actions/runs/41377320684). Tests cover saved 4K bytes/dimensions, persisted original associations, disabled sources, legacy/missing originals, identity preservation, cache clearing during an in-flight request and collection deletion.
- **122 Android tests**, zero failures or skips, and APK build passed in [Android CI](https://github.com/mawta/wallta/actions/runs/41377320657). Coverage includes bounded/EXIF-aware previews, reopen, Drive cleanup and pair retention under cache limits.
- **107 frontend tests**, production build and **12 release-tool tests** passed. Real Chromium checks covered mouse dragging, touch emulation at 390×844, keyboard/TV D-pad focus, 100% zoom and panning, English/Vietnamese labels and legacy result-only viewing. Browser images were explicit comparison fixtures, not evidence of AI image quality.
- Spec and independent code review passed. [Merged change](https://github.com/mawta/wallta/pull/8) · [Preview controls and original availability](photo-preview.md).

Real TV remote/WebView behavior, live Google credentials, installation/upgrade and wallpaper application still require device acceptance. Very large originals are bounded for viewing; saved 4K JPEGs are served at their saved size. Existing collections without original associations support result-only preview.

## Bổ sung trong 0.1.9

- Sửa bộ quét nguồn local trên Windows: tiền tố đường dẫn canonical `\\?\` được xử lý như đường dẫn file, không phải query URL. Các bộ ảnh upscale đã lưu được đọc lại sau khi cập nhật và làm mới thư viện, không cần xử lý ảnh lại.
- Regression test tạo thư mục canonical thật, kiểm tra JPG/PNG, bỏ qua metadata, giữ bộ lọc URL online và kiểm tra lưu/bật nguồn rồi mở lại engine.
- Kiểm tra trực tiếp trên Windows bằng bộ quét production: bộ ảnh đã lưu được đọc đủ 146 ảnh, không thay đổi dữ liệu.

- **154 Rust tests** và bộ cài Windows đạt trên [CI](https://github.com/mawta/wallta/actions/runs/41040937742); **111 Android tests**, 0 lỗi/skip và APK đạt trên [CI](https://github.com/mawta/wallta/actions/runs/41040937519). **94 frontend tests**, production build và **12 release-tool tests** đạt. [Bộ cài công khai, checksum và chữ ký](artifacts.md).

## Bổ sung trong 0.1.8

- React: **94 tests** và production build đạt; ngôn ngữ thiết bị, chọn/nhớ ngôn ngữ, storage bị chặn, đổi ngay khi form đang mở, giữ tên nguồn, template lỗi native và giữ chẩn đoán chưa biết.
- Trang LAN: mặc định Anh/Việt theo trình duyệt, chọn ngôn ngữ riêng; chuyển ngôn ngữ trong lúc retry không gửi lại ảnh đã thành công, giữ tên file và token URL.
- Windows: **152 Rust tests** và NSIS build đạt. Android: **111 tests** trên Linux, không lỗi/bỏ qua, APK build đạt.
- Công cụ phát hành: **12 tests**, phiên bản 0.1.8/versionCode 9, privacy và diff check đạt.
- Trình duyệt: desktop/390px Anh–Việt, nhớ lựa chọn sau reload, form Drive tiếng Anh không tràn ngang, không có console error. Spec/quality review không còn lỗi quan trọng.

[Windows CI](https://github.com/mawta/wallta/actions/runs/41038165869) · [Android CI](https://github.com/mawta/wallta/actions/runs/41038166043) · [Phát hành có chữ ký](https://github.com/mawta/wallta/actions/runs/41038816691) · [Bộ cài và checksum](artifacts.md). Chưa chạy lại cài/nâng cấp, wallpaper/reboot và OAuth có credential trên thiết bị thật cho bản giao diện này. Hộp thoại hệ thống, trang bên thứ ba, lỗi chưa biết và tên bộ ảnh đã tạo có thể giữ ngôn ngữ ban đầu.


## Bổ sung trong 0.1.7

- React: **77 tests** và production build đạt; kiểm tra desktop/390px, chọn model, chạy tất cả, điều hướng và một thanh tiến trình dưới cùng bằng native bridge giả lập, không có lỗi console.
- Windows: **152 Rust tests**, NSIS build đạt; All vượt 50 ảnh, lưu tăng dần, hủy/lỗi giữ kết quả, lọc nguồn kết quả, tiến độ, phân loại lỗi runtime, xác minh model và giới hạn xóa trong vùng app sở hữu.
- Android: **111 tests trên Linux**, không lỗi/bỏ qua; APK có chữ ký đạt. Local Windows có 4 test điều kiện nền tảng bỏ qua; Linux chạy đầy đủ. Bao gồm All 75 ảnh, 20 preview, revision, khóa trạng thái và giữ bộ ảnh legacy khi ngắt nguồn.
- Công cụ phát hành: **12 tests**, phiên bản 0.1.7/versionCode 8 và kiểm tra loại trừ tài liệu nội bộ/credential đạt.
- Tải lại đủ 5 asset công khai: SHA-256, chữ ký cập nhật Windows, APK signer/package/minSdk và 29 web asset đạt; manifest latest truy cập không đăng nhập trả về 0.1.7.
- Ba model Photo/Anime/Anime Light đã chạy runtime chính thức trên Vulkan/Radeon RX 470, fixture **16×16 → 64×64**, exit 0. Asset công khai khớp byte/SHA-256 đã pin. Chưa đo chất lượng hoặc tốc độ xử lý ảnh thật 4K.

[Windows CI](https://github.com/mawta/wallta/actions/runs/41015935942) · [Android CI](https://github.com/mawta/wallta/actions/runs/41015935937) · [Phát hành có chữ ký](https://github.com/mawta/wallta/actions/runs/41016491179) · [Bộ cài và checksum](artifacts.md). Chưa thử cài/nâng cấp và wallpaper/reboot trên thiết bị thật cho bản này; chạy runtime riêng không thay thế kiểm tra AI trong app đã cài. Không tự tiếp tục queue sau khi thoát app.

## Bổ sung trong 0.1.6

- React: 64 tests và production build đạt, gồm hiển thị/xem trước/lưu các ảnh đã hoàn thành sau khi lô lỗi; không hiện nút lưu nếu chưa có ảnh hoàn thành.
- Windows: 125 Rust tests và NSIS build đạt. Regression chạy worker thật: ảnh đầu thành công, ảnh sau lỗi, vẫn lưu được ảnh đầy đủ, giữ nguyên ảnh gốc và lưu lặp không nhân đôi nguồn. Test này đã thất bại trên mã cũ rồi đạt sau sửa.
- Android: 98 tests đạt, không bỏ qua, và build APK đạt; không thay đổi bộ xử lý native Android. AI vẫn chỉ có trên Windows.
- Công cụ phát hành: 12 tests, phiên bản 0.1.6/versionCode 7, định dạng và loại trừ tài liệu nội bộ/credential đạt.

[Windows CI](https://github.com/mawta/wallta/actions/runs/40861115633) · [Android CI](https://github.com/mawta/wallta/actions/runs/40861115566) · [Thay đổi](https://github.com/mawta/wallta/pull/4). Kiểm tra giới hạn theo mã: đã bỏ đồng hồ 30 phút của cả lô Windows, giữ đồng hồ 10 phút mỗi ảnh AI, giới hạn số ảnh/dung lượng và hủy tiến trình con. Chưa chạy một lô AI thật kéo dài hơn 30 phút hoặc nâng cấp trên thiết bị thật.

## Bổ sung trong 0.1.5

| Phạm vi | Kết quả |
|---|---|
| React/TypeScript | 62 tests và production build đạt; nhiều thư mục, giữ kết nối, tiến độ/hủy, xem trước–sau và lưu bộ ảnh 4K |
| Windows | 124 Rust tests đạt; nhiều thư mục, giới hạn ảnh, quản lý tiến trình AI và dọn kết quả tạm; NSIS build đạt |
| Android | 98 tests trên Linux đạt, không bỏ qua; nhiều thư mục, EXIF, xử lý 4K và giữ kết nối Drive khi chưa chọn thư mục |
| Công cụ phát hành | 12 tests, kiểm tra phiên bản 0.1.5/versionCode 6 và loại trừ tài liệu nội bộ/credential đạt |
| AI thực thi | Runtime/model chính thức đã xác minh SHA-256; chạy Vulkan trên Radeon RX 470, ảnh fixture 16×16 → 64×64, exit 0; chưa đo chất lượng/tốc độ ảnh 4K |

[Windows CI](https://github.com/mawta/wallta/actions/runs/40853163967) · [Android CI](https://github.com/mawta/wallta/actions/runs/40853163961) · [Thay đổi](https://github.com/mawta/wallta/pull/3). Chưa thử đầy đủ cài/nâng cấp, OAuth Google thật, thay wallpaper/reboot hoặc xử lý 4K trên điện thoại/TV thật. Chạy runtime AI riêng không thay thế kiểm thử luồng AI trong bản app đã cài.

## Bổ sung trong 0.1.3

| Phạm vi | Kết quả |
|---|---|
| React/TypeScript | 43 tests và production build đạt; lưu tài khoản Drive trước/chọn thư mục sau, bỏ phản hồi cũ, polling không bị reset, áp dụng đúng nguồn và giữ nguồn nếu áp dụng lỗi |
| Windows | 78 Rust tests và NSIS build đạt; metadata/cache theo tài khoản và lần cấp quyền, duyệt Drive, lưu nguồn chưa chọn thư mục, dọn import Photos theo tham chiếu và trạng thái phiên |
| Android | 77 tests trên Linux đạt, không bỏ qua; build APK đạt, áp dụng theo source ID |
| Phát hành | 12 tests công cụ đạt; phiên bản 0.1.3, Android versionCode 4; kiểm tra tài liệu nội bộ/credential không được theo dõi trong Git đạt |

[Windows CI](https://github.com/mawta/wallta/actions/runs/40818152582) · [Android CI](https://github.com/mawta/wallta/actions/runs/40818152579) · [Thay đổi](https://github.com/mawta/wallta/pull/1). Chưa thử OAuth bằng credential Google thật, thay wallpaper hoặc khởi động lại trên thiết bị thật. Windows Photos lưu bộ ảnh đã nhập, không tự theo dõi album; Drive ghi nhớ thư mục và đọc lại danh sách ảnh khi chạy.

## Bổ sung trong 0.1.2

| Phạm vi | Kết quả |
|---|---|
| React/TypeScript | 33 tests và production build đạt; tải/cài riêng, tiến độ, hủy, lỗi, quyền cài, không kiểm tra khi trang bị ẩn |
| Windows | 57 Rust tests và NSIS build đạt; chữ ký cập nhật có ràng buộc phiên bản, giới hạn tải, throttle và chờ lưu dữ liệu trước khi cài |
| Android | 76 tests trên Linux đạt, không bỏ qua; API 26/28 kiểm tra APK identity/signer, FileProvider, quyền cài, hủy và handoff; APK ký phát hành đạt |
| Phát hành | 12 tests công cụ đạt; tải lại năm asset công khai, xác minh checksum/chữ ký, manifest latest không cần đăng nhập |

[Commit, CI và checksum 0.1.2](artifacts-0.1.2.md). Chưa chạy nâng cấp thực trên Windows/điện thoại/TV; cần kiểm tra quyền cài, hủy trình cài, giữ dữ liệu và khởi động lại trên thiết bị.

## Bổ sung trong 0.1.1

| Phạm vi | Kết quả |
|---|---|
| React/TypeScript | 23 tests và production build đạt; chọn local, stop/accept, cleanup khi start timeout, retry upload không lặp ảnh đã báo thành công |
| Windows | 46 Rust tests đạt; upload/download TCP, truyền nhiều gói có trễ, Host/Origin/token/framing, giới hạn, expiry/cleanup, xác nhận nhận và giữ cấu hình mới nhất; NSIS build đạt |
| Android | 39 JVM tests đạt; TCP thật, giới hạn/hủy/xác nhận, container PNG/JPEG/WebP và native pixel decoding trên Robolectric SDK 26/28; APK build đạt |
| Trình duyệt LAN | Trang thật chạy bằng Java host trên loopback; gửi ảnh và tải ngược thành công, SHA-256 khớp bản gốc; đã lưu ảnh chụp trang và hướng dẫn Google |

[Commit, CI và checksum 0.1.1](artifacts-0.1.1.md). Các ca LAN qua Wi-Fi/firewall trên cặp thiết bị thật và đăng nhập Google bằng credential thật chưa được thực hiện.

## Bằng chứng nền từ bản 0.1.0

| Phạm vi | Kết quả / bằng chứng |
|---|---|
| React/TypeScript | 18 Vitest tests đạt, production Vite build đạt |
| Thao tác trình duyệt | Thêm nguồn JSON thật 2 ảnh, Next, trình chiếu/ArrowRight/Escape, lưu lịch 300 giây và tải lại đều đạt |
| Bố cục | Đã xem ảnh chụp desktop 1440×900, mobile 390×844 và TV 1920×1080; mobile không tràn ngang |
| Bàn phím/D-pad web | Đổi mục sidebar bằng mũi tên; rời input bằng Up/Down và select bằng Left/Right; focus hiển thị |
| Lỗi lưu/hủy OAuth UI | Mounted React regression tái hiện đóng lúc đang lưu, sau sửa không đóng qua nút/Escape cho tới khi xong |
| Windows native | 31 Rust tests đạt trên CI: selection/schedule/parsers/WebDAV recursive/cache ownership/offline/cancellation và OAuth PKCE/state; NSIS build thành công |
| Android native | 22 JVM tests đạt trên CI; compile Kotlin và tạo debug APK thành công, screensaver dùng native ImageView. Phần hardware cần kiểm tra bên dưới |
| Relay Laravel | 10 tests / 62 assertions đạt trên PHP 8.4, Google HTTP fake; PKCE/state, credential mã hóa, scope thư mục, refresh/disconnect, cancel và limiter riêng |
| Relay race review | Hai callback đồng thời: bên thua 410; hủy khi token exchange đang chạy: callback 410, không tạo lại pair; alias root chuyển ID chuẩn |
| Dependency audit | npm và Composer audit không tìm thấy advisory tại thời điểm chạy 27/10/2026 |

Test trước sửa đã quan sát được lỗi: pause bị chặn bởi download; preview ghi sau pause; WebDAV bỏ qua thư mục con; đóng nguồn trong lúc lưu; phản hồi Google đến sau khi đóng; relay dùng chung rate limit; chưa có cancel endpoint. Lịch sử commit và log CI giữ bằng chứng RED/GREEN. Một số test JVM Android được viết trước mã sửa nhưng không chạy được bước RED tại máy này do thiếu JDK/SDK; kết quả GREEN được kiểm tra trên CI.

Ảnh chụp, fixture và bộ cài nằm ở `output/`, được Git bỏ qua. Không dùng ảnh giả để báo số lượng thư viện; khung cảnh SVG khi chưa có ảnh được ghi rõ là minh họa. Ảnh kiểm thử được tạo từ SVG của dự án.

[Bản cài, SHA-256 và các lượt CI đã kiểm chứng](artifacts.md).

## Cần thiết bị/credential thật

- Windows 10/11: cài NSIS, thử Wallpaper API, khay hệ thống, autostart, nhiều màn hình, khóa màn hình và reboot. Test tự động không gọi thay hình nền của máy người dùng.
- Android 8+ phone: SAF/USB tháo cắm, quyền đọc sau process death, Keystore, chọn cloud Photos và import; background trong Doze/reboot; xóa nguồn khi tải chậm.
- Android TV: D-pad và Back trong WebView, menu Screensaver, DreamService qua đêm/remote exit, ảnh lớn trên TV ít RAM; kiểm tra Home wallpaper riêng cho từng firmware/launcher.
- Google: OAuth project thật, consent/refresh/revoke, quota và URL hết hạn; Photos Ambient phải được Google Partner Program chấp thuận. Chưa có project/credential trong repo.
- Relay: chạy HTTPS thật, proxy/session cookie/cache bền, hoàn tất QR từ điện thoại, TV poll và ngắt kết nối. Chưa triển khai server.
- LAN: điện thoại ↔ TV/Windows trên cùng Wi-Fi; quét QR, tải ra ảnh đã chọn, nhận và xác nhận ảnh, đổi IP, guest/AP isolation, firewall, hết hạn khi màn hình khóa. Thử ảnh lớn trên TV ít RAM.

Không có kết luận “hoạt động trên mọi TV Android 8+” khi chưa thử firmware. Một số TV cần cập nhật WebView hoặc DocumentsProvider; một số launcher không hiển thị wallpaper dù Android trả thành công.

## Lặp lại kiểm tra

```sh
npm ci
npm test -- --run
npm run build
cargo test --manifest-path src-tauri/Cargo.toml
npm run tauri -- build
node scripts/prepare-android.mjs
# JDK17 + SDK35 + Gradle8.14
cd android
gradle testDebugUnitTest assembleDebug
```

Relay riêng: `cd relay`, `composer install`, `vendor/bin/phpunit`. `.github/workflows/` là cấu hình môi trường CI có thể lặp lại. Xem thêm [các ca nghiệm thu Android](../android/README.md).

## Cài APK thử nghiệm

Bật quyền cài ứng dụng từ nguồn được chọn hoặc dùng `adb install app-debug.apk`. APK debug không phải Play Store release; các runner CI có thể dùng debug keystore khác nhau, nên có thể phải gỡ bản debug cũ trước khi cài bản từ lượt build khác. Chưa có khóa ký phát hành của chủ ứng dụng trong Git.

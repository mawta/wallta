# Cập nhật Wallta

Mở **Cài đặt → Cập nhật** để kiểm tra phiên bản, bấm **Tải bản mới**, rồi **Cài đặt**. Wallta tự kiểm tra tối đa mỗi ngày khi mở app; không tự tải hoặc cài. Bản cập nhật lấy từ [GitHub Releases công khai](https://github.com/mawta/wallta/releases/latest), không cần đăng nhập và bỏ qua bản prerelease.

Windows xác minh chữ ký bộ cài và phiên bản trước khi mở trình cài đặt. Chữ ký cập nhật không phải Authenticode; Windows vẫn có thể cảnh báo nhà phát hành chưa xác định.

## Chuyển từ 0.1.1

Cài thủ công [bản 0.1.2](https://github.com/mawta/wallta/releases/tag/v0.1.2) một lần để có chức năng cập nhật trong app.

## Publishing a release

Use the public `mawta/wallta` repository for source and release downloads. Set these repository Actions secrets: `TAURI_SIGNING_PRIVATE_KEY`, `TAURI_SIGNING_PRIVATE_KEY_PASSWORD`, and `WALLTA_GOOGLE_OAUTH_CLIENT_JSON`. Keep encrypted backups of the updater signing key and its password outside the repository; changing this key requires a migration.

Keep the application version aligned in `package.json`, both application entries in `package-lock.json`, the Wallta entries in `src-tauri/Cargo.toml` and `Cargo.lock`, and `src-tauri/tauri.conf.json`.

Run `node --test scripts/release.test.mjs` and `node scripts/release.mjs privacy`. Push an existing stable tag such as `v0.1.17`, or run **Signed stable release** with that tag. The workflow checks out the tag, runs frontend/native tests, and builds a signed Windows x64 NSIS installer. Official Windows releases require the `WALLTA_GOOGLE_OAUTH_CLIENT_JSON` Actions secret containing a Desktop app client JSON. Normal pull-request builds need no signing or Google client secrets.

After the build succeeds, the workflow verifies the Windows signature against the embedded public key, generates `latest.json` and `SHA256SUMS`, creates a draft, and uploads exactly four files: the installer, its `.sig`, `latest.json`, and `SHA256SUMS`. It downloads those assets again and verifies their inventory and contents before publishing the stable release as latest. Existing releases and assets are never overwritten. If a run leaves a draft, inspect and remove that draft before rerunning the same tag.

The manifest endpoint is [latest.json](https://github.com/mawta/wallta/releases/latest/download/latest.json). `SHA256SUMS` covers the Windows installer, its signature, and the manifest. Updater signatures authenticate Windows installers.

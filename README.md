# Wallta

Automatic wallpaper rotation for Windows. Build a collection from local folders, cloud storage, or image links, set a schedule, and bring your photos to the desktop.

[Download the latest release](https://github.com/mawta/wallta/releases/latest) · [Setup guide](docs/quick-start.md) · [Updates](docs/updating.md) · [Builds and checksums](docs/artifacts.md)

## Platforms

| Platform | Requirements and behavior |
|---|---|
| Windows | Windows 10/11 x64 with WebView2. Runs in the system tray; optional start at sign-in. |

The interface supports **English and Vietnamese**. It follows the device language by default (Vietnamese for `vi`, English otherwise). Choose System, English, or Vietnamese in **Settings → Language**; your choice is saved on the device.

## What you can do

- **Combine photo sources:** multiple folders per local, Google Drive, or WebDAV/NAS source, including supported USB storage. Direct image links and JSON image lists are supported too.
- **Transfer over Wi-Fi:** send and receive photos using a QR code or link on the same LAN. No Google key or Internet connection is needed. [Transfer guide](docs/local-transfer.md).
- **Control rotation:** shuffle through a full cycle before repeating, use sequential order, choose weekdays and overnight time windows, and set fit/fill/stretch, blurred backgrounds, cache limits, or Wi-Fi-only downloads.
- **Preview and compare:** open a library photo at fit or 100% size. Drag the Before/After divider over an upscaled photo to inspect the same area. New upscale results remember their original source. Older collections remain viewable even without original associations. [Preview guide](docs/photo-preview.md).
- **Upscale to 4K:** use Fast mode or local AI on Windows. Run all eligible photos or select individual images. Results become a separate collection; originals stay untouched. [Upscaling guide](docs/upscaling.md).
- **Import from Google Photos:** choose pictures with Google Photos Picker on Windows. Imported photos stay on your device; choose again whenever you want to replace the collection.
- **Separate Home and Lock:** choose a Home source from Overview, then open **Lock screen** to choose another source and its own automatic switch and interval. Windows applies still lock images through the system API.
- **Animated wallpapers:** add GIF, MP4 or WebM files to a source and enable **Settings → Video & GIF**. Windows plays on the primary desktop. Playback is muted and loops. The Lock tab uses a still frame.
- **Manage storage and updates:** clear regenerable cache, remove individual upscaled collections, and check for app updates in Settings.

## Install and get started

1. Open [GitHub Releases](https://github.com/mawta/wallta/releases/latest) and download the Windows x64 `.exe` installer. Downloads are public; no Wallta account is required.
2. Open **Sources**, add a local source, name it, and choose a photo folder. Add more folders or enable scanning subfolders as needed.
3. Choose **Save & apply** to show a photo immediately and enable rotation. Configure the interval, order, and display options in **Schedule & display**.
4. Enable start at sign-in if desired and keep Wallta running in the tray.

Windows may show an unknown-publisher warning: the installer has an update-verification signature but is not Authenticode-signed.

**Settings → Updates** checks for a stable release at most once a day when the app opens. Downloading and installing remain your choice. See the [update guide](docs/updating.md) and [quick start](docs/quick-start.md) for details. Most detailed user guides are currently in Vietnamese.

## 4K processing and storage

Fast mode uses Windows image resampling. Windows AI runs on your computer using a Vulkan-capable GPU and driver, without an AI API key or uploading photos to an AI service.

| Windows AI model | Best suited to | Model download |
|---|---|---:|
| Photo · RealESRGAN x4plus | Photos and general images | 33.54 MB |
| Anime · RealESRGAN x4plus anime 6B | Anime and illustrations | 8.97 MB |
| Anime Light · RealESR AnimeVideo v3 x4 | Anime and animation, smaller model | 1.25 MB |

The shared Windows runtime is **6.34 MB**, downloaded once if missing. Wallta downloads only the selected model and required runtime when you start a job, then verifies file sizes and SHA-256 checksums. Download sizes use decimal MB and exclude network overhead.

**Run all** processes a snapshot of the eligible source images; manual selection is limited to 50 images. Results preserve aspect ratio within a landscape or portrait 4K frame. Upscaling does not guarantee the detail of a native 4K photo; inspect results before applying them.

In **Settings → Storage**, clearing cache keeps saved photos and AI models. Upscaled collections can be deleted individually while preserving the source originals. See [processing limits and storage behavior](docs/upscaling.md).

<a id="nguồn-online"></a>

## Online sources

A normal web folder link does not provide a standard way to list its images. Use WebDAV or serve a JSON list at a URL:

```json
{"images":["a.jpg",{"url":"sub/b.webp","name":"Mountain evening"}]}
```

GIF, MP4 and WebM URLs are also supported in this list. Video files are limited to 128 MB and require a native codec available on the device.

Relative image URLs resolve against the JSON URL. A direct image URL also works. Wallta reads the originals and creates separate render/cache files.

## Google setup and platform limits

The Windows installer includes Wallta's Google connection configuration and opens Google's browser sign-in. Users do not enter client credentials or a service URL. Save a Drive account first and choose or change multiple folders later under **Advanced**. Google's app verification is pending, so Google may show an unverified-app warning. A [Windows verification video and submission record](docs/testing.md#windows-oauth-verification-submission-2026-11-30) documents the requested scopes and the separate Self Pass backup use. Public Drive connections using an API key and custom builds are covered in the [Google setup guide](docs/setup-google.md).

Google Photos imports create local copies of selected photos; they **do not sync an album**. See the [privacy policy](https://wallta.mawta.store/privacy.html) and [terms](https://wallta.mawta.store/terms.html).

On Windows, closing the window hides Wallta in the tray; **Quit** stops the scheduler. Device behavior, Google credentials, and LAN/firewall conditions still require real-world checks. The [verification matrix](docs/testing.md) distinguishes automated results from outstanding device acceptance tests.

## Development

The interface uses React and TypeScript. Windows uses Tauri/Rust, with a native scheduler independent of the interface. The optional Drive relay uses Laravel. Source for previously distributed Android APKs remains in this repository; their Google OAuth clients were retired on November 30, 2026, so new Google sign-ins and token renewal may fail.

```sh
npm ci
npm test -- --run
npm run dev
```

The web preview opens at `http://127.0.0.1:1420`. It does not change system wallpaper or process upscaling. Online sources need CORS support, and local folders must be selected again after reloading the page.

For a production frontend build, run `npm run build`.

**Windows:** install Rust stable, Visual Studio C++ Build Tools, and WebView2, then run:

```sh
npm run tauri -- dev
# or build the NSIS installer
npm run tauri -- build
```

The installer is written to `src-tauri/target/release/bundle/nsis/`.

See the [Android host README](android/README.md) for maintenance of previously distributed APKs and the [relay README](relay/README.md) for optional server setup. [Build records and checksums](docs/artifacts.md) document published installers.

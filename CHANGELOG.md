# Changelog

Mọi thay đổi đáng chú ý của **NOVA75 Studio** được ghi nhận tại đây.

Định dạng dựa trên [Keep a Changelog](https://keepachangelog.com/vi/1.1.0/) và tuân theo [Semantic Versioning](https://semver.org/lang/vi/).

> **Lưu ý về bản cũ:** Từ `v0.2.0`, ứng dụng chuyển hẳn sang thuần Rust (`gpui-kit` 1.1.0). Bản Tauri cuối cùng (`v0.1.1`) được lưu riêng ở git tag `v0.1.1-tauri-final`. Toàn bộ các phiên bản đều chủ đích **không** tích hợp chức năng cập nhật firmware (`firmware/SI-2886...exe`) để tránh rủi ro brick bàn phím.

## [Unreleased]

### Sửa lỗi

- Kiểm tra `is_ascii()` trước khi cắt cặp ký tự hex trong `parse_hex_rgb()` (`crates/nova75-core/src/protocol/lighting.rs`), ngăn panic khi chuỗi màu RGB chứa ký tự non-ASCII.

### Thay đổi

- Tách `protocol.rs` thành các submodule theo tính năng dưới `crates/nova75-core/src/protocol/` (`connection.rs`, `keymap.rs`, `lighting.rs`, `macros.rs`, `settings.rs`, `tft.rs`, `mod.rs`, `tests.rs`).
- Tách `hid_transport.rs` thành các submodule theo trách nhiệm dưới `crates/nova75-core/src/hid_transport/` (`connection.rs`, `interfaces.rs`, `reports.rs`, `polling.rs`, `keymap.rs`, `lighting.rs`, `macros.rs`, `music.rs`, `settings.rs`, `tft.rs`, `mod.rs`, `tests.rs`).
- Cô lập luồng tiến trình upload TFT, truyền dữ liệu USB bulk và logic thích ứng ACK timeout; đặt tên tường minh cho các hằng số khoảng thời gian polling HID và ngưỡng ACK TFT (`INITIAL_ACK_MISS_LIMIT`, `ACK_TIMEOUT_MS`, `SHORT_ACK_TIMEOUT_MS`, `VENDOR_EVENT_TIMEOUT_MS`).
- Làm gọn logic dò tìm interface HID và khớp report; chuẩn hoá định dạng mã nguồn Rust bằng `rustfmt` (bao gồm `crates/nova75-core/src/state.rs`).
- Mở rộng bộ kiểm thử hồi quy cho `crates/nova75-core`: kiểm chứng layout byte gói tin USB/2.4G, feature report, buffer Per-Key persistent/realtime, căn chỉnh trang macro trên cả hai transport, header/padding/slot màn hình TFT, kiểm tra chuỗi hex non-ASCII, mock transport USB/2.4G (chặn TFT trên 2.4G) và tương thích ngược `store.json` dạng `camelCase` khi lược bỏ các trường tuỳ chọn.
- Bổ sung tài liệu thuật ngữ và kiến trúc: `GLOSSARY.md`, `docs/architecture.md`, `docs/coding-standards.md`, `docs/testing.md` và `docs/adr/0001-device-bridge.md` (các bản vá frontend React/Tauri cũ không còn áp dụng đã được lược bỏ khi tích hợp vào nhánh GPUI thuần Rust).

## [0.2.0] - 2026-12-26

### Thêm mới

- Viết lại hoàn toàn ứng dụng desktop bằng **thuần Rust + `gpui-kit` 1.1.0** (Direct3D 11 native GPU, không còn cần WebView2 hay Node.js), tổ chức thành Cargo workspace gồm `crates/nova75-core` và `crates/nova75-gpui` (`nova75-studio.exe`).
- Hoàn thiện đủ **9/9 màn hình** trên giao diện GPU native:
  - **Đèn nền RGB (20 chế độ):** bàn phím ảo GPU 60 FPS tự co giãn theo cửa sổ, hover xem thử chưa áp dụng, click lưu xuống phím (debounce 50 ms).
  - **Per-Key RGB (`0x80`):** click/kéo tô màu từng phím, tẩy, màu gần đây, tô/xoá toàn bộ, đọc màu từ phím (`0xF5`), stream realtime USB (`0x20`), lưu bộ nhớ (`0x23` / `0x14`).
  - **Remap phím & Fn Layer:** lớp Top/Fn, ô tìm nhanh (`Input`), hỗ trợ Default, Disable, Key/Combo + Modifier, Macro (+ play mode & loop count), Mouse, Media, Windows Shortcut và Extended Consumer.
  - **Macro Manager:** ghi chuỗi phím trực tiếp qua `FocusHandle` (`Esc` dừng), thêm thủ công, chỉnh delay `±10 ms`, đổi thứ tự, theo dõi dung lượng (`0x0A8C` USB / `0x0E10` 2.4G).
  - **Màn hình TFT 1.14" (240×135):** chọn file hoặc kéo thả GIF/PNG/JPG/WebP (tối đa 107 frame), Cover/Fit không mất nét, chỉnh FPS/delay từng frame, rút gọn ½ frame, cắt sau frame hiện tại, cọ vẽ/tẩy, đồng bộ giờ máy, modal tiến trình khoá tương tác và chặn đóng cửa sổ / Quit Tray khi đang truyền.
  - **Nháy theo nhạc (Music Rhythm):** bắt âm thanh hệ thống Windows (WASAPI loopback) xuất 15 cột phổ RGB trực tiếp trên bàn phím ảo, có giả lập sóng trong Mock Mode.
  - **Hồ sơ (Profiles):** tạo, đổi tên, kích hoạt, nhân bản, xoá, Import/Export JSON qua hộp thoại file native và đồng bộ toàn bộ cấu hình xuống phím.
  - **Cài đặt:** giao diện Studio Original (Tối/Sáng/Hệ thống, 6 màu nhấn, thu gọn sidebar), VI/EN, Debounce Lv1–5, tự ngủ Wireless, khoá `Win` / `Alt+F4` / `Alt+Tab`, Fn mode, Factory Reset có xác nhận và Mock Mode USB/2.4G.
  - **Chẩn đoán HID:** liệt kê interface kèm `HidP_GetCaps` (`[In/Out/Feat]`), 3 probe an toàn (pin `0x20`, đọc màu `0xF5`, đồng bộ giờ TFT) và log gói tin hex.
- Thêm trình cập nhật tự động thuần Rust (`updater.rs`) dùng **Windows WinHTTP** (TLS & proxy hệ thống) và xác minh chữ ký **`minisign`** qua manifest `latest.json`.
- Thêm bộ cài **NSIS per-user** (`installer/nova75-studio.nsi`, `NOVA75-Studio_v0.2.0_x64-setup.exe`) hỗ trợ tiếng Anh/Tiếng Việt và tự đóng tiến trình đang chạy trước khi cài đặt, kèm bản portable (`NOVA75-Studio_v0.2.0_x64-portable.exe`).
- Hỗ trợ cờ khởi động `--minimized` khi chạy cùng Windows để mở thẳng vào System Tray.
- Nhúng icon và metadata phiên bản Windows (`ProductName`, `FileDescription`, `OriginalFilename`, `InternalName`) qua `tauri-winres` trong `build.rs`, đồng thời giữ `/STACK:16777216` trên MSVC cho `gpui-component`.

### Thay đổi

- Giảm mạnh mức tiêu thụ tài nguyên ở bản `--release` so với Tauri `v0.1.1` (đo tuần tự trên Windows 12 luồng, cùng `store.json` chế độ RGB động `11`, Tauri tính cả cây 7 tiến trình gồm `msedgewebview2.exe`):
  - Số tiến trình: `7` → `1`.
  - RAM preview RGB (Working Set): `515.45 MB` → `86.07 MB` (**↓ 6.0×**).
  - CPU preview RGB (% 1 core / tổng 12T): `102.07% / 8.51%` → `14.57% / 1.21%` (**↓ 7.0×**).
  - RAM treo Tray (Working Set): `531.78 MB` → `85.10 MB` (**↓ 6.2×**).
  - CPU treo Tray (% 1 core / tổng 12T): `3.90% / 0.33%` → `1.04% / 0.09%` (**↓ 3.8×**).
- Bật profile tối ưu cho bản phát hành (`opt-level = 3`, `lto = "thin"`, `strip = "symbols"`, `codegen-units = 1`).
- Giữ nguyên định dạng lưu cấu hình `%APPDATA%\nova75-studio\store.json` để tương thích ngược với `v0.1.1`; tách riêng tuỳ chọn giao diện sang `%APPDATA%\nova75-studio\gpui-appearance.json`.
- Chuyển icon sang `assets/icons/`, cập nhật CI/Release workflow sang Cargo workspace thuần Rust + `makensis` + `minisign` + `latest.json` + `SHA256SUMS.txt` (không còn phát hành file `.msi`).
- Thống nhất tên cửa sổ, tooltip System Tray và single-instance mutex (`Local\NOVA75_Studio_SingleInstance`); cập nhật placeholder `Input` song ngữ VI/EN và gỡ phụ thuộc `thiserror` không còn dùng.

### Sửa lỗi

- Cải thiện bố cục responsive trên shell, canvas bàn phím ảo và cả 9 màn hình (bao gồm card tham số wrap full-width trong `views/lighting.rs`).
- Sửa nút điều khiển `TitleBar` không bị vùng kéo cửa sổ Windows (`HTCAPTION`) nuốt click và căn giữa icon chuẩn khi thu gọn sidebar.
- Đồng bộ lại trạng thái các ô nhập (`macro_active_id`, `profile_rename_input`, `macro_name_input`) khi Import JSON hoặc đổi hồ sơ từ System Tray (`pending_input_sync`).
- Debounce thao tác lưu đĩa 250 ms khi tô màu Per-Key RGB để tránh ghi file liên tục.
- Sửa `halve_frame_count` trong `tft_media.rs` tránh nhân đôi delay của frame lẻ cuối cùng.

### Loại bỏ

- Gỡ bỏ hoàn toàn mã nguồn Tauri / React / Node.js khỏi nhánh chính (bản chụp Tauri `v0.1.1` được bảo lưu tại git tag `v0.1.1-tauri-final`).
- Chủ đích không tích hợp chức năng cập nhật firmware (`firmware/SI-2886...exe`).

## [0.1.1] - 2026-12-23

### Thêm mới

- Tích hợp kiểm tra và cài đặt cập nhật tự động qua `tauri-plugin-updater` / `@tauri-apps/plugin-updater`; bổ sung tạo chữ ký `.sig`, `latest.json` và phát hành Draft Release sang kho phát hành công khai `teddythinh/nova75-studio-releases` (fallback về repo nguồn nếu chưa cấu hình token phát hành).
- Tự động phát hiện cắm/rút nóng thiết bị (`auto_poll_hotplug`) mỗi 2 giây (bỏ qua khi bật Mock Mode hoặc đang upload TFT).
- Giới hạn chỉ chạy một instance duy nhất trên Windows bằng named mutex (`Local\NOVA75_Studio_SingleInstance`) và tự đưa cửa sổ hiện có lên phía trước.
- Chuyển menu System Tray sang động và song ngữ VI/EN (`rebuild_tray_menu`), tự dựng lại khi đổi ngôn ngữ hoặc cập nhật hồ sơ.
- Thêm React `ErrorBoundary` để bắt lỗi render giao diện và cung cấp thao tác khôi phục.

### Bảo mật

- Bật Content Security Policy (CSP) chặt chẽ trong `tauri.conf.json` (`default-src 'self'`, giới hạn `connect-src`, `object-src 'none'`, `base-uri 'self'`) thay thế `csp: null`.
- Bật tạo artifact cập nhật có chữ ký `minisign` (`createUpdaterArtifacts: true`) và chỉ cấp quyền `updater:default` tối thiểu.

### Sửa lỗi

- Ghi `store.json` theo cơ chế atomic (ghi file `.tmp` rồi đổi tên, có fallback khi file tạm khoá trên Windows) và sao lưu cấu hình không đọc được sang `.json.bak` thay vì âm thầm ghi đè.
- Giải phóng con trỏ định dạng âm thanh WASAPI qua `CoTaskMemFree` (`MixFormatGuard`), xử lý lỗi mất thiết bị âm thanh (`AUDCLNT_E_DEVICE_INVALIDATED`) và chặn gửi frame nhạc / stream RGB realtime khi đang upload TFT.
- Chuẩn hoá dấu cách thành dấu chấm trong tên file asset release (`.exe`, `.msi`, `.sig`) để khớp trực tiếp URL trong `latest.json` (cập nhật áp dụng cho pipeline đóng gói ngay sau thẻ `v0.1.1`).

### Thay đổi

- Nâng cấp các GitHub Actions lên major tương thích Node 24 (`actions/checkout@v7`, `pnpm/action-setup@v6`, `actions/setup-node@v7`, `softprops/action-gh-release@v3`).
- Mở rộng bước xác minh phiên bản trong release workflow để đối chiếu cả tag, `package.json`, `src-tauri/tauri.conf.json` và `src-tauri/Cargo.toml`.
- Viết lại `README.md` với hướng dẫn đầy đủ về sản phẩm, phần cứng, xác minh SHA-256 và quy trình CI/CD.

## [0.1.0] - 2026-12-23

### Thêm mới

- Phát hành phiên bản đầu tiên của **NOVA75 Studio** dựa trên **Tauri v2 + React + TypeScript + Rust (`hidapi` & Windows WASAPI loopback)**.
- Đầy đủ 9 màn hình chức năng: Đèn nền RGB (20 chế độ + live preview), Per-Key RGB (`0x80`), Remap phím & Fn Layer, Macro Manager, Màn hình TFT 1.14" (240×135, USB wired, GIF/PNG/JPEG/WebP tối đa 107 frame, RGB565 Little-Endian `1 tick = 2ms`, modal tiến trình chặn thoát khi đang tải, đồng bộ giờ), Nháy theo nhạc (WASAPI loopback 15 cột phổ), Hồ sơ (Profiles + Import/Export JSON), Cài đặt hệ thống (Debounce Lv1–5, Sleep Time Wireless, khoá `Win` / `Alt+F4` / `Alt+Tab`, Fn mode, Reset mặc định) và Chẩn đoán HID (`HidP_GetCaps`, log gói tin hex).
- Hỗ trợ giao diện song ngữ Tiếng Việt (mặc định) / English, System Tray (đổi hồ sơ nhanh, bật/tắt Music Rhythm), tuỳ chọn khởi động cùng Windows và Mock Mode USB / 2.4G.
- Chủ đích không tích hợp chức năng cập nhật firmware (`firmware/SI-2886...exe`) để tránh rủi ro brick bàn phím.
- Bổ sung tài liệu ban đầu (`docs/design-spec.md`, `docs/hid-protocol.md`) và bộ unit test giao thức Rust (`src-tauri/src/protocol.rs`).
- Thiết lập workflow CI Windows và Draft Release tự động (build bộ cài NSIS `.exe`, `.msi`, bản portable và tạo `SHA256SUMS.txt`).

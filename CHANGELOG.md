# Changelog

Mọi thay đổi đáng chú ý của **NOVA75 Studio** được ghi nhận tại đây.

Định dạng dựa trên [Keep a Changelog](https://keepachangelog.com/vi/1.1.0/) và tuân theo [Semantic Versioning](https://semver.org/lang/vi/).

> **Lưu ý về bản cũ:** Từ `v0.2.0`, ứng dụng chuyển hẳn sang thuần Rust (`gpui-kit`). Bản Tauri cuối cùng (`v0.1.1`) được lưu riêng ở git tag `v0.1.1-tauri-final`. Toàn bộ các phiên bản đều chủ đích **không** tích hợp chức năng cập nhật firmware (`firmware/SI-2886...exe`) để tránh rủi ro brick bàn phím.

## [Unreleased]

## [0.4.0] - 2027-01-01

*Bản phát hành công khai tiếp theo sau `v0.3.0` (gộp luôn bản nháp `v0.3.1` chưa phát hành).*

### Điểm nổi bật

- **Giao diện mới Bento × Windows 11 Fluent 2:** bỏ thanh bên, Trang chính 3 hàng gọn trong 1 màn hình, hỗ trợ nền kính **Mica**, Chế độ chơi game 1 chạm và Popover chọn Hồ sơ.
- **Lối tắt ứng dụng (`Driver Shortcuts`):** gán phím để mở ứng dụng, mở web, gõ nhanh tiếng Việt không đè Clipboard, hoặc đổi hồ sơ.
- **Sakura Edition trọn vẹn:** thêm con trỏ chuột Sakura (DPI 1x/2x), âm thanh nhấn SFX kèm thanh âm lượng và hiệu ứng lấp lánh khi bấm.
- **Nhẹ hơn nữa khi chạy nền:** RAM preview giảm còn **`76 MB`** (`71 MB` khi treo tray), CPU treo tray còn **`0.15%`**.
- **Sửa lỗi & thân thiện hơn:** chuẩn hoá LED 13/14, đọc màu Per-Key `0xF5`, màu sóng Nháy theo nhạc USB, thanh dung lượng Macro 2.4G và Việt hoá toàn bộ thông báo lỗi.

### Thêm mới

- **Giao diện Bento Control Center × Windows 11 Fluent 2:**
  - Thiết kế lại hoàn toàn không còn thanh bên cố định, mở đầu bằng **Trang chính (`Home`)** dạng lưới Bento 3 hàng gọn trong khung `1240×820` (bàn phím nổi 2.5D, trạng thái/pin, bật/tắt đèn & gợi ý nhanh, Màn hình nhỏ, Nháy theo nhạc, **Chế độ chơi game 1 chạm**, Phím & Phím tắt, Hồ sơ & Giao diện) cùng 4 trang chuyên sâu quay lại bằng `← Trang chính`.
  - Hỗ trợ nền kính **Windows 11 Mica** (`useMica: true` mặc định trên Studio Original, có công tắc tắt về Warm Matte đặc), phông **Segoe UI Variable Text**, màu nhấn mặc định **Cobalt**, chuyển trang mượt 160 ms, **Popover chọn Hồ sơ** ngay thanh tiêu đề, **4 tab ngang Cài đặt**, thanh nổi **Có thay đổi chưa lưu** thống nhất (`Huỷ` / `Lưu vào bàn phím`), và viết lại toàn bộ câu chữ song ngữ VI/EN thân thiện cho người dùng phổ thông.
- **Lối tắt ứng dụng — Driver Shortcuts (`05 A6 <id>`):**
  - Tạo tới 253 lối tắt lưu cục bộ trên máy với 4 hành động (**Mở ứng dụng**, **Mở trang web** `http://`/`https://`, **Gõ nhanh Unicode** tới 500 ký tự không ghi đè Clipboard/Win+V, và **Đổi hồ sơ** có chặn khi đang gửi TFT), kèm nút **Thử chạy**, tìm kiếm nhanh ngay trong **Đổi phím**, cooldown `250 ms/ID`, và nút **Giả lập `05 A6`** trong Chẩn đoán (Mock Mode).
- **Hoàn thiện 3 tính năng mở rộng Sakura Edition trên thuần Rust GPUI** (mặc định tắt, lưu trong `gpui-sakura.json`):
  - **Con trỏ chuột Sakura (`sakura_cursor.rs`):** Win32 `HCURSOR` gốc tự chọn `1x`/`2x` theo DPI từ 4 PNG supersampled, giữ nguyên con trỏ soạn thảo và resize viền.
  - **Âm thanh nhấn SFX (`sakura_sfx.rs`):** tổng hợp 4 WAV 16-bit PCM mono (`Pop`, `Chime`, `Theme`, `Squirrel`) trong RAM phát qua Win32 `PlaySoundW`, kèm thanh trượt âm lượng `0..=100%` (mặc định `25%`) và phản ứng SFX khi bấm Hazel ở cả Trang chính lẫn trang con.
  - **Lấp lánh khi bấm (`sakura_art.rs`):** overlay tia `✦` thuần GPUI tự dừng khi tắt hoặc bật giảm chuyển động.
- **Tối ưu hiệu năng chạy nền (`app/workers.rs`):** tách hai worker bền bỉ (`StoreWorker` debounce/retry ghi đĩa, `HidWorker` gom lệnh đèn/stream), đánh thức UI theo sự kiện qua `async-channel` và ticker thích ứng — giảm RAM từ `86 MB` xuống **`76 MB`** (`71 MB` khi treo tray) và giảm CPU treo tray từ `1.04%` xuống **`0.15%` (1 nhân)**.
- **Việt hoá toàn bộ thông báo lỗi kỹ thuật (`i18n::localize_error`):** chuyển các thông báo lỗi từ trình cập nhật, nhập/xuất hồ sơ, giải mã ảnh/GIF TFT, lưu cấu hình và truyền HID/2.4G sang tiếng Việt/tiếng Anh rõ ràng cho người dùng cuối, kèm bản địa hoá tiêu đề hộp thoại chọn tệp.

### Sửa lỗi

- **Sửa ngược nhãn và preview giữa chế độ LED 13 (`Launch` / `Phóng tia`) và 14 (`Explode` / `Bùng nổ`)** cho khớp firmware thật trên cả **USB có dây** và **2.4G**.
- **Sửa lỗi đọc màu Per-Key `0xF5` trên USB (`0C45:800A`):** bỏ qua gói ACK echo đầu tiên, đọc đủ 9 trang kế tiếp (`576B`, 139 key colors `idx 1..139`), đã xác minh live trên bàn phím thật.
- **Sửa Nháy theo nhạc qua USB có dây bỏ qua màu sóng (`fore_mode`):** dùng chung `rgb_engine::music_bar_color` giữa preview bàn phím ảo và luồng USB `0x20`, giúp đủ 5 bảng màu hiển thị đúng trên phím thật.
- **Sửa chế độ Dùng thử USB (`MockUsb`) hiện nhầm badge `"Cắm dây USB"`** trên Trang chính thay vì `"Thử nghiệm · USB"`.
- **Cách ly WASAPI khi bật Nháy theo nhạc ở Chế độ dùng thử (Mock Mode):** không còn mở luồng thu âm Windows thật gây tự tắt Music trên máy không có loa/thiết bị phát.
- **Sửa thanh dung lượng Macro trên 2.4G khớp đúng trần `0x0E00` (`3,182B` payload sau 400B bảng chỉ mục + 8B/macro + trailer)**, tránh tình trạng thanh báo chưa đầy nhưng lưu xuống phím bị lỗi vượt bộ nhớ.
- **Sửa crash re-entrant trên `KeyboardCanvas`** khi bấm/kéo phím bằng cách trì hoãn callback qua `window.defer`.
- **Hoàn thiện UX nhỏ:** đổi nút mở trang tải về sang Win32 `ShellExecuteW` (hết nháy cửa sổ CMD đen), cập nhật ngay nhãn Driver Shortcut trên bàn phím ảo khi đổi ngôn ngữ VI↔EN, chuẩn hoá tên tệp xuất hồ sơ tiếng Việt (`"Mặc định"` → `mac-dinh.nova75.json`), bổ sung giới hạn phòng thủ `107` khung hình khi thêm/nhân bản frame TFT, sửa câu ước lượng thời gian gửi TFT, và chuyển Toast lên `root` tránh đè nút khi cuộn.

### Thay đổi

- Bổ sung thông tin `CompanyName` và `LegalCopyright` cho file chạy Windows trong `crates/nova75-gpui/build.rs`, đồng bộ phiên bản mặc định trong `installer/nova75-studio.nsi` lên `0.4.0`.
- Dọn 35 chuỗi `Strings` dư thừa (bật kiểm tra dead code tại thời điểm biên dịch cho `i18n.rs`), bỏ nhúng 2 file `.svg` không dùng ở runtime khỏi binary release (giữ nguồn vector trong `assets/sakura/`), và bỏ `AppDataSnapshot` / `AudioEngine::toggle` không còn sử dụng.
- Bổ sung log `RX` chẩn đoán cho `query_battery`, `read_per_key_colors`, `sync_tft_time`, và ghi nhận đầy đủ kết quả xác minh phần cứng thật vào `docs/hid-protocol.md`.
- Tối ưu CI bỏ qua build Rust với các PR chỉ sửa tài liệu, làm gọn `README.md` cho người dùng cuối kèm mục FAQ/xử lý nhanh, và đồng bộ toàn bộ tài liệu workspace.

## [0.3.1] - 2026-12-28 *(Draft nội bộ — đã gộp vào `v0.4.0`)*

### Sửa lỗi

- Hiển thị icon sạc (`BatteryCharging`) không kèm dấu `—` khi kết nối **USB có dây** (`Usb` / `MockUsb`), giữ nguyên icon mức pin + `%` trên **2.4G** và dấu `—` khi ngắt kết nối (`crates/nova75-gpui/src/app/poller.rs`, `app/mod.rs`).

### Thay đổi

- Nâng cấp phụ thuộc workspace: `gpui-kit 1.2.0`, `tray-icon 0.29`, `parking_lot 0.13`, `windows 0.101`, và `minisign 2.0.1` trong `.github/workflows/release.yml` (tìm đúng `x86_64/minisign.exe`).
- Cập nhật nhãn phiên bản UI chân sidebar sang `GPUI Kit 1.2` (`crates/nova75-gpui/src/app/mod.rs`).
- Ghi nhận kết quả phân tích tĩnh `DeviceDriver.exe` xác nhận USB có dây không đọc `% pin` hay cờ sạc trong `docs/hid-protocol.md` (không gửi thử `0x04 20` trên USB vì trùng opcode Realtime/Music).

## [0.3.0] - 2026-12-28

### Thêm mới

- Port **Sakura Edition** lên thuần Rust GPUI (`gpui-kit` 1.1.0), lưu tách riêng ở `%APPDATA%\nova75-studio\gpui-sakura.json` (`sync_all` + `.json.prev`), không bao giờ làm thay đổi hồ sơ đang chọn hay đèn nền trong `store.json`:
  - Hai bảng màu gốc **Sakura Milk** và **Sakura Midnight** (kèm chế độ **Hệ thống**), tint vỏ/plate/keycap/núm/TFT và ánh sáng nền quanh bàn phím ảo (`KeyboardCanvas`).
  - Nhúng sẵn toàn bộ **16 asset Sakura (`773.1 KB`)** vào `assets/sakura/` qua `include_bytes!` để giữ bản portable 1 file duy nhất.
  - **Linh vật Hazel** vẽ vector thuần GPUI (`PathBuilder` trong `sakura_art.rs`) với phụ kiện theo màn (nơ Milk / mũ ngủ Midnight, kính Macro, tai nghe Music, mũ nồi TFT) và phản ứng nảy khi bấm, kèm lớp **cánh hoa rơi** (`Tắt` / `Ít` / `Nhiều`, tự dừng khi ẩn xuống tray hoặc bật giảm chuyển động).
  - **7 bảng màu Per-Key** (xem trước dạng draft, không tự ghi `store.json` hay stream USB `0x20`, chỉ lưu khi bấm **Lưu xuống phím** hoặc **Hủy**).
  - **Thư viện 7 GIF TFT cục bộ** (`240×135`, 24 frame mỗi GIF) có hộp thoại xác nhận trước khi thay frame đang mở và giữ nguyên giới hạn upload qua USB.
  - Bổ sung 31 chuỗi song ngữ VI/EN cho Sakura Edition trong `crates/nova75-gpui/src/i18n.rs`. *(Lược bỏ có chủ đích ở v1 GPUI: con trỏ tuỳ chỉnh và âm thanh click.)*

### Sửa lỗi

- `crates/nova75-core`: lọc `DONGLE_PID` (`0x024F`) cùng `DONGLE_VID` (`0x05AC`) trong `list_interfaces` tránh hiện nhầm thiết bị Apple khác; cho phép `auto_poll_hotplug` thoát Mock Mode sạch khi tắt `mock_mode`; so sánh layer `"fn"` không phân biệt hoa/thường; bỏ nhánh chết `display_name` trong `keymap.rs`; phân biệt chuẩn `i32` PCM / `f32` IEEE float trong `WAVEFORMATEXTENSIBLE` (dùng `read_unaligned`) và bắt thêm `AUDCLNT_E_SERVICE_NOT_RUNNING` / `AUDCLNT_E_RESOURCES_INVALIDATED` trong `audio.rs`.
- `crates/nova75-gpui`: `TrayAction::SwitchProfile` đồng bộ `lighting` (hoặc `per_key_colors` khi `mode == 128`) + `settings`; debounce lưu `store.json` 250 ms cho `perkey_paint_key`, `macro_rename_active` và `profile_rename_active` (tự flush khi đổi tab/macro, Quit Tray, `UpdateReady`); nâng `theme::save_appearance_to` lên `sync_all` + `.json.prev`; dùng giới hạn macro `0x0A8C` khi ngắt kết nối kèm cảnh báo màu đỏ khi vượt dung lượng; nhận `&Path` và đặt tường minh `WINHTTP_OPTION_REDIRECT_POLICY_DISALLOW_HTTPS_TO_HTTP` trong `updater.rs`.

### Thay đổi

- Tách `crates/nova75-gpui/src/app.rs` (`2.936` dòng) thành 9 submodule dưới `crates/nova75-gpui/src/app/` (`mod.rs`, `state.rs`, `profiles.rs`, `tft.rs`, `poller.rs`, `macros.rs`, `lighting.rs`, `updater.rs`, `keymap.rs`).
- Mở rộng unit test toàn workspace lên **59/59 pass** (`nova75-core`: 32, `nova75-studio`: 27); bản release đạt **`30.57 MB` (`32,052,736` bytes)** (`+1.96 MB` so với `28.61 MB` sau khi nhúng `773.1 KB` asset Sakura).
- Đồng bộ `docs/sakura.md`, `docs/architecture.md`, `docs/gpui-poc.md`, `docs/coding-standards.md`, `docs/testing.md`, `AGENTS.md` và `README.md` theo `v0.3.0`.

## [0.2.1] - 2026-12-27

### Bảo mật

- Siết chặt `is_allowed_download_url` trong `crates/nova75-gpui/src/updater.rs` (cắt cả `?` lẫn `#`, chặn `\`, segment `..`, `%2e%2e`, và prefix trần không có đường dẫn con); thêm `installer_filename` fallback `"update"` và ghi rõ chính sách redirect mặc định của WinHTTP (`WINHTTP_OPTION_REDIRECT_POLICY_DISALLOW_HTTPS_TO_HTTP`).

### Sửa lỗi

- Kiểm tra `is_ascii()` trước khi cắt cặp ký tự hex trong `parse_hex_rgb()` (`protocol/lighting.rs`) và `hex_to_rgb()` (`lighting_modes.rs`), ngăn panic khi chuỗi màu RGB chứa ký tự non-ASCII.
- Sửa hiển thị và lấy mẫu pin 2.4G: thay icon `BatteryCharging` cứng ở thanh tiêu đề bằng icon theo mức pin thực tế (`Battery`, `BatteryWarning`, `BatteryLow`, `BatteryMedium`, `BatteryFull`), đổi icon nút probe pin sang `Battery`, và query pin ngay lúc khởi động / chuyển sang `2.4G` / sau `rescan` (backoff `2s` khi chưa có số, `15s` khi đã có % pin).
- Bổ sung feature Windows `Win32_System_Com_StructuredStorage` và `Win32_System_Variant` cho `nova75-core/Cargo.toml` để biên dịch độc lập (`-p nova75-core`), sửa 2 lỗi `clippy` (`Default for HidManager`, `f32` `43758.547` trong `rgb_engine.rs`).
- Củng cố `nova75-core`: fallback `active_profile_id` trong `load_store_from`, tạo thư mục cha / `sync_all` / hoán đổi `.json.prev` trong `save_store_to`, sửa khoảng trắng thừa của `fmt_hex` (`max == 0`), mã hoá UTF-16 trong `apply_windows_autostart`; thêm `generation` guard, sửa `CoUninitialize` và kiểm tra biên/NaN trong `audio.rs`; xoá handle USB cũ trước khi fallback 2.4G; hiển thị đủ modifier phải trong `format_key_combo_label`; xác thực chữ số ASCII cho phím F; chặn `block_align == 0` trong `protocol/macros.rs`.
- Củng cố `nova75-gpui`: ẩn/chặn mở màn TFT khi kết nối không có màn hình, thêm `.occlude()` và chặn kéo-thả / load / `UpdateReady` khi đang upload TFT, đồng bộ fallback `active_profile_id` ở System Tray/`profiles_snapshot` và reset cờ confirm, trả `Result` + báo toast lỗi lưu `gpui-appearance.json`/`store.json`, sửa cắt cụt `u16` độ trễ trong `macro_record_event`, và chặn NaN/bán kính âm trong `paint_circle`.

### Thay đổi

- Tách `protocol.rs` và `hid_transport.rs` thành các submodule theo tính năng/trách nhiệm; cô lập luồng tiến trình upload TFT, USB bulk và thích ứng ACK timeout; đặt tên hằng số polling HID và ngưỡng ACK TFT.
- Bổ sung `cargo fmt --all -- --check` và `cargo clippy --workspace --all-targets -- -D warnings` vào `.github/workflows/ci.yml`; định dạng `rustfmt` và xử lý sạch cảnh báo `clippy` toàn workspace.
- Mở rộng bộ unit test toàn workspace lên **42/42 pass** (`nova75-core`: 26, `nova75-studio`: 16) bao gồm hồi quy byte gói tin USB/2.4G, mock transport, `store.json` `camelCase`, `audio`, `state`, `tft_media`, `theme`, `i18n`, `updater` và polling/icon pin.
- Đồng bộ `GLOSSARY.md`, `AGENTS.md`, `README.md`, `docs/architecture.md`, `docs/coding-standards.md`, `docs/testing.md`, `docs/gpui-poc.md`, `docs/adr/0001-device-bridge.md` (superseded bởi GPUI `v0.2.0`), và thêm ghi chú lịch sử `v0.1.1-tauri-final` trên `docs/design-spec.md`, `docs/ui-redesign.md`, `docs/sakura.md`.
- Xác minh live trên phần cứng thật cho cả **2.4G Dongle (`05AC:024F`)** và **USB có dây (`0C45:800A`)** (bản release **28.61 MB** với `lto = "thin"` + `strip = "symbols"`; chủ đích bỏ qua Factory Reset).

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

# NOVA75 Studio — Releases

Trang phân phối công khai và feed cập nhật tự động (`latest.json`) cho **NOVA75 Studio** — trình điều khiển desktop **thuần Rust** (`gpui-kit` 1.2.0, không cần WebView2 / Node.js) dành cho bàn phím cơ **AULA NOVA75** trên Windows 10/11 (x64).

> Mã nguồn ứng dụng được quản lý riêng (private). Toàn bộ file cài đặt và chữ ký updater tại đây đều được **build tự động bởi GitHub Actions** từ mã nguồn gốc.

![NOVA75 Studio v0.4.0 — Trang chính Bento Dark Mica](screenshots/v040-home-dark.png)

## Tải xuống

Vào mục **[Releases](https://github.com/teddythinh/nova75-studio-releases/releases/latest)** để tải bản mới nhất (**`v0.4.0`**):

- `NOVA75-Studio_v<ver>_x64-setup.exe` — Bộ cài **NSIS** per-user (**khuyên dùng**, hỗ trợ auto-update)
- `NOVA75-Studio_v<ver>_x64-portable.exe` — Bản portable chạy liền (không cần cài)
- `NOVA75-Studio_v<ver>_x64-setup.exe.sig` — Chữ ký `minisign` cho bộ cài NSIS
- `latest.json` — Metadata dành cho trình auto-updater thuần Rust (`WinHTTP` + `minisign`)
- `SHA256SUMS.txt` — Mã băm SHA-256 để xác minh tính toàn vẹn
- `CHANGELOG.md` — Lịch sử thay đổi (xem trực tiếp tại [CHANGELOG.md](CHANGELOG.md) hoặc trong release assets)

> **Lưu ý về phiên bản cũ:** Từ `v0.2.0`, ứng dụng chuyển hẳn sang GPUI Kit thuần Rust và không còn phát hành bộ cài `.msi`. Bản Tauri cuối cùng (`v0.1.1`) vẫn có thể xem trong mục Releases với định dạng tên cũ.

## Điểm nổi bật (`v0.4.0`)

- **Giao diện Bento Control Center × Windows 11 Fluent 2:** mở đầu bằng Trang chính 3 hàng gọn trong 1 màn hình, nền kính **Mica** trên Windows 11, **Chế độ chơi game 1 chạm**, và **Popover** chuyển hồ sơ ngay thanh tiêu đề.
- **Lối tắt ứng dụng (`Driver Shortcuts`):** gán phím để mở ứng dụng, mở trang web (`http`/`https`), gõ nhanh tiếng Việt Unicode không ghi đè Clipboard/Win+V, hoặc chuyển hồ sơ.
- **Sakura Edition trọn vẹn:** hai tông **Sakura Milk / Midnight**, linh vật **Hazel**, cánh hoa rơi, 7 bảng màu phím, 7 GIF màn hình nhỏ, cùng con trỏ chuột Sakura (DPI 1x/2x), âm thanh nhấn SFX và lấp lánh khi bấm.
- **Siêu nhẹ khi chạy nền:** 1 tiến trình duy nhất, RAM xem trước ~`76 MB` (`71 MB` khi thu xuống khay hệ thống), CPU treo tray ~`0.15%`.

## Giao diện thực tế (`v0.4.0`)

| Studio Original (Sáng · Windows 11 Mica) | Đèn bàn phím (20 hiệu ứng RGB) |
| :---: | :---: |
| ![Studio Original Light Mica](screenshots/v040-home-light.png) | ![Đèn bàn phím 20 hiệu ứng](screenshots/v040-lighting-dark.png) |

| Sakura Edition · Sakura Milk | Sakura Edition · Sakura Midnight |
| :---: | :---: |
| ![Sakura Milk với linh vật Hazel](screenshots/v040-sakura-milk.png) | ![Sakura Midnight với linh vật Hazel](screenshots/v040-sakura-midnight.png) |

<details>
<summary>Xem thêm màn hình Lối tắt ứng dụng (Driver Shortcuts)</summary>

![Lối tắt ứng dụng Driver Shortcuts](screenshots/v040-shortcuts-dark.png)

</details>

## Xác minh SHA-256 (Windows PowerShell)

```powershell
Get-FileHash .\NOVA75-Studio_v0.4.0_x64-setup.exe -Algorithm SHA256
Get-Content .\SHA256SUMS.txt
```

So sánh hai chuỗi mã giống nhau hoàn toàn là tệp chưa bị chỉnh sửa.

## Lưu ý khi sử dụng & Xử lý nhanh

- **Dữ liệu cá nhân được giữ nguyên khi nâng cấp:** hồ sơ và cấu hình phím lưu tại `%APPDATA%\nova75-studio\store.json` (tương thích ngược từ `v0.1.1`); giao diện Studio Original và Sakura Edition lưu riêng tại `gpui-appearance.json` và `gpui-sakura.json`.
- **Thoát phần mềm hãng trước khi dùng:** hãy đóng hẳn `DeviceDriver.exe` ở khay hệ thống để tránh xung đột lệnh HID với bàn phím thật.
- **Cảnh báo Windows SmartScreen:** do dự án cộng đồng chưa sử dụng chứng chỉ code-signing thương mại, Windows có thể hiển thị cảnh báo *Unknown publisher* ở lần chạy đầu tiên; hãy đối chiếu `SHA256SUMS.txt` trước khi chọn **More info → Run anyway**.
- Xem toàn bộ lịch sử thay đổi tại [CHANGELOG.md](CHANGELOG.md).

## Cam kết an toàn

- **Chủ đích không** tích hợp chức năng cập nhật firmware (`firmware/SI-2886...exe`) để tránh tuyệt đối rủi ro brick bàn phím.
- Hỗ trợ đầy đủ qua **cáp USB** (`0C45:800A`, gồm màn hình TFT 1.14", đọc màu từng phím & xem trực tiếp khi tô, nháy theo nhạc 5 bảng màu, Lối tắt từ phím cứng) và **đầu thu 2.4G** (`05AC:024F`, gồm hiển thị `% pin` trực tiếp, đèn, màu từng phím, remap, macro, nháy theo nhạc & cài đặt). Bluetooth không hỗ trợ cấu hình qua phần mềm.

Xem [NOTICE.md](NOTICE.md) để biết điều khoản phân phối.

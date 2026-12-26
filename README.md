# NOVA75 Studio — Releases

Trang phân phối công khai và feed cập nhật tự động (`latest.json`) cho **NOVA75 Studio** — trình điều khiển desktop **thuần Rust** (`gpui-kit` 1.1.0, không cần WebView2 / Node.js) dành cho bàn phím cơ **AULA NOVA75** trên Windows 10/11 (x64).

> Mã nguồn ứng dụng được quản lý riêng (private). Toàn bộ file cài đặt và chữ ký updater tại đây đều được **build tự động bởi GitHub Actions** từ mã nguồn gốc.

## Tải xuống

Vào mục **[Releases](https://github.com/teddythinh/nova75-studio-releases/releases/latest)** để tải bản mới nhất (**`v0.2.0`**):

- `NOVA75-Studio_v<ver>_x64-setup.exe` — Bộ cài **NSIS** per-user (khuyên dùng, hỗ trợ auto-update)
- `NOVA75-Studio_v<ver>_x64-portable.exe` — Bản portable chạy liền (không cần cài)
- `NOVA75-Studio_v<ver>_x64-setup.exe.sig` — Chữ ký `minisign` cho bộ cài NSIS
- `latest.json` — Metadata dành cho trình auto-updater thuần Rust (`WinHTTP` + `minisign`)
- `SHA256SUMS.txt` — Mã băm SHA-256 để xác minh tính toàn vẹn
- `CHANGELOG.md` — Lịch sử thay đổi (xem trực tiếp tại [CHANGELOG.md](CHANGELOG.md); các bản phát hành từ sau `v0.2.0` sẽ đính kèm thêm file này trong release assets)

> **Lưu ý về phiên bản cũ:** Từ `v0.2.0`, ứng dụng chuyển hẳn sang GPUI Kit thuần Rust và không còn phát hành bộ cài `.msi`. Bản Tauri cuối cùng (`v0.1.1`) vẫn có thể xem trong mục Releases với định dạng tên cũ (`NOVA75.Studio_<ver>_x64-setup.exe`, `NOVA75.Studio_<ver>_x64_en-US.msi`).

## Xác minh SHA-256 (Windows PowerShell)

```powershell
Get-FileHash .\NOVA75-Studio_v0.2.0_x64-setup.exe -Algorithm SHA256
Get-Content .\SHA256SUMS.txt
```

## Lưu ý khi sử dụng

- Dữ liệu cấu hình `%APPDATA%\nova75-studio\store.json` của `v0.2.0` tương thích ngược với `v0.1.1`; tuỳ chọn giao diện GPUI được lưu riêng tại `%APPDATA%\nova75-studio\gpui-appearance.json`.
- Khi dùng bàn phím thật, hãy thoát driver gốc (`DeviceDriver.exe`) để tránh xung đột lệnh HID.
- Xem toàn bộ lịch sử thay đổi tại [CHANGELOG.md](CHANGELOG.md).

## Cam kết an toàn

- **Không** tích hợp chức năng cập nhật firmware để tránh rủi ro brick bàn phím.
- Hỗ trợ chế độ USB có dây (`0C45:800A`, bao gồm màn hình TFT 1.14") và giao thức 2.4G dongle (`05AC:024F`). Bluetooth không hỗ trợ cấu hình qua phần mềm.
- Do chưa sử dụng chứng chỉ code-signing thương mại, Windows SmartScreen có thể hiển thị cảnh báo *Unknown publisher*; vui lòng đối chiếu `SHA256SUMS.txt` trước khi chạy.

Xem [NOTICE.md](NOTICE.md) để biết điều khoản phân phối.

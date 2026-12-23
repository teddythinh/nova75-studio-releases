# NOVA75 Studio — Releases

Trang phân phối công khai và feed cập nhật tự động (`latest.json`) cho **NOVA75 Studio** — trình điều khiển hiện đại cho bàn phím cơ **AULA NOVA75** trên Windows 10/11 (x64).

> Mã nguồn ứng dụng được quản lý riêng (private). Toàn bộ file cài đặt và chữ ký updater tại đây đều được **build tự động bởi GitHub Actions** từ mã nguồn gốc.

## Tải xuống
Vào mục **[Releases](https://github.com/teddythinh/nova75-studio-releases/releases/latest)** để tải bản mới nhất:
- `NOVA75.Studio_<ver>_x64-setup.exe` — Bộ cài NSIS (khuyên dùng, hỗ trợ auto-update)
- `NOVA75.Studio_<ver>_x64_en-US.msi` — Bộ cài MSI
- `NOVA75-Studio_v<ver>_x64-portable.exe` — Bản chạy liền (không cần cài)
- `SHA256SUMS.txt` — Mã băm SHA-256 để xác minh tính toàn vẹn
- `latest.json` — Metadata dành cho Tauri Updater

## Xác minh SHA-256 (Windows PowerShell)
```powershell
Get-FileHash .\NOVA75.Studio_0.1.0_x64-setup.exe -Algorithm SHA256
Get-Content .\SHA256SUMS.txt
```

## Cam kết an toàn
- **Không** tích hợp chức năng cập nhật firmware để tránh rủi ro brick bàn phím.
- Hỗ trợ chế độ USB có dây (`0C45:800A`, bao gồm màn hình TFT 1.14") và giao thức 2.4G dongle (`05AC:024F`).
- Do chưa sử dụng chứng chỉ code-signing thương mại, Windows SmartScreen có thể hiển thị cảnh báo *Unknown publisher*; vui lòng đối chiếu `SHA256SUMS.txt` trước khi chạy.

Xem [NOTICE.md](NOTICE.md) để biết điều khoản phân phối.
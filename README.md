# SweepNeo — Dọn dẹp máy tính an toàn cho Windows & macOS

<p align="center">
  <img src="images/icon_app.png" alt="SweepNeo Logo" width="128" />
</p>

**SweepNeo** là công cụ dọn dẹp ổ đĩa và bộ nhớ đệm an toàn, tối giản, không quảng cáo và không chạy ngầm cho **Windows & macOS** — phát triển bởi **NeoC** ([cuongthethoi.com](https://www.cuongthethoi.com)).

- 🌐 **Trang chủ chính thức:** [https://sweepneo.cuongthethoi.com](https://sweepneo.cuongthethoi.com)
- 🪟 **Tải Windows Setup (`v1.1.0` · 47,39 MB):** [SweepNeo_Setup_v1.1.0.exe](https://github.com/cuongneo/SweepNeo/releases/latest/download/SweepNeo_Setup_v1.1.0.exe)
- 🍏 **Tải macOS Apple Silicon (`v1.1.0` · 28,29 MB):** [SweepNeo_v1.1.0_macOS_AppleSilicon.dmg](https://github.com/cuongneo/SweepNeo/releases/latest/download/SweepNeo_v1.1.0_macOS_AppleSilicon.dmg)
- 🍏 **Tải macOS Intel (`v1.1.0` · 30,24 MB):** [SweepNeo_v1.1.0_macOS_Intel.dmg](https://github.com/cuongneo/SweepNeo/releases/latest/download/SweepNeo_v1.1.0_macOS_Intel.dmg)

---

## Điểm nổi bật (`v1.1.0`)
- **🏠 Quét nhanh 1 chạm & Thùng rác trực tiếp:** Xem tổng quan dung lượng từng ổ đĩa, dung lượng Thùng rác theo thời gian thực ngay thanh bên, có nút **Dọn Thùng rác** 1 chạm đa ổ đĩa.
- **🧹 Chế độ Chổi Nổi trong suốt 100% có hiệu ứng lắc quét (Windows & macOS):** Thu gọn ứng dụng thành biểu tượng cây chổi vector sắc nét lơ lửng trên Desktop (sạch viền trên cả nền trắng & tối), tự động lắc quét kèm tia sáng khi quét/dọn.
- **🤖 Dọn rác AI thế hệ mới:** Hỗ trợ dọn mô hình AI ẩn của trình duyệt (`OptGuideOnDeviceModel` / Gemini Nano) và bộ nhớ đệm AI cục bộ (Hugging Face, PyTorch, Whisper, `uv`).
- **🛡️ An toàn kép (Allowlist-only) & Bảo vệ trình duyệt đang mở:** Mặc định chuyển vào Thùng rác (Recycle Bin / macOS Trash) để hoàn tác 100%, kiểm tra an toàn kép trước khi xóa, tự phát hiện và bỏ qua trình duyệt đang mở, tuyệt đối không đụng mật khẩu, cookie, tài liệu hay iCloud/CloudKit.
- **📊 Soi file lớn lâu chưa dùng:** Lọc file nặng theo thời gian chưa chỉnh sửa (`> 6 tháng` / `> 1 năm`) để dọn nhanh file bỏ quên.
- **🚀 Quản lý khởi động thông minh:** Bật/tắt (có sao lưu), **Thêm ứng dụng**, **Xóa mục khởi động**, và tự động gắn nhãn cảnh báo **ứng dụng mồ côi (`⚠️ App đã gỡ`)**.

---

## Hướng dẫn cài đặt lần đầu trên macOS
Vì SweepNeo là phần mềm độc lập miễn phí chưa mua chứng chỉ Apple Developer trả phí (99 USD/năm), lần đầu mở trên macOS bạn chỉ cần làm 3 bước ngắn gọn:
1. Mở file `.dmg` và kéo **SweepNeo.app** vào thư mục **Applications**.
2. Nếu macOS báo chưa xác minh, mở **System Settings → Privacy & Security → Open Anyway**, hoặc chạy 1 lần trong Terminal:
   ```bash
   xattr -dr com.apple.quarantine /Applications/SweepNeo.app
   ```
3. Bật **System Settings → Privacy & Security → Full Disk Access** cho **SweepNeo** rồi mở lại ứng dụng để quét đầy đủ các thư mục cache.

---

## Mã kiểm tra SHA-256 (`v1.1.0`)
- `SweepNeo_Setup_v1.1.0.exe`: `7E02A4C4858B9AB0A721DBA4F8FE28E2BC1CDCA91A8B1E16E1C61A1963435A99`
- `SweepNeo_v1.1.0_macOS_AppleSilicon.dmg`: `78BCC90F033F58BC8444EED52C0F23B451F48A1DB383679B9E496FB4567DD3FC`
- `SweepNeo_v1.1.0_macOS_Intel.dmg`: `3CE58D6E4E1BF0AEF680F364511F896C79AEFCF8F7F139C8CE760452E506460B`

---

## Hệ sinh thái phần mềm NeoC

- 🧹 **[SweepNeo](https://sweepneo.cuongthethoi.com)** — Dọn dẹp rác máy tính an toàn cho Windows & macOS, mặc định chuyển vào Thùng rác.
- ✅ **[TickNeo](https://tickneo.cuongthethoi.com)** — Nhắc việc AI (`TickAI`) & Quản lý việc hằng ngày (`TickDaily`) cho Windows / iPhone / macOS.
- ☁️ **[KeepDriveNeo](https://keepdriveneo.cuongthethoi.com)** — Quản lý & chuyển dữ liệu Google Drive / Đa Cloud cục bộ, chống mất điện.
- 🔗 **[Bio & Hệ thống kênh NeoC](https://bio.cuongthethoi.com)** · 🌐 **[cuongthethoi.com](https://www.cuongthethoi.com)**

---

## ☕ Ủng hộ tác giả (NeoC)
Nếu **SweepNeo** giúp máy tính của bạn nhẹ hơn và gọn hơn:
- ☕ Ủng hộ qua QR: [bio.cuongthethoi.com/#sec-contact](https://bio.cuongthethoi.com/#sec-contact)
- ☕ [Buy Me a Coffee](https://buymeacoffee.com/cuongthethoi)
- 💙 [PayPal](https://paypal.me/cuongneo)

# SweepNeo — Dọn dẹp máy tính an toàn cho Windows & macOS

<p align="center">
  <img src="logo.jpg" alt="SweepNeo Logo" width="128" style="border-radius:24px" />
</p>

**SweepNeo** là công cụ dọn dẹp ổ đĩa và bộ nhớ đệm an toàn, tối giản, không quảng cáo và không chạy ngầm cho **Windows & macOS** — phát triển bởi **NeoC** ([cuongthethoi.com](https://www.cuongthethoi.com)).

- 🌐 **Trang chủ chính thức:** [https://sweepneo.cuongthethoi.com](https://sweepneo.cuongthethoi.com)
- 🪟 **Tải Windows Setup (`v1.1.0` · 47,39 MB):** [SweepNeo_Setup_v1.1.0.exe](https://github.com/cuongneo/SweepNeo/releases/latest/download/SweepNeo_Setup_v1.1.0.exe)
- 🍏 **Tải macOS Apple Silicon (`v1.1.0` · 28,29 MB):** [SweepNeo_v1.1.0_macOS_AppleSilicon.dmg](https://github.com/cuongneo/SweepNeo/releases/latest/download/SweepNeo_v1.1.0_macOS_AppleSilicon.dmg)
- 🍏 **Tải macOS Intel (`v1.1.0` · 30,05 MB):** [SweepNeo_v1.1.0_macOS_Intel.dmg](https://github.com/cuongneo/SweepNeo/releases/latest/download/SweepNeo_v1.1.0_macOS_Intel.dmg)

---

## Điểm nổi bật (`v1.1.0`)
- **🏠 Quét nhanh 1 chạm & Thùng rác trực tiếp:** Xem tổng quan dung lượng từng ổ đĩa, dung lượng Thùng rác theo thời gian thực ngay thanh bên, có nút **Dọn Thùng rác** 1 chạm đa ổ đĩa.
- **🧹 Chế độ Chổi Nổi trong suốt 100% có hiệu ứng lắc quét (Windows):** Thu gọn ứng dụng thành biểu tượng cây chổi vector sắc nét lơ lửng trên Desktop (sạch viền trên cả nền trắng & tối), tự động lắc quét kèm tia sáng khi quét/dọn.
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
- `SweepNeo_Setup_v1.1.0.exe`: `E458F88B41F466B92E5D1AEDA8B82D2E6248D3F311081B4799CFC11406202B56`
- `SweepNeo_v1.1.0_macOS_AppleSilicon.dmg`: `E2225096B1FFDA35573058827D45E275F444F6EF1F99FCF82091C94E1D74FD34`
- `SweepNeo_v1.1.0_macOS_Intel.dmg`: `F74D287FA847D0A174AFB742DBC6D3190F6CD57C1DA12E64B2A5BBFC1C6DDC14`

---

## ☕ Ủng hộ tác giả (NeoC)
Nếu **SweepNeo** giúp máy tính của bạn nhẹ hơn và gọn hơn:
- ☕ Ủng hộ qua QR: [cuongthethoi.com](https://www.cuongthethoi.com/)
- ☕ [Buy Me a Coffee](https://buymeacoffee.com/cuongthethoi)
- 💙 [PayPal](https://paypal.me/cuongneo)

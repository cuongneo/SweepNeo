# SweepNeo — Dọn dẹp máy tính an toàn cho Windows & macOS

<p align="center">
  <img src="images/icon_app.png" alt="SweepNeo Logo" width="128" />
</p>

**SweepNeo** là công cụ dọn dẹp ổ đĩa và bộ nhớ đệm an toàn, tối giản, không quảng cáo và không chạy ngầm cho **Windows & macOS** — phát triển bởi **NeoC** ([cuongthethoi.com](https://www.cuongthethoi.com)).

- 🌐 **Trang chủ chính thức:** [https://sweepneo.cuongthethoi.com](https://sweepneo.cuongthethoi.com)
- 🪟 **Tải Windows Setup (`v1.2.0` · 47,42 MB):** [SweepNeo_Setup_v1.2.0.exe](https://github.com/cuongneo/SweepNeo/releases/latest/download/SweepNeo_Setup_v1.2.0.exe)
- 🍏 **Tải macOS Apple Silicon (`v1.2.0` · 28,67 MB):** [SweepNeo_v1.2.0_macOS_AppleSilicon.dmg](https://github.com/cuongneo/SweepNeo/releases/latest/download/SweepNeo_v1.2.0_macOS_AppleSilicon.dmg)
- 🍏 **Tải macOS Intel (`v1.2.0` · 30,28 MB):** [SweepNeo_v1.2.0_macOS_Intel.dmg](https://github.com/cuongneo/SweepNeo/releases/latest/download/SweepNeo_v1.2.0_macOS_Intel.dmg)

---

## Điểm nổi bật (`v1.2.0`)
- **⚡ Lõi dọn Thùng rác siêu tốc 2 tầng & Chống treo 100%:** Tách máy chủ backend sang tiến trình độc lập loại bỏ hoàn toàn tình trạng `(Not Responding)`, kết hợp tối ưu đẩy Thùng rác theo lô 500 file & đổi tên thư mục cache tức thì (dọn hàng nghìn file chỉ trong chưa tới 1 giây).
- **⬡ Gỡ ứng dụng tận gốc an toàn:** Liệt kê ứng dụng cài đặt trên Windows & macOS, quét sạch các thư mục dữ liệu thừa còn sót trong `AppData` / `~/Library` và chuyển an toàn vào Thùng rác.
- **🌳 Soi cây thư mục & File lớn:** Phân tích tỷ lệ dung lượng từng thư mục con trực quan (bấm vào để soi sâu hơn), kèm bộ lọc file lớn lâu chưa dùng (`> 6 tháng` / `> 1 năm`).
- **📦 Dọn bộ cài thừa & Rác dự án Dev:** Quét bộ cài đặt cũ (`.exe`, `.msi`, `.dmg`, `.pkg`, `.iso`) trong `Downloads`/`Desktop` và thư mục rác lập trình (`node_modules`, `.venv`, `build`, `dist`, `target`, `__pycache__`).
- **♥ Sức khỏe máy trực tiếp & Tối ưu nhanh:** Theo dõi CPU, RAM, pin, lưu lượng mạng, top ứng dụng dùng nhiều RAM (bảo vệ tuyệt đối tiến trình hệ thống) và tối ưu xả DNS / làm mới biểu tượng không cần quyền Admin.
- **📜 Nhật ký dọn dẹp & Chổi Nổi lắc quét 100% trong suốt:** Lưu lịch sử tổng dung lượng đã giải phóng ngay trên máy; thu gọn thành Chổi Nổi lắc quét động siêu gọn trên cả Windows & macOS.
- **🛡️ An toàn kép (Allowlist-only) & Bảo vệ trình duyệt đang mở:** Mặc định chuyển vào Thùng rác (Recycle Bin / macOS Trash) để hoàn tác 100%, tuyệt đối không đụng mật khẩu, cookie, tài liệu hay iCloud/CloudKit.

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

## Mã kiểm tra SHA-256 (`v1.2.0`)
- `SweepNeo_Setup_v1.2.0.exe`: `52966FB8E7F3962FC072C5B32685B2035F455FACEE69C65263C98555AA29E36B`
- `SweepNeo_v1.2.0_macOS_AppleSilicon.dmg`: `7371CD07ABD001C3E7EEBF2C16480296AB103B3E2583784421A24AADCDA2EE7E`
- `SweepNeo_v1.2.0_macOS_Intel.dmg`: `11238DDBC92CBEA94F967963B36357818EAC5BABC7B3FF5233D6013C52AF9FE8`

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

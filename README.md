<div align="center">
  <img src="images/icon_app.png" alt="SweepNeo Logo" width="120" />
  <h1>SweepNeo</h1>
  <p><strong>Phần mềm dọn dẹp &amp; tối ưu máy tính an toàn cho Windows &amp; macOS</strong><br />
  <em>Safe, Minimalist PC &amp; Mac Cleaner — Trash by Default, Clean Inno Setup 6 Installer, Zero Ads</em></p>
  <p><sub>🇻🇳 Bộ cài Windows Inno Setup 6 sạch cảnh báo diệt virus • Phân quyền chủ sở hữu ACL/0700 • Allowlist-Only &amp; Thùng rác 2 tầng • Chổi Nổi trong suốt 100% • Song ngữ Việt / Anh<br />
  🇬🇧 Clean Inno Setup 6 Installer (0 Defender Threats) • Owner-Only ACLs &amp; Atomic JSON • Allowlist-Only &amp; 2-Tier Turbo Trash • 100% Transparent Floating Broom • Bilingual VI / EN</sub></p>

  <p>
    <a href="https://github.com/cuongneo/SweepNeo/releases/latest">
      <img src="https://img.shields.io/github/v/release/cuongneo/SweepNeo?label=Release&color=0284c7&style=for-the-badge" alt="Latest Release" />
    </a>
    <a href="https://github.com/cuongneo/SweepNeo/releases">
      <img src="https://img.shields.io/github/downloads/cuongneo/SweepNeo/total?label=Downloads&color=16a34a&style=for-the-badge" alt="Total Downloads" />
    </a>
    <a href="https://github.com/cuongneo/SweepNeo/releases/download/v1.2.3/SweepNeo_Setup_v1.2.3.exe">
      <img src="https://img.shields.io/badge/Windows-Inno%20Setup%206%20(33.5%20MB)-0ea5e9?style=for-the-badge&logo=windows" alt="Download Windows 10/11" />
    </a>
    <a href="https://sweepneo.cuongthethoi.com/#download">
      <img src="https://img.shields.io/badge/macOS-Apple%20Silicon%20%26%20Intel-111827?style=for-the-badge&logo=apple" alt="Download macOS Apple Silicon & Intel" />
    </a>
    <a href="https://sweepneo.cuongthethoi.com/">
      <img src="https://img.shields.io/badge/Safety-Trash%20by%20Default-10b981?style=for-the-badge" alt="Trash by Default" />
    </a>
    <a href="https://sweepneo.cuongthethoi.com/">
      <img src="https://img.shields.io/badge/Language-VI%20%7C%20EN-f59e0b?style=for-the-badge" alt="Bilingual VI / EN" />
    </a>
    <a href="https://bio.cuongthethoi.com/#sec-contact">
      <img src="https://img.shields.io/badge/%E2%98%95%20Support-Donate-d97706?style=for-the-badge" alt="Support Author" />
    </a>
  </p>

  <h3>
    <a href="https://github.com/cuongneo/SweepNeo/releases/latest">
      ⬇️ TẢI XUỐNG / DOWNLOAD SWEEPNEO v1.2.3 (WINDOWS &amp; MACOS)
    </a>
  </h3>
  <p>
    <a href="https://github.com/cuongneo/SweepNeo/releases/download/v1.2.3/SweepNeo_Setup_v1.2.3.exe"><strong>💻 Windows 10/11 Inno Setup 6 (.exe · 33.51 MB)</strong></a>
    &nbsp;•&nbsp;
    <a href="https://github.com/cuongneo/SweepNeo/releases/download/v1.2.3/SweepNeo_v1.2.3_macOS_AppleSilicon.dmg"><strong>🍎 macOS Apple Silicon M1–M4 (.dmg · 28.52 MB)</strong></a>
    &nbsp;•&nbsp;
    <a href="https://github.com/cuongneo/SweepNeo/releases/download/v1.2.3/SweepNeo_v1.2.3_macOS_Intel.dmg"><strong>🍎 macOS Intel (.dmg · 30.16 MB)</strong></a>
  </p>
  <p><sub>Miễn phí (Free) • 0 quảng cáo (Zero Ads) • 0 cảnh báo Windows Defender • Trang chủ chính thức: <a href="https://sweepneo.cuongthethoi.com">sweepneo.cuongthethoi.com</a></sub></p>

  <p><a href="#-tiếng-việt">🇻🇳 Xem hướng dẫn Tiếng Việt</a> &nbsp;•&nbsp; <a href="#-english">🇬🇧 Read in English</a></p>
</div>

---

## Tổng quan giao diện • Visual Overview

<div align="center">
  <img src="images/preview-2mode.jpg" alt="SweepNeo Dual Mode — Floating Broom & Main Dashboard" width="100%" />
</div>

---

<a id="-tiếng-việt"></a>
## 🇻🇳 Tiếng Việt — Tại sao nên dùng SweepNeo?

Nhiều phần mềm dọn rác hiện nay nhồi nhét quảng cáo, ép cài trình chạy ngầm nặng máy, hoặc xóa thẳng vĩnh viễn khiến người dùng dễ mất dữ liệu quan trọng. **SweepNeo** được thiết kế tối giản, đẹp mắt và **an toàn tuyệt đối** cho cả **Windows &amp; macOS**:

| Tính năng nổi bật (`v1.2.3`) | Chi tiết |
| :--- | :--- |
| **🛡️ Bộ cài Windows Inno Setup 6 sạch diệt virus** | Chuyển từ PyInstaller `--onefile` sang chuẩn **Inno Setup 6 (`--onedir --noupx` + `VSVersionInfo`)**, giảm từ `51.13 MB` xuống **`33.51 MB`**, không gọi `.bat`/`cmd`/`powershell`/`taskkill`, quét **Windows Defender `0` mối đe dọa**. |
| **🔐 Bảo mật dữ liệu &amp; tiến trình cấp OS** | Phân quyền chủ sở hữu **Windows ACL (`icacls`) / POSIX `0700`/`0600`**, ghi tệp JSON nguyên tử (`fsync` + `os.replace`), Session Token 256-bit (one-time bootstrap nonce), CSP chặt `script-src 'self'`, watchdog `parent-pid` đóng sạch cả `--server` và `--widget` Chổi Nổi khi thoát/cài đè/gỡ cài đặt. |
| **⚡ Lõi dọn Thùng rác siêu tốc 2 tầng &amp; Chống treo 100%** | Máy chủ backend chạy tiến trình độc lập giúp giao diện mượt mà không bao giờ bị `(Not Responding)`. **100% rác được chuyển vào Thùng rác** — tuyệt đối không đụng mật khẩu, cookie, tài liệu cá nhân hay iCloud/CloudKit. |
| **🧹 Chổi Nổi lắc quét 100% trong suốt** | Thu gọn cửa sổ thành biểu tượng **Chổi Nổi** hoàn toàn trong suốt trên màn hình Desktop (hỗ trợ cả Windows &amp; macOS). Kéo thả tùy ý, bấm 1 chạm để chổi lắc quét và dọn rác tức thì. |
| **⬡ Gỡ ứng dụng tận gốc an toàn** | Liệt kê ứng dụng đã cài trên Windows &amp; macOS, tự động rà soát các thư mục dữ liệu thừa còn sót trong `AppData` / `ProgramData` / `~/Library` và chuyển an toàn vào Thùng rác. |
| **🌳 Soi cây thư mục &amp; Tìm file lớn lâu chưa dùng** | Phân tích trực quan dung lượng từng thư mục con (bấm để đào sâu), lọc nhanh các file dung lượng lớn bị bỏ quên (`> 6 tháng` / `> 1 năm`) và dọn **bộ cài thừa** (`.exe`, `.msi`, `.dmg`, `.pkg`, `.iso`). |
| **💻 Dọn rác dự án lập trình (Dev Artifact Purge)** | Tự động phát hiện và giải phóng hàng chục GB rác build nặng máy như `node_modules`, `.venv`, `build`, `dist`, `target`, `__pycache__` mà vẫn giữ nguyên mã nguồn. |
| **♥ Sức khỏe máy trực tiếp &amp; Tối ưu nhanh** | Theo dõi CPU, RAM, pin, lưu lượng mạng, top ứng dụng ngốn RAM (bảo vệ tuyệt đối tiến trình hệ thống), quản lý app khởi động cùng máy, kèm nút xả DNS &amp; làm mới giao diện không cần quyền Admin. |
| **📜 Nhật ký dọn dẹp cục bộ &amp; Song ngữ VI / EN** | Lưu thống kê tổng dung lượng đã giải phóng ngay trên máy (100% offline, so sánh bản mới chuẩn **SemVer**). Đổi ngôn ngữ **🇻🇳 Tiếng Việt / 🇬🇧 English** và chế độ **Sáng / Tối** ngay lập tức. |

### So sánh nhanh SweepNeo vs CCleaner, CleanMyMac &amp; Mole

| Tiêu chí | ✨ SweepNeo v1.2.3 (Free) | CCleaner (Free) | CleanMyMac | Mole (CLI) |
| :--- | :--- | :--- | :--- | :--- |
| **Nền tảng hỗ trợ** | **✓ Windows 10/11 &amp; macOS (Silicon/Intel)** | Windows &amp; macOS | Chỉ macOS | Chỉ macOS |
| **Chi phí &amp; Quảng cáo** | **✓ Miễn phí 100%, 0 quảng cáo, 0 chạy ngầm** | Nhiều quảng cáo, chạy ngầm | Trả phí cao (~$40–$90) | Miễn phí |
| **An toàn dữ liệu** | **✓ Allowlist-Only + Mặc định vào Thùng rác** | Xóa thẳng, hay đụng Registry | Tốt nhưng đóng nguồn | Dòng lệnh (xóa thẳng) |
| **Bộ cài Windows** | **✓ Inno Setup 6 (`0` cảnh báo Defender)** | Chứa bundle quảng cáo | N/A | N/A |
| **Giao diện trực quan** | **✓ 6 Tab + Chổi Nổi trong suốt 1 chạm** | Giao diện cũ, nhiều pop-up | Giao diện đẹp | Không có GUI (Terminal) |

### Hướng dẫn cài đặt nhanh (Windows &amp; macOS)

- **💻 Trên Windows 10 / 11 (64-bit):**
  1. Tải **[SweepNeo_Setup_v1.2.3.exe](https://github.com/cuongneo/SweepNeo/releases/download/v1.2.3/SweepNeo_Setup_v1.2.3.exe)** (`33.51 MB`, chuẩn **Inno Setup 6**) và mở cài đặt. Khi cài đè từ bản cũ, trình cài đặt tự đóng tiến trình cũ, dọn tệp gỡ cài đặt `.bat` cũ và giữ nguyên 100% dữ liệu người dùng.
  2. Nếu Windows SmartScreen hiện bảng xanh *"Windows protected your PC"* (do phần mềm cá nhân miễn phí chưa mua chứng chỉ EV), bấm **More info** → **Run anyway** (có thể kiểm tra mã SHA-256 bên dưới).

- **🍎 Trên macOS (Apple Silicon M1–M4 &amp; Intel):**
  1. Tải đúng bản `.dmg` cho máy Mac của bạn ([Apple Silicon](https://github.com/cuongneo/SweepNeo/releases/download/v1.2.3/SweepNeo_v1.2.3_macOS_AppleSilicon.dmg) hoặc [Intel](https://github.com/cuongneo/SweepNeo/releases/download/v1.2.3/SweepNeo_v1.2.3_macOS_Intel.dmg)), mở file và kéo **SweepNeo.app** vào **Applications** (đã kèm file `HUONG_DAN_MO_TREN_MACOS.txt` trong ổ `.dmg`, ký ad-hoc &amp; kiểm tra strict).
  2. Lần đầu mở (do phần mềm miễn phí chưa mua chứng chỉ Apple Developer $99/năm), vào **System Settings → Privacy &amp; Security → Open Anyway**, hoặc chạy 1 dòng lệnh trong Terminal:
     ```bash
     xattr -dr com.apple.quarantine /Applications/SweepNeo.app
     ```
  3. Cấp quyền **System Settings → Privacy &amp; Security → Full Disk Access** cho **SweepNeo** rồi mở lại ứng dụng để quét đầy đủ các thư mục cache.

---

<a id="-english"></a>
## 🇬🇧 English — Why SweepNeo?

Tired of bloated cleaners packed with ads, background nagware, or risky permanent deletions? **SweepNeo** is a clean, lightweight, privacy-first disk cleaner for **Windows &amp; macOS**:

- **🛡️ Clean Inno Setup 6 Windows Installer (`33.51 MB`):** Built with `--onedir --noupx` + full `VSVersionInfo`, zero `.bat`/`cmd`/`powershell`/`taskkill` scripts, verified **0 threats by Windows Defender CLI**. Automatically closes old instances and preserves user data on upgrade/uninstall.
- **🔐 Hardened Runtime &amp; Storage:** Owner-only **Windows ACLs (`icacls`) / POSIX `0700`/`0600`**, atomic JSON writes (`fsync` + `os.replace`), 256-bit fail-closed Session Token with one-time bootstrap nonce, strict CSP (`script-src 'self'`), strict SemVer update checks, and `parent-pid` watchdogs for both `--server` and `--widget` child processes.
- **⚡ Allowlist-Only &amp; 2-Tier Turbo Trash:** Moves files to **Recycle Bin / macOS Trash** by default — 100% reversible, never touching passwords, cookies, personal documents, or iCloud/CloudKit.
- **🧹 100% Transparent Animated Floating Broom:** Collapse the main window into a sleek, frameless Floating Broom desktop widget on both Windows &amp; macOS.
- **⬡ Deep App Uninstaller, Folder Tree, Large Files &amp; Dev Purge:** Complete 6-tool suite plus live System Health monitor and no-admin quick optimizations.
- **🌐 100% Offline &amp; Bilingual (`VI | EN`):** Local cleanup history with zero telemetry. Switch between **Vietnamese** and **English** or **Dark / Light** themes in 1 click.

---

## Hình ảnh giao diện • Screenshots

### 1. Chế độ Chổi Nổi 100% trong suốt &amp; Cửa sổ chính • Floating Broom &amp; Main Window
<img src="images/preview-2mode.jpg" alt="SweepNeo Floating Broom & Main Window" width="100%" />

### 2. Bảng điều khiển toàn diện 6 công cụ • Full 6-Tool Control Dashboard
<img src="images/preview-dashboard.jpg" alt="SweepNeo Control Dashboard" width="100%" />

---

## Mã kiểm tra SHA-256 • Checksums (`v1.2.3`)

| File phát hành | Dung lượng | SHA-256 |
| :--- | :---: | :--- |
| `SweepNeo_Setup_v1.2.3.exe` | `33.51 MB` | `65A56D9D328B80C295BB61F4FF96CB98753C938A90F51B11C583073589E83366` |
| `SweepNeo_v1.2.3_macOS_AppleSilicon.dmg` | `28.52 MB` | `CEE105A6CEF21E13140FE1D2F0F44C319E5357C2689A2051E46EC9F2E9EA26FD` |
| `SweepNeo_v1.2.3_macOS_Intel.dmg` | `30.16 MB` | `D92B4A807F1FF3CC2554ABFDB2CBEC814A55C61B3A94E63D8DC2522B4F36809E` |

---

## Hệ sinh thái phần mềm NeoC • NeoC Software Ecosystem

- ☁️ **[KeepDriveNeo (`v3.3.10`)](https://keepdriveneo.cuongthethoi.com)** — Quản lý &amp; chuyển dữ liệu Google Drive / Đa Cloud cục bộ trên lõi Rclone, chống mất điện, 0 tốn mạng.
- 🧹 **[SweepNeo (`v1.2.3`)](https://sweepneo.cuongthethoi.com)** — Dọn dẹp rác &amp; tối ưu máy tính an toàn cho Windows &amp; macOS, bộ cài Inno Setup 6 sạch cảnh báo diệt virus, mặc định chuyển vào Thùng rác.
- ✅ **[TickNeo (`v2.4.1`)](https://tickneo.cuongthethoi.com)** — Nhắc việc AI (`TickAI`) &amp; Quản lý việc hằng ngày (`TickDaily`) đồng bộ Windows / macOS / iPhone PWA.
- 🖼️ **[FrameNeo (`v2.1.0`)](https://frameneo.cuongthethoi.com)** — Khung ảnh số Google Photos tương lai cho điện thoại/máy tính bảng cũ (Android 5.0+ &amp; iPhone PWA, Remote 4G).
- 🛡️ **[ScreenShield Neo (`v1.0.0`)](https://screenshield.cuongthethoi.com)** — Tiện ích Chrome &amp; Edge tự động làm mờ số dư, email, API key, chat trong 10ms khi chia sẻ màn hình (100% Offline, Free &amp; $9 Lifetime Pro). / *100% Offline Chrome &amp; Edge extension that auto-blurs balances, emails, API keys &amp; chats during screen sharing.*
- 🧾 **[Sổ Thuế HKD — TaxNeo (`v1.0.0`)](https://sothue.cuongthethoi.com)** — Web-App PWA 100% Offline tính thuế Hộ kinh doanh 2026–2027, đọc sao kê 9 ngân hàng &amp; sàn TMĐT, xuất sổ S1a/S2a-HKD (Free &amp; 199k Lifetime Pro). / *100% Offline Local-First PWA for Vietnam Household Business tax 2026–2027, bank/e-commerce CSV reconciliation &amp; ledger export.*
- 🔗 **[Bio &amp; Hệ thống kênh NeoC](https://bio.cuongthethoi.com)** · 🌐 **[cuongthethoi.com](https://www.cuongthethoi.com)**

---

## ☕ Ủng hộ &amp; Bản quyền • Support &amp; License

- **Tác giả / Author:** NeoC — [cuongthethoi.com](https://www.cuongthethoi.com)
- **Ủng hộ tác giả / Support:** ☕ [QR Ngân hàng](https://bio.cuongthethoi.com/#sec-contact) · ☕ [Buy Me a Coffee](https://buymeacoffee.com/cuongthethoi) · 💙 [PayPal](https://paypal.me/cuongneo)
- **Báo lỗi &amp; Góp ý / Issues:** [github.com/cuongneo/SweepNeo/issues](https://github.com/cuongneo/SweepNeo/issues)
- **Bảo mật &amp; Quyền riêng tư / Security:** [SECURITY.md](SECURITY.md)
- **Bản quyền / License:** Freeware ([LICENSE](LICENSE)).

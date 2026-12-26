# Chính sách Bảo mật & Quyền riêng tư · Security & Privacy Policy

SweepNeo được xây dựng với nguyên tắc **an toàn tuyệt đối cho dữ liệu người dùng, minh bạch và 0 thu thập thông tin cá nhân**.

---

## 🇻🇳 Cam kết Quyền riêng tư & An toàn dữ liệu (Tiếng Việt)

1. **100% Ngoại tuyến & Không thu thập dữ liệu (Zero Telemetry):**
   - SweepNeo hoạt động hoàn toàn trên máy tính của bạn.
   - Không có tài khoản, không đăng nhập, không gửi dữ liệu hệ thống, không gửi tên file hay nhật ký sử dụng về bất kỳ máy chủ nào.
   - Kết nối mạng duy nhất là kiểm tra phiên bản mới từ GitHub Releases API bằng so sánh **SemVer `(major, minor, patch)`** chuẩn xác (có thể tắt hoàn toàn bằng cách tạo file rỗng `no-update-check` trong thư mục dữ liệu ứng dụng).
2. **Chỉ quét danh sách an toàn (Allowlist-Only) & Mặc định vào Thùng rác:**
   - Không bao giờ chạm vào mật khẩu trình duyệt (`Login Data`), `Cookies`, `Bookmarks`, `History`, `Keychains`, `iCloud / CloudKit` hay tài liệu cá nhân (`Documents`, `Desktop`, `Pictures`...).
   - Mọi thao tác dọn rác mặc định chuyển vào **Recycle Bin (Windows)** / **Trash (macOS)** để người dùng khôi phục 100% bất cứ lúc nào.
3. **Bảo mật tiến trình cục bộ (Localhost Hardening):**
   - Giao tiếp giữa giao diện và lõi xử lý chỉ chạy trên địa chỉ nội bộ `127.0.0.1` với **Session Token ngẫu nhiên 256-bit** (đóng mặc định *fail-closed*) kèm **mã khởi tạo dùng 1 lần (one-time bootstrap nonce)** chống lưu vết trên lịch sử trình duyệt.
   - Tích hợp lớp bảo vệ chống **DNS Rebinding**, **CSRF** (`Origin` + `Sec-Fetch-Site`), **XSS** (CSP nghiêm ngặt `script-src 'self'`), **Path Traversal**, **Symlink**, và tắt hoàn toàn OpenAPI/Swagger/ReDoc.
   - Siết quyền chủ sở hữu thư mục dữ liệu & tệp JSON cục bộ bằng **Windows ACL (`icacls /inheritance:r` chỉ cấp cho `SYSTEM` và tài khoản người dùng hiện tại)** / **POSIX `0700`/`0600`**, kết hợp **ghi tệp nguyên tử (`fsync` + `os.replace`)** chống hỏng dữ liệu khi mất điện.
   - Bộ cài Windows sử dụng chuẩn **Inno Setup 6** (`--onedir --noupx` + `VSVersionInfo`, không dùng `.bat`/`cmd`/`powershell`/`taskkill` hay PyInstaller `--onefile`), kết hợp watchdog `parent-pid` đảm bảo mọi tiến trình con (`--server`, `--widget` Chổi Nổi) tự đóng sạch khi thoát, cài đè hoặc gỡ cài đặt.
   - Trình gỡ ứng dụng chỉ khởi chạy bộ gỡ chính chủ được xác thực trực tiếp từ hệ thống (Windows Registry không qua `shell=True` / `/Applications`), đồng thời bảo vệ tuyệt đối cây thư mục hệ điều hành và thư mục dữ liệu cá nhân cốt lõi.
4. **Kiểm tra toàn vẹn tệp cài đặt (SHA-256):**
   - Luôn tải SweepNeo từ kênh chính thức [GitHub Releases](https://github.com/cuongneo/SweepNeo/releases/latest) hoặc [sweepneo.cuongthethoi.com](https://sweepneo.cuongthethoi.com) và đối chiếu mã **SHA-256** công bố tại trang phát hành.

---

## 🇬🇧 Security & Privacy Policy (English)

1. **100% Offline & Zero Telemetry:**
   - SweepNeo runs entirely locally on your machine. No account, no analytics, no tracking, and no file paths or cleanup logs ever leave your device.
   - The only optional network request checks the latest release tag via the GitHub Releases API (can be disabled by creating an empty `no-update-check` file in the app data directory).
2. **Allowlist-Only & Reversible by Default:**
   - Strictly avoids browser passwords, cookies, bookmarks, history, Keychains, iCloud/CloudKit, and personal folders.
   - All cleanups move files to the system **Recycle Bin / Trash** by default.
3. **Localhost & Runtime Hardening:**
   - The local backend binds exclusively to `127.0.0.1` and enforces a per-session **256-bit random token** (fail-closed) with a **one-time bootstrap nonce**, strict `Host`/`Origin`/`Sec-Fetch-Site` validation, strict CSP (`script-src 'self'`), disabled OpenAPI/Swagger/ReDoc, and symlink/path-traversal guards.
   - Local data folders and JSON state files are hardened with **owner-only Windows ACLs (`icacls`)** / **POSIX `0700`/`0600`** permissions and **atomic writes (`fsync` + `os.replace`)**.
   - The Windows installer is built with standard **Inno Setup 6** (`--onedir --noupx` + full `VSVersionInfo`, zero `.bat`/`cmd`/`powershell`/`taskkill` scripts) and `parent-pid` watchdogs cleanly shut down `--server` and `--widget` child processes on exit, upgrade, or uninstall.
   - The App Uninstaller verifies targets directly against Windows Registry (`shell=False`) or macOS `/Applications` rather than accepting arbitrary shell strings.
4. **Binary Integrity (SHA-256):**
   - Only download installers from [GitHub Releases](https://github.com/cuongneo/SweepNeo/releases/latest) or [sweepneo.cuongthethoi.com](https://sweepneo.cuongthethoi.com) and verify the published SHA-256 checksums.

---

## 📬 Báo cáo lỗ hổng bảo mật / Reporting a Vulnerability

Nếu bạn phát hiện bất kỳ vấn đề bảo mật nào, vui lòng báo cáo trực tiếp cho tác giả qua:
- **GitHub Security Advisories / Issues:** [github.com/cuongneo/SweepNeo/issues](https://github.com/cuongneo/SweepNeo/issues)
- **Trang liên hệ chính thức:** [cuongthethoi.com](https://www.cuongthethoi.com)

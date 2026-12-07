# 🔍 Check Sự Kiện Untra (`check-su-kien-untra`)

Công cụ PowerShell siêu nhẹ chạy trực tiếp trên bộ nhớ (`irm | iex`) giúp **truy vết nhanh "thủ phạm" (file `.dll`, `.exe`) gây crash hoặc treo ứng dụng** từ Windows Event Viewer, kèm tính năng dọn dẹp bloatware và giả lập sự kiện lỗi để kiểm thử.

---

## 🚀 Chạy nhanh bằng 1 dòng lệnh (PowerShell Admin)

Mở **PowerShell** với quyền **Administrator** và dán lệnh sau:

```powershell
irm "[https://raw.githubusercontent.com/anhduytan2000-netizen/check-su-kien-untra/main/code](https://raw.githubusercontent.com/anhduytan2000-netizen/check-su-kien-untra/main/code)" | iex

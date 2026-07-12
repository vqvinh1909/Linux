---
title: "06 - Troubleshooting"
module: 05
tags: [linux, sysadmin, module-05, troubleshooting, common-mistakes]
---

# 06 — Troubleshooting & Common Mistakes

## Common Mistakes

### Nhầm lẫn 1: Alias "biến mất" khi SSH vào máy

- **Triệu chứng:** Alias hoạt động khi mở terminal cục bộ nhưng không có khi SSH vào cùng máy.
- **Nguyên nhân:** SSH tạo login shell (đọc `.bash_profile`), terminal cục bộ mở thêm tab thường tạo non-login shell (đọc `.bashrc`) — nếu `.bash_profile` không gọi `source ~/.bashrc`, hai loại phiên có cấu hình khác nhau. Đã giải thích ở [[03-Architecture]].
- **Khắc phục:** Thêm `[ -f ~/.bashrc ] && source ~/.bashrc` vào cuối `~/.bash_profile`.

### Nhầm lẫn 2: Dùng `>` khi định dùng `>>`, mất dữ liệu log

- **Triệu chứng:** File log tích lũy nhiều ngày bỗng chỉ còn 1 dòng.
- **Nguyên nhân:** Script hoặc lệnh dùng `>` (ghi đè) thay vì `>>` (nối thêm) khi chạy định kỳ.
- **Khắc phục:** Không thể khôi phục dữ liệu đã ghi đè trừ khi có backup — đây là bài học kinh nghiệm, không phải lỗi kỹ thuật có thể "sửa" sau.
- **Phòng tránh:** Luôn kiểm tra kỹ `>` vs `>>` trong bất kỳ script nào ghi log định kỳ; cân nhắc dùng logrotate (học ở Module 14) thay vì tự quản lý file log bằng redirection thủ công.

### Nhầm lẫn 3: Thêm `.` vào PATH vì tiện, không biết đây là rủi ro bảo mật

- **Triệu chứng:** Không có triệu chứng rõ ràng ngay lập tức — đây là rủi ro tiềm ẩn, không phải lỗi tức thời.
- **Nguyên nhân:** Thêm `.` vào PATH để khỏi gõ `./` mỗi lần chạy script trong thư mục hiện tại.
- **Khắc phục/Phòng tránh:** Không thêm `.` vào PATH (đã giải thích rủi ro ở [[03-Architecture]] Security Notes) — chấp nhận gõ `./` như một thói quen an toàn, hoặc đặt script cần chạy thường xuyên vào `~/.local/bin` (đã nằm trong PATH cá nhân sau Lab 3).

## Tình huống chẩn đoán thực tế

**Triệu chứng:** Một script tự viết chạy hoàn hảo khi gõ tay trong terminal, nhưng báo lỗi "command not found" khi chạy qua cron job (giới thiệu sơ, học đầy đủ ở Module 11).

**Kiểm tra:**

```bash
# So sánh PATH giữa shell interactive và environment cron
echo $PATH   # chạy tay trong terminal

# Thêm dòng debug tạm thời vào đầu script để log PATH thực tế lúc cron chạy
echo "PATH=$PATH" >> /tmp/debug.log
```

**Nguyên nhân:** Cron chạy với một PATH mặc định rất tối giản, không giống PATH đầy đủ của shell interactive (đã tải qua `.bashrc`/`.bash_profile`) — nếu script gọi một lệnh không nằm trong PATH tối giản đó, cron báo lỗi dù script chạy tay hoàn toàn bình thường.

**Khắc phục:** Dùng đường dẫn tuyệt đối cho các lệnh quan trọng trong script chạy qua cron, hoặc khai báo tường minh `PATH=...` ngay đầu script/crontab.

**Phòng tránh:** Không bao giờ giả định một script sẽ có cùng environment khi chạy tự động (cron, systemd timer) như khi chạy tay — luôn kiểm thử trong điều kiện gần giống môi trường thực tế sẽ chạy.

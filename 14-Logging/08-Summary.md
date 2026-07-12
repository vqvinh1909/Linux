---
title: "08 - Summary"
module: 14
tags: [linux, sysadmin, module-14, summary]
---

# 08 — Tóm tắt

Module này xây năng lực đọc và quản lý log — công cụ chẩn đoán quan trọng nhất khi xử lý sự cố. journald thu thập log dạng binary có cấu trúc, truy vấn nhanh qua `journalctl` nhưng **không persistent mặc định** (chỉ RAM trừ khi cấu hình `Storage=persistent`). rsyslog kế thừa kiến trúc syslog truyền thống, ghi text ra `/var/log/`, hỗ trợ forward tới log server tập trung — cả hai chạy song song trên hầu hết distro hiện đại. `logrotate` ngăn log chiếm hết dung lượng đĩa, với `postrotate` là bước dễ bị bỏ sót nhất nhưng lại quyết định việc ứng dụng có tiếp tục ghi đúng file hay không.

**Điểm cần nhớ:**
- journald mặc định volatile — cần chủ động bật `Storage=persistent`.
- Priority số càng thấp càng nghiêm trọng (`emerg`=0 nghiêm trọng nhất).
- Thiếu `postrotate` → ứng dụng tiếp tục ghi vào file đã đổi tên, log "biến mất" khỏi file mới.
- Log tập trung là yêu cầu bảo mật chuẩn — chống kẻ tấn công xóa dấu vết trên máy bị xâm nhập.

**Tiếp theo:** [[../15-Networking-Fundamentals/README|Module 15 — Networking Fundamentals]] chuyển sang nền tảng mạng — bước đầu tiên trước khi học cấu hình log tập trung/remote access phức tạp hơn.

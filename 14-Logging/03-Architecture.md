---
title: "03 - Architecture"
module: 14
tags: [linux, sysadmin, module-14, architecture, diagram]
---

# 03 — Kiến trúc & Sơ đồ

## Sơ đồ 1: Luồng log từ tiến trình tới lưu trữ

```
+-------------------------------------------------------------+
| Tien trinh/service ghi ra stdout, stderr, hoac goi syslog() |
+-------------------------------------------------------------+
                              |
                              v
+-------------------------------------------------------------+
|    systemd-journald thu thap va ghi vao journal (binary)    |
+-------------------------------------------------------------+
      Luu local (RAM/dia)?               Chuyen tiep cho rsyslog?
              |                                       |
              v                                       v
   /run/log/journal (RAM)              /var/log/syslog hoac
   hoac /var/log/journal (dia,          /var/log/messages
   can Storage=persistent)              (text, rsyslog ghi)
```

Đọc sơ đồ: `journald` là điểm hội tụ đầu tiên của mọi log trên hệ thống dùng systemd — kể cả log của tiến trình gọi `syslog()` theo kiểu cũ cũng đi qua đây trước. Từ đó, log rẽ theo hai hướng song song: lưu cục bộ (RAM hoặc đĩa tùy `Storage=`) và chuyển tiếp cho rsyslog ghi ra file text truyền thống tại `/var/log/`. Hai hướng này không loại trừ nhau — trên nhiều hệ thống, cả hai đều đang hoạt động cùng lúc.

## Sơ đồ 2: Chu trình `logrotate`

```
+---------------------------------------------------------------+
|        logrotate chay dinh ky (cron hoac systemd timer)       |
+---------------------------------------------------------------+
                               |
                               v
+---------------------------------------------------------------+
| Doc chinh sach trong /etc/logrotate.conf va /etc/logrotate.d/ |
+---------------------------------------------------------------+
                               |
                               v
+---------------------------------------------------------------+
|  Doi ten: app.log -> app.log.1 (cac ban cu hon -> .2, .3...)  |
+---------------------------------------------------------------+
                               |
                               v
+---------------------------------------------------------------+
|         Nen cac ban cu (gzip) neu co cau hinh compress        |
+---------------------------------------------------------------+
                               |
                               v
+---------------------------------------------------------------+
|       Xoa ban qua cu theo so luong retention (rotate N)       |
+---------------------------------------------------------------+
                               |
                               v
+---------------------------------------------------------------+
| Chay script postrotate (vd: bao ung dung mo lai file log moi) |
+---------------------------------------------------------------+
```

Đọc sơ đồ: bước cuối cùng `postrotate` thường bị bỏ sót nhưng lại **quan trọng nhất** với nhiều ứng dụng — sau khi `logrotate` đổi tên `app.log` thành `app.log.1`, ứng dụng đang chạy vẫn giữ **file descriptor cũ** trỏ tới file đã đổi tên (nguyên lý inode đã học ở [[../06-Filesystem-Hierarchy/README|Module 06]]: đổi tên không ảnh hưởng file descriptor đang mở), tiếp tục ghi vào đó thay vì file `app.log` mới — dữ liệu log mới sẽ "biến mất" khỏi file `app.log` cho tới khi ứng dụng được báo mở lại file (thường qua `SIGHUP` hoặc lệnh reload cụ thể trong `postrotate`).

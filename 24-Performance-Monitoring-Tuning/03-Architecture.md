---
title: "03 - Architecture"
module: 24
tags: [linux, sysadmin, module-24, architecture, diagram]
---

# 03 — Kiến trúc & Sơ đồ

## Sơ đồ 1: Quy trình chẩn đoán hiệu năng có hệ thống

```
+------------------------------+
| Bat dau: uptime + vmstat 1 5 |
+------------------------------+
               |
               v
+------------------------------+
| Chi so nao bat thuong?       |
+------------------------------+

+---------------------+
| wa cao              | -> nghi Disk I/O -> iostat -x 1 -> iotop
+---------------------+
+---------------------+
| si/so != 0          | -> nghi thieu RAM -> free -h (available) -> ps aux --sort=-%mem
+---------------------+
+---------------------+
| us/sy cao           | -> nghi CPU-bound -> top/htop tim tien trinh
+---------------------+
+---------------------+
| moi thu binh thuong | -> nghi Network -> ss/iftop (Module 15)
+---------------------+
```

Đọc sơ đồ: quy trình luôn bắt đầu từ cái nhìn **tổng quan** (`vmstat`) trước khi đào sâu vào công cụ chuyên biệt — tránh sai lầm phổ biến là mở ngay `iostat` hay `iotop` khi chưa xác nhận disk thực sự là điểm nghẽn, gây lãng phí thời gian điều tra sai hướng.

## Sơ đồ 2: Load Average — hiểu đúng ý nghĩa con số

```
+-----------------------------------------------------------------------+
| LOAD AVERAGE = tien trinh dang CHAY (r) + tien trinh dang CHO I/O (b) |
+-----------------------------------------------------------------------+

+-----------------------------------------------------------------------+
| Vi du: may 4 core, load average = 4.0                                 |
+-----------------------------------------------------------------------+
   -> CPU dang ban toi da, KHONG du thua, KHONG qua tai

+-----------------------------------------------------------------------+
| Vi du: may 4 core, load average = 8.0                                 |
+-----------------------------------------------------------------------+
   -> qua tai gap doi kha nang xu ly (CPU-bound HOAC I/O-bound)

+-----------------------------------------------------------------------+
| Phan biet: 'wa' cao + 'id' cao dong thoi trong vmstat                 |
+-----------------------------------------------------------------------+
   -> load cao do CHO I/O, KHONG PHAI do thieu CPU
```

Đọc sơ đồ: load average tự nó **không đủ** để kết luận nguyên nhân — cùng một con số 8.0 trên máy 4 core có thể là CPU-bound (mọi tiến trình đang tính toán) hoặc I/O-bound (mọi tiến trình đang chờ đĩa), hai nguyên nhân đòi hỏi hướng xử lý hoàn toàn khác nhau. Luôn kết hợp `wa` (iowait) trong `vmstat` để phân biệt trước khi kết luận.

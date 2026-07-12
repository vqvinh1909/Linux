---
title: "03 - Architecture"
module: 11
tags: [linux, sysadmin, module-11, architecture, diagram]
---

# 03 — Kiến trúc & Sơ đồ

## Sơ đồ 1: Vòng đời tiến trình

```
+----------------------------------------------------------------+
|                   Tien trinh cha goi fork()                    |
+----------------------------------------------------------------+
                                |
                                v
+----------------------------------------------------------------+
|        Tien trinh con: ban sao cua cha (copy-on-write)         |
+----------------------------------------------------------------+
                                |
                                v
+----------------------------------------------------------------+
|   Tien trinh con goi exec(): thay the bang chuong trinh moi    |
+----------------------------------------------------------------+
                                |
                                v
+----------------------------------------------------------------+
| Running (R) / Sleeping (S) / Stopped (T) - luan chuyen qua lai |
+----------------------------------------------------------------+
                                |
                                v
+----------------------------------------------------------------+
|                   Tien trinh ket thuc (exit)                   |
+----------------------------------------------------------------+
                                |
                                v
+----------------------------------------------------------------+
|           Zombie (Z): cho tien trinh cha goi wait()            |
+----------------------------------------------------------------+
                                |
                                v
+----------------------------------------------------------------+
|    Tien trinh cha goi wait() -> entry duoc don dep (reaped)    |
+----------------------------------------------------------------+
```

Đọc sơ đồ: giai đoạn "Zombie" là **bắt buộc**, không phải lỗi — mọi tiến trình đều đi qua trạng thái này trong khoảnh khắc ngắn giữa lúc kết thúc và lúc tiến trình cha nhận exit code. Vấn đề chỉ phát sinh khi tiến trình cha **không bao giờ** gọi `wait()` (thường do lỗi lập trình), khiến zombie tồn tại vĩnh viễn cho tới khi tiến trình cha kết thúc — lúc đó zombie được "orphan" và tiến trình `init`/PID 1 sẽ nhận nuôi (adopt) và dọn dẹp thay.

## Sơ đồ 2: Luồng gửi và xử lý Signal

```
+----------------------------------------------------------+
|    Nguoi dung / tien trinh khac goi kill(pid, signal)    |
+----------------------------------------------------------+
                             |
                             v
+----------------------------------------------------------+
|    Kernel dua signal vao hang doi cua tien trinh dich    |
+----------------------------------------------------------+
                             |
                             v
+----------------------------------------------------------+
| Tien trinh dich duoc lich CPU, kiem tra signal cho xu ly |
+----------------------------------------------------------+
                             |
                             v
                Co custom handler / bi bo qua / mac dinh?
                     /              |                \
                   Co             Bo qua            Mac dinh
                    |                |                  |
                    v                v                  v
         Chay ham xu ly rieng   Khong lam gi     Hanh vi mac dinh cua
         (vd: nap lai config)   (neu signal      signal (vd: SIGTERM
                                 cho phep bo qua)  ket thuc tien trinh)
```

Đọc sơ đồ: signal **không được xử lý ngay lập tức** khi gửi — kernel chỉ đặt nó vào hàng đợi, tiến trình đích chỉ thực sự kiểm tra và xử lý signal vào lần kế tiếp được lập lịch chạy trên CPU. Đây là lý do gửi signal tới một tiến trình đang ở D-state (chờ I/O, không được lập lịch) có thể "treo" — signal nằm chờ trong hàng đợi mà không được xử lý. `SIGKILL` và `SIGSTOP` là ngoại lệ đặc biệt: kernel xử lý trực tiếp ở mức thấp, tiến trình đích không có quyền tự định nghĩa handler hay bỏ qua.

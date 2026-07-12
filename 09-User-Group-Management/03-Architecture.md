---
title: "03 - Architecture"
module: 09
tags: [linux, sysadmin, module-09, architecture, diagram]
---

# 03 — Kiến trúc & Sơ đồ

## Sơ đồ 1: Quy trình xác thực đăng nhập

```
+-----------------------------------------------------------+
|            Nguoi dung nhap username + password            |
+-----------------------------------------------------------+
                             |
                             v
+-----------------------------------------------------------+
|   Tra /etc/passwd theo username -> UID, GID, home, shell  |
+-----------------------------------------------------------+
                             |
                             v
+-----------------------------------------------------------+
| Tra /etc/shadow theo username -> lay hash mat khau da luu |
+-----------------------------------------------------------+
                             |
                             v
+-----------------------------------------------------------+
|   Tinh hash(password vua nhap), so sanh voi hash da luu   |
+-----------------------------------------------------------+
                             |
                             v
+-----------------------------------------------------------+
|       Khop: PAM cap phien, gan UID/GID cho shell moi      |
+-----------------------------------------------------------+
```

Đọc sơ đồ: hệ thống **không bao giờ lưu mật khẩu gốc**, kể cả ở dạng mã hóa hai chiều — chỉ lưu **hash một chiều**. Khi đăng nhập, hệ thống tính hash của mật khẩu vừa nhập rồi so sánh với hash đã lưu; không có bước nào "giải mã ngược" hash để lấy lại mật khẩu gốc. PAM (Pluggable Authentication Modules) là lớp trung gian thực hiện toàn bộ bước so khớp này, cho phép cắm thêm cơ chế xác thực khác (MFA, LDAP...) mà không cần sửa từng ứng dụng — sẽ học sâu hơn ở Module 26.

## Sơ đồ 2: Quan hệ User — Group

```
+----------------------------------+
| User: alice (UID 1001, GID 1001) |
+----------------------------------+
                 |
                 v  (primary group - tu /etc/passwd)
+---------------------------------+
| Primary group: alice (GID 1001) |
+---------------------------------+
                 |
                 v  (supplementary groups - tu /etc/group)
+----------------------+     +-------------------------+
| Group: sudo (GID 27) |     | Group: docker (GID 999) |
+----------------------+     +-------------------------+
```

Đọc sơ đồ: mỗi user có đúng **một** primary group (khai báo ngay trong `/etc/passwd`, dùng làm group mặc định khi tạo file mới), nhưng có thể thuộc **nhiều** supplementary group (khai báo trong `/etc/group`, cấp thêm quyền truy cập tài nguyên — ví dụ nhóm `docker` cho phép chạy lệnh `docker` không cần `sudo`). Trên Debian/Ubuntu hiện đại, mặc định mỗi user mới có primary group **trùng tên và trùng GID với chính username đó** ("user private group scheme") thay vì dùng chung một group `users` như các Unix cổ điển.

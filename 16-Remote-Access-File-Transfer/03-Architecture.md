---
title: "03 - Architecture"
module: 16
tags: [linux, sysadmin, module-16, architecture, diagram]
---

# 03 — Kiến trúc & Sơ đồ

## Sơ đồ 1: Bắt tay thiết lập kết nối SSH

```
+-------------------------------------------------------------------------+
|                Client mo ket noi TCP toi server, cong 22                |
+-------------------------------------------------------------------------+
                                    |
                                    v
+-------------------------------------------------------------------------+
|                   Server gui Host Key cong khai cua no                  |
+-------------------------------------------------------------------------+
                                    |
                                    v
+-------------------------------------------------------------------------+
|  Client doi chieu voi ~/.ssh/known_hosts (canh bao neu khac ban da luu) |
+-------------------------------------------------------------------------+
                                    |
                                    v
+-------------------------------------------------------------------------+
| Hai ben trao doi khoa (vd Diffie-Hellman) de tao Session Key dung chung |
+-------------------------------------------------------------------------+
                                    |
                                    v
+-------------------------------------------------------------------------+
|        Tu day, moi du lieu duoc ma hoa doi xung bang Session Key        |
+-------------------------------------------------------------------------+
                                    |
                                    v
+-------------------------------------------------------------------------+
|     Bat dau giai doan xac thuc nguoi dung (password hoac public key)    |
+-------------------------------------------------------------------------+
```

Đọc sơ đồ: giai đoạn thiết lập kênh mã hóa (4 bước đầu) diễn ra **trước** và **độc lập** với việc xác thực người dùng (bước cuối). Đây là lý do dù bạn nhập sai mật khẩu, toàn bộ quá trình trao đổi trước đó (kể cả việc gõ sai mật khẩu) vẫn đã được mã hóa — không có bước nào truyền dữ liệu dạng plaintext qua mạng.

## Sơ đồ 2: Luồng xác thực bằng Public Key

```
+-------------------------------------------------------------------------------+
|              Client de xuat dang nhap bang public key voi server              |
+-------------------------------------------------------------------------------+
                                       |
                                       v
+-------------------------------------------------------------------------------+
|        Server kiem tra ~/.ssh/authorized_keys: co public key nay khong?       |
+-------------------------------------------------------------------------------+
                                       |
                                       v
+-------------------------------------------------------------------------------+
|          Co -> Server gui mot chuoi ngau nhien (challenge) cho client         |
+-------------------------------------------------------------------------------+
                                       |
                                       v
+-------------------------------------------------------------------------------+
| Client ky (sign) chuoi do bang PRIVATE KEY (khong bao gio gui private key di) |
+-------------------------------------------------------------------------------+
                                       |
                                       v
+-------------------------------------------------------------------------------+
|                Server xac minh chu ky bang PUBLIC KEY da co san               |
+-------------------------------------------------------------------------------+
                                       |
                                       v
+-------------------------------------------------------------------------------+
|            Chu ky hop le -> Cho phep dang nhap, khong can mat khau            |
+-------------------------------------------------------------------------------+
```

Đọc sơ đồ: điểm mấu chốt bảo mật của cơ chế này là **private key không bao giờ rời khỏi máy client** — server chỉ nhận được chữ ký (kết quả của việc ký challenge), không bao giờ nhận private key. Đây là lý do đăng nhập bằng key an toàn hơn mật khẩu về bản chất: mật khẩu phải "tiết lộ" chính nó (dù qua kênh mã hóa) để server so khớp, còn private key chưa từng rời máy client trong suốt quá trình.

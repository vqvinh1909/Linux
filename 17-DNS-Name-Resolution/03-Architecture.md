---
title: "03 - Architecture"
module: 17
tags: [linux, sysadmin, module-17, architecture, diagram]
---

# 03 — Kiến trúc & Sơ đồ

## Sơ đồ 1: Quy trình phân giải tên miền đầy đủ

```
+--------------------------------------------------------------------------------+
|      Ung dung hoi ten mien 'www.example.com' toi stub resolver 127.0.0.53      |
+--------------------------------------------------------------------------------+
                                        |
                                        v
+--------------------------------------------------------------------------------+
|        systemd-resolved kiem tra cache local, neu chua co thi hoi tiep         |
+--------------------------------------------------------------------------------+
                                        |
                                        v
+--------------------------------------------------------------------------------+
|          Gui truy van RECURSIVE toi DNS server cau hinh (vd 8.8.8.8)           |
+--------------------------------------------------------------------------------+
                                        |
                                        v
+--------------------------------------------------------------------------------+
|    Recursive resolver hoi ITERATIVE: Root server -> chi toi .com TLD server    |
+--------------------------------------------------------------------------------+
                                        |
                                        v
+--------------------------------------------------------------------------------+
| Recursive resolver hoi tiep: .com TLD -> chi toi authoritative cua example.com |
+--------------------------------------------------------------------------------+
                                        |
                                        v
+--------------------------------------------------------------------------------+
|  Recursive resolver hoi tiep: authoritative tra ve dia chi IP that (A record)  |
+--------------------------------------------------------------------------------+
                                        |
                                        v
+--------------------------------------------------------------------------------+
|       Ket qua duoc tra ve ung dung, dong thoi luu vao cache o nhieu tang       |
+--------------------------------------------------------------------------------+
```

Đọc sơ đồ: có **hai lớp truy vấn khác nhau** trong cùng một lần phân giải — ứng dụng thực hiện truy vấn recursive đơn giản tới `systemd-resolved`, nhưng recursive resolver ở giữa (ví dụ `8.8.8.8`) mới là bên thực hiện chuỗi truy vấn iterative đi qua root → TLD → authoritative. Cache tồn tại ở **nhiều tầng** cùng lúc (local `systemd-resolved`, recursive resolver) — đây là lý do một tên miền vừa đổi IP có thể mất một khoảng thời gian (TTL) mới thấy hiệu lực ở máy người dùng.

## Sơ đồ 2: Thứ tự tra cứu theo `nsswitch.conf`

```
+---------------------------------------------------------------+
|        Ung dung can phan giai ten (vd gethostbyname())        |
+---------------------------------------------------------------+
                               |
                               v
+---------------------------------------------------------------+
| Doc thu tu nguon trong /etc/nsswitch.conf: 'hosts: files dns' |
+---------------------------------------------------------------+
      Nguon 1: files                       Nguon 2: dns
              |                                    |
              v                                    v
   Tim trong /etc/hosts truoc          Neu KHONG thay trong files,
   (uu tien cao nhat)                   moi hoi qua stub resolver
                                         (127.0.0.53 -> DNS that)
```

Đọc sơ đồ: `/etc/hosts` luôn được kiểm tra **trước** DNS theo cấu hình mặc định — một dòng sai hoặc lỗi thời trong `/etc/hosts` sẽ **che khuất hoàn toàn** DNS record thật, dù DNS server đã trả về đúng, ứng dụng vẫn không bao giờ hỏi tới đó vì đã "tìm thấy" trong `files` trước.

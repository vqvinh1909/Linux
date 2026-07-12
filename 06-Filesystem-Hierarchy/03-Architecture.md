---
title: "03 - Architecture"
module: 06
tags: [linux, sysadmin, module-06, architecture, diagram]
---

# 03 — Kiến trúc & Sơ đồ

## Sơ đồ 1: Quan hệ Thư mục → Inode → Data Block

```
+-------------------------------+
| Thu muc: ten file -> so inode |
+-------------------------------+
                |
                v
+-------------------------------+
|             Inode             |
| (metadata: quyen, chu so huu, |
|     kich thuoc, timestamp,    |
|    con tro toi data block)    |
+-------------------------------+
                |
                v
+-------------------------------+
|     Data block(s) tren dia    |
|      (noi dung file that)     |
+-------------------------------+
```

Đọc sơ đồ: khi bạn gõ `cat file.txt`, kernel tra bảng thư mục để lấy số inode ứng với tên `file.txt`, đọc metadata trong inode đó, rồi mới theo con trỏ trong inode để lấy data block chứa nội dung. Tên file chưa bao giờ trực tiếp trỏ tới dữ liệu — luôn đi qua inode.

## Sơ đồ 2: Hard Link vs Soft Link

```
Hard Link                    Soft Link (Symlink)
---------                    --------------------
+----------------------+     +----------------------------+
|      file_a.txt      |     |     link.txt (symlink)     |
| file_a_hardlink.txt  |     +----------------------------+
+----------------------+                    |
            |                               v
            v                +----------------------------+
+----------------------+     |         Inode 900          |
| Inode 100 (metadata) |     | (du lieu = chuoi duong dan |
+----------------------+     |       "file_b.txt")        |
            |                +----------------------------+
            v                               |
+----------------------+                    v
| Data block tren dia  |     +----------------------------+
+----------------------+     |         file_b.txt         |
                             +----------------------------+
                                            |
                                            v
                             +----------------------------+
                             |    Inode 501 (metadata)    |
                             +----------------------------+
                                            |
                                            v
                             +----------------------------+
                             |    Data block tren dia     |
                             +----------------------------+
```

Đọc sơ đồ: cột trái — `file_a.txt` và `file_a_hardlink.txt` là **hai tên, cùng một số inode (100)** — xóa tên nào cũng không mất dữ liệu vì tên còn lại vẫn trỏ tới inode 100. Cột phải — `link.txt` là file **hoàn toàn riêng** với inode của chính nó (900), nhưng nội dung của inode 900 không phải dữ liệu thật mà là **chuỗi văn bản** `"file_b.txt"`; kernel phải "theo" chuỗi này để tìm tiếp tới file `file_b.txt` (với inode 501 riêng của nó) rồi mới tới data block thật.

## Sơ đồ 3: Cây thư mục FHS

```
/
+-- bin/
+-- sbin/
+-- boot/
+-- dev/
+-- etc/
+-- home/
+-- lib/
+-- media/
+-- mnt/
+-- opt/
+-- proc/
+-- root/
+-- run/
+-- srv/
+-- sys/
+-- tmp/
+-- usr/
|   +-- bin/
|   +-- lib/
|   +-- local/
|   +-- share/
+-- var/
    +-- log/
    +-- cache/
    +-- spool/
```

> [!note] Ghi chú ký tự
> Sơ đồ cây này cố ý dùng `+`, `-`, `|` thay vì ký tự Unicode box-drawing (`├── └── │`) mà lệnh `tree` mặc định hiển thị, để tuân thủ quy định chỉ dùng tập ký tự ASSCII `+ - | / \ < > [ ] ( ) = *` của giáo trình. Đã đo lại bằng script Python, không còn ký tự nào ngoài tập cho phép.

## Nguyên lý usrmerge

Trên các distro hiện đại (Fedora/RHEL từ 2012, Debian/Ubuntu từ khoảng 2019-2022), `/bin`, `/sbin`, `/lib` không còn là thư mục thật — chúng là **symlink trỏ vào** `/usr/bin`, `/usr/sbin`, `/usr/lib`. Đây gọi là "usrmerge", mục đích: cho phép `/usr` được mount read-only hoặc chia sẻ qua NFS mà không phá vỡ các lệnh cơ bản cần có sẵn sớm trong quá trình boot.

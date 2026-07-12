---
title: "03 - Architecture"
module: 19
tags: [linux, sysadmin, module-19, architecture, diagram]
---

# 03 — Kiến trúc & Sơ đồ

## Sơ đồ 1: Chuỗi Block Device → Partition → Filesystem → Mount

```
+---------------------------------------------------------------+
|   Block device tho: /dev/sdb (chua chia, khong co cau truc)   |
+---------------------------------------------------------------+
                               |
                               v
+---------------------------------------------------------------+
| Partition Table (GPT/MBR): chia thanh /dev/sdb1, /dev/sdb2... |
+---------------------------------------------------------------+
                               |
                               v
+---------------------------------------------------------------+
|  mkfs tao Filesystem tren partition (vd mkfs.ext4 /dev/sdb1)  |
+---------------------------------------------------------------+
                               |
                               v
+---------------------------------------------------------------+
|    mount gan filesystem vao mot Mount Point (vd /mnt/data)    |
+---------------------------------------------------------------+
                               |
                               v
+---------------------------------------------------------------+
| Ung dung doc/ghi file binh thuong qua duong dan /mnt/data/... |
+---------------------------------------------------------------+
```

Đọc sơ đồ: mỗi bước là một lớp trừu tượng riêng biệt — một ổ đĩa vật lý có thể chia nhiều partition, mỗi partition có thể format bằng filesystem khác nhau, và cùng một filesystem có thể mount vào các mount point khác nhau tùy thời điểm. Đây là lý do lệnh `lsblk` (xem [[04-Commands]]) hiển thị đúng cấu trúc phân cấp này — hữu ích để hình dung trước khi thao tác.

## Sơ đồ 2: Chu trình Journaling (ext4)

```
+--------------------------------------------------------------+
|     Ung dung yeu cau thay doi metadata (vd tao file moi)     |
+--------------------------------------------------------------+
                               |
                               v
+--------------------------------------------------------------+
|      Ghi truoc thay doi nay vao vung Journal (nhat ky)       |
+--------------------------------------------------------------+
                               |
                               v
+--------------------------------------------------------------+
| Danh dau 'commit' trong journal: thay doi da duoc ghi day du |
+--------------------------------------------------------------+
                               |
                               v
+--------------------------------------------------------------+
|     Ap dung thay doi that vao vi tri chinh thuc tren dia     |
+--------------------------------------------------------------+
                               |
                               v
+--------------------------------------------------------------+
|          Xoa/danh dau entry journal la da hoan tat           |
+--------------------------------------------------------------+

   Neu MAT DIEN giua chung (truoc khi hoan tat buoc cuoi):
                               |
                               v
        Khoi dong lai -> doc journal -> tim entry co 'commit'
        nhung CHUA hoan tat -> REPLAY (ap dung lai) hoac HUY BO
        thay doi do -> filesystem tro ve trang thai nhat quan
```

Đọc sơ đồ: điểm mấu chốt là journal luôn được ghi **trước** khi thay đổi thật diễn ra — nếu mất điện trước khi đánh dấu "commit", hệ thống coi như thay đổi đó **chưa từng xảy ra** (hủy bỏ an toàn); nếu mất điện sau "commit" nhưng trước khi hoàn tất ghi thật, hệ thống **replay** lại đúng thay đổi đó khi khởi động lại. Cả hai trường hợp đều đưa filesystem về trạng thái nhất quán, không cần quét toàn bộ ổ đĩa như `fsck` đầy đủ.

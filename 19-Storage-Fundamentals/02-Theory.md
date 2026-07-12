---
title: "02 - Theory"
module: 19
tags: [linux, sysadmin, module-19, theory, filesystem, partition]
---

# 02 — Lý thuyết: Block Device, Partition, Journaling, Mount

## Block Device — đơn vị lưu trữ thô

Kernel nhận diện mỗi ổ đĩa vật lý/ảo là một **block device**, xuất hiện tại `/dev/`:

| Loại thiết bị | Tên trong `/dev/` |
|---|---|
| Ổ SATA/SCSI/USB truyền thống | `/dev/sda`, `/dev/sdb`... (partition: `/dev/sda1`, `/dev/sda2`...) |
| Ổ NVMe (SSD hiện đại, kết nối PCIe) | `/dev/nvme0n1` (partition: `/dev/nvme0n1p1`, `p2`...) |
| Virtual disk (VM) | `/dev/vda`, `/dev/xvda` tùy loại hypervisor |

## Partition Table — bản đồ phân chia ổ đĩa

Đã học chi tiết ở Module 03: MBR (cũ, tối đa 4 partition chính, giới hạn 2TB) và GPT (hiện đại, tối đa 128 partition, không giới hạn 2TB, có backup header chống hỏng). **GPT là mặc định cho mọi ổ đĩa mới** trừ khi cần tương thích BIOS legacy.

## Filesystem — cấu trúc tổ chức dữ liệu trên partition

Một partition trống chỉ là không gian thô — cần `mkfs` (make filesystem) để tạo cấu trúc tổ chức (bảng inode, journal, superblock...) trước khi lưu trữ file được.

### Journaling (ext4) — chống hỏng dữ liệu khi mất điện đột ngột

`ext4` ghi lại **trước** mọi thay đổi metadata vào một vùng riêng gọi là **journal** (nhật ký), rồi mới thực sự áp dụng thay đổi vào vị trí chính thức. Nếu hệ thống mất điện giữa chừng, khi khởi động lại, filesystem chỉ cần **replay** (phát lại) journal để hoàn tất hoặc hủy bỏ thao tác dang dở — nhanh hơn nhiều so với quét toàn bộ ổ đĩa (`fsck` đầy đủ) như filesystem không journal đời cũ (ext2).

### Extent-based Allocation (XFS) — hiệu quả với file lớn

Thay vì cấp phát dữ liệu theo từng block riêng lẻ (dễ phân mảnh), XFS dùng **extent** — một vùng địa chỉ liên tục lớn được cấp phát một lần cho một file. Điều này giúp XFS đặc biệt hiệu quả với file rất lớn (database, video) và ít phân mảnh hơn theo thời gian.

## Mount — gắn filesystem vào cây thư mục

Filesystem trên một partition không tự động truy cập được — phải **mount** (gắn) vào một thư mục (mount point) trong cây thư mục hệ thống (đã học FHS ở Module 06). Trước khi mount, mount point chỉ là thư mục rỗng bình thường; sau khi mount, mọi truy cập vào thư mục đó thực chất đi vào filesystem đã gắn.

## UUID — định danh filesystem bền vững

Mỗi filesystem có một **UUID** (Universally Unique Identifier) sinh ra lúc `mkfs`, không đổi bất kể tên thiết bị (`/dev/sdb1`) có đổi hay không (tên thiết bị có thể đổi thứ tự giữa các lần boot nếu thêm/bớt ổ đĩa). Đây là lý do `/etc/fstab` chuẩn luôn dùng UUID thay vì tên thiết bị trực tiếp.

> [!warning] Luôn kiểm tra `/etc/fstab` bằng `mount -a` trước khi reboot
> Một dòng sai trong `/etc/fstab` (UUID sai, filesystem type sai, mount point không tồn tại) có thể khiến hệ thống **không boot được** hoặc rơi vào chế độ emergency (đã học ở Module 04). Luôn chạy `sudo mount -a` để kiểm tra cú pháp và khả năng mount thành công **trước khi** reboot, không bao giờ tin tưởng mù quáng vào cú pháp đã gõ đúng.

## Ưu điểm và Nhược điểm: `fdisk` vs `parted` vs `gdisk`

| Công cụ | Ưu điểm | Nhược điểm |
|---|---|---|
| `fdisk` | Có sẵn mọi distro, quen thuộc, nay đã hỗ trợ cả MBR và GPT (util-linux ≥2.23) | Giao diện tương tác từng bước, kém trực quan cho script hóa |
| `parted` | Hỗ trợ GPT tốt nhất, hỗ trợ căn chỉnh (alignment) chính xác, dùng được trực tiếp trong script (non-interactive) | Cú pháp khác biệt, cần học riêng |
| `gdisk` | Chuyên biệt cho GPT, nhiều tính năng nâng cao (chuyển đổi MBR↔GPT) | Ít phổ biến hơn, chỉ dùng cho GPT |

## FAQ

**Hỏi: Vì sao filesystem mới format xong đã chiếm một phần dung lượng dù chưa lưu file nào?**
Trả lời: `mkfs` phải dành sẵn không gian cho cấu trúc quản lý (bảng inode, journal, superblock, block bitmap...) trước khi filesystem có thể hoạt động — đây là overhead cố định, thường 1-5% dung lượng tùy loại filesystem và tham số format.

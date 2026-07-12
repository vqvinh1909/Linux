---
title: "04 - Commands"
module: 19
tags: [linux, sysadmin, module-19, commands]
---

# 04 — Lệnh: lsblk, fdisk/parted, mkfs, mount, fstab, fsck

## `lsblk` — xem cấu trúc block device

```bash
lsblk                     # xem cay phan cap disk -> partition
lsblk -f                    # them thong tin filesystem, UUID
```

## `fdisk` — tạo/sửa partition (MBR và GPT)

```bash
sudo fdisk -l                    # liet ke moi disk va partition
sudo fdisk /dev/sdb                # vao che do tuong tac cho disk /dev/sdb
```

Trong `fdisk` (tương tác): `n` (new partition), `p` (primary, chỉ MBR), `t` (đổi type), `w` (write, ghi thay đổi thật), `q` (quit không lưu).

## `parted` — khuyến nghị cho GPT, hỗ trợ script hóa

```bash
sudo parted /dev/sdb mklabel gpt              # tao GPT partition table moi (XOA SACH du lieu cu)
sudo parted /dev/sdb mkpart primary ext4 0% 100%   # tao 1 partition dung het dung luong
sudo parted /dev/sdb print                      # xem thong tin partition
```

## `mkfs` — format filesystem

```bash
sudo mkfs.ext4 /dev/sdb1
sudo mkfs.xfs /dev/sdb1
sudo mkfs.ext4 -L data-disk /dev/sdb1     # dat nhan (label) cho de nhan biet
```

## `mount` — gắn tạm thời

```bash
sudo mkdir -p /mnt/data
sudo mount /dev/sdb1 /mnt/data
mount | grep sdb1                     # xac nhan da mount dung
sudo umount /mnt/data                   # go mount
```

> [!warning] `mount` thủ công chỉ tạm thời
> Mount bằng lệnh `mount` trực tiếp **mất khi reboot** — để bền vững phải cấu hình `/etc/fstab`.

## `/etc/fstab` — mount bền vững qua reboot

```bash
blkid /dev/sdb1        # lay UUID chinh xac
```

Thêm dòng vào `/etc/fstab`:
```
UUID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx   /mnt/data   ext4   defaults   0   2
```

| Cột | Ý nghĩa |
|---|---|
| 1 | UUID (khuyến nghị) hoặc device path |
| 2 | Mount point |
| 3 | Loại filesystem |
| 4 | Options (`defaults`, `ro`, `noatime`...) |
| 5 | Dump flag (hầu như luôn `0`, tính năng cũ ít dùng) |
| 6 | Thứ tự `fsck` khi boot (`0`=bỏ qua, `1`=root, `2`=các filesystem khác) |

```bash
sudo mount -a          # kiem tra fstab, mount moi entry chua duoc mount - BAT BUOC truoc reboot
```

## `df` / `du` — giám sát dung lượng

```bash
df -h                     # dung luong con trong/da dung theo tung filesystem
df -hT                      # them cot loai filesystem
du -sh /var/log/*             # dung luong tung thu muc con (tim thu pham chiem nhieu nhat)
```

## `fsck` — kiểm tra và sửa lỗi filesystem

```bash
sudo umount /dev/sdb1          # BAT BUOC umount truoc khi fsck (khong fsck filesystem dang mount)
sudo fsck /dev/sdb1
sudo fsck -y /dev/sdb1           # tu dong tra loi 'yes' cho moi de xuat sua loi
```

> [!danger] Không bao giờ `fsck` filesystem đang mount (trừ chế độ read-only)
> Chạy `fsck` trên filesystem đang mount và đang ghi dữ liệu có thể gây hỏng dữ liệu nghiêm trọng hơn — luôn `umount` trước, hoặc kiểm tra ở chế độ read-only nếu là filesystem gốc không thể umount khi hệ thống đang chạy.

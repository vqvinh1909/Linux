---
title: "08 - Summary"
module: 19
tags: [linux, sysadmin, module-19, summary]
---

# 08 — Tóm tắt

Module này mở đầu Part III với chuỗi trừu tượng cốt lõi của storage: block device thô → partition table (GPT khuyến nghị) → filesystem (`mkfs`) → mount point. Journaling (ext4) và extent-based allocation (XFS) là hai cơ chế internal khác nhau nhằm đảm bảo tính nhất quán và hiệu năng. `/etc/fstab` dùng UUID (không dùng tên thiết bị) để mount bền vững qua reboot — và `mount -a` là bước kiểm tra bắt buộc trước khi reboot để tránh hệ thống rơi vào `emergency.target`.

**Điểm cần nhớ:**
- GPT là mặc định cho ổ đĩa mới; `parted` khuyến nghị cho GPT, `fdisk` hiện đại hỗ trợ cả hai.
- Luôn dùng UUID trong `fstab`, không dùng `/dev/sdX`.
- Luôn `mount -a` và backup `fstab` trước khi reboot.
- `df -i` kiểm tra hết inode, `df -h` kiểm tra hết dung lượng byte — hai vấn đề khác nhau.
- Luôn `umount` trước khi `fsck`.

**Tiếp theo:** [[../20-LVM/README|Module 20 — LVM]] giải quyết đúng hạn chế lớn nhất của partition truyền thống — không thể dễ dàng mở rộng dung lượng sau khi đã tạo.

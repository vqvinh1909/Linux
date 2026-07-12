---
title: "01 - Introduction"
module: 19
tags: [linux, sysadmin, module-19, introduction]
---

# 01 — Giới thiệu

## Giới thiệu

Đây là module đầu tiên của Part III — Advanced. Ở Module 03 bạn đã cài Linux với partition được installer tự tạo sẵn; ở Module 06 bạn đã học inode. Module này ghép hai mảnh kiến thức đó lại và đào sâu: tự tay tạo partition mới trên một ổ đĩa thêm vào, format bằng filesystem phù hợp, và mount bền vững để dữ liệu không "biến mất" sau reboot. Đây là kỹ năng bắt buộc khi server cần thêm dung lượng lưu trữ — tình huống cực kỳ phổ biến trong vận hành thực tế.

## Mục tiêu học tập

Xem [[README]]. Tóm tắt: block device, partition table, `fdisk`/`parted`, `mkfs`, `/etc/fstab`.

## Kiến thức nền cần có trước

- Đã hoàn thành [[../18-Firewall/README|Module 18]] (kết thúc Part II).
- Đã hiểu MBR/GPT từ [[../03-Linux-Installation/README|Module 03]] và inode từ [[../06-Filesystem-Hierarchy/README|Module 06]].

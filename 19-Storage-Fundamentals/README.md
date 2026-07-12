---
title: "Module 19 — Storage Fundamentals: Partitioning & Filesystem"
tags: [linux, sysadmin, module-19, advanced, partition, filesystem, fstab]
module: 19
part: "III - Advanced"
difficulty: Advanced
status: draft
created: 2026-07-12
prerequisites: ["[[../18-Firewall/README|Module 18]]", "[[../03-Linux-Installation/README|Module 03]]", "[[../06-Filesystem-Hierarchy/README|Module 06]]"]
next: "[[../20-LVM/README|Module 20]]"
---

# Module 19 — Storage Fundamentals: Partitioning & Filesystem

> [!info] Vị trí trong giáo trình
> Part III — Advanced · Module 19/28 (module đầu tiên Part III) · Tiên quyết: [[../18-Firewall/README|Module 18]], kiến thức MBR/GPT từ [[../03-Linux-Installation/README|Module 03]], inode từ [[../06-Filesystem-Hierarchy/README|Module 06]]

## Mục lục module

| File | Nội dung |
|---|---|
| [[01-Introduction]] | Giới thiệu, mục tiêu học tập |
| [[02-Theory]] | Block device, partition table, journaling, mount, UUID |
| [[03-Architecture]] | Sơ đồ block device → partition → filesystem → mount point, chu trình journaling |
| [[04-Commands]] | `lsblk`, `fdisk`/`parted`/`gdisk`, `mkfs`, `mount`, `/etc/fstab`, `fsck` |
| [[05-Labs]] | Tạo partition mới, format, mount bền vững qua `fstab`, mở rộng dung lượng |
| [[06-Troubleshooting]] | fstab sai làm hệ thống không boot được, filesystem full, fsck phát hiện lỗi |
| [[07-Interview]] | Câu hỏi phỏng vấn storage/filesystem |
| [[08-Summary]] | Tóm tắt, cầu nối sang Module 20 |

## Learning Objectives (tổng)

1. Giải thích chuỗi block device → partition table → filesystem → mount point.
2. Sử dụng `fdisk`/`parted`/`gdisk` để tạo/sửa partition trên cả MBR và GPT.
3. Hiểu cơ chế journaling (ext4) và extent-based allocation (XFS) ở mức internal.
4. Cấu hình mount bền vững qua `/etc/fstab` dùng UUID, tránh lỗi khiến hệ thống không boot được.
5. Giám sát và mở rộng dung lượng filesystem khi gần đầy.

## Self-Review (quy tắc tự kiểm tra)

> [!note] Đánh giá nội bộ
> - **Accuracy:** đã WebSearch xác nhận: `fdisk` hiện đại (util-linux ≥2.23) đã hỗ trợ cả MBR và GPT (không chỉ MBR như tài liệu cũ); `parted` vẫn là lựa chọn khuyến nghị cho GPT và căn chỉnh chính xác; GPT là mặc định cho mọi ổ đĩa mới năm 2026 trừ khi cần tương thích BIOS legacy; dùng UUID thay vì tên thiết bị (`/dev/sdb1`) trong `fstab` là best practice chuẩn vì tên thiết bị có thể đổi thứ tự.
> - **Completeness:** đủ bảng so sánh Ưu/Nhược điểm `fdisk` vs `parted` vs `gdisk`.
> - **Enterprise:** Lab mount bền vững + mở rộng dung lượng mô phỏng đúng thao tác sysadmin thực hiện khi server sắp hết dung lượng đĩa.
> - **ASCII Diagram:** 2 sơ đồ (chuỗi block device→partition→filesystem→mount, chu trình journaling ext4) đã đo bằng script trước khi đưa vào [[03-Architecture]].

## Cấu trúc thư mục

```
19-Storage-Fundamentals/
├── README.md ... 08-Summary.md
├── images/ labs/ scripts/
```

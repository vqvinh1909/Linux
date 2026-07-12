---
title: "Module 10 — Permission, ACL, umask"
tags: [linux, sysadmin, module-10, basic, chmod, acl, suid, sgid]
module: 10
part: "II - Intermediate"
difficulty: Intermediate
status: draft
created: 2026-07-12
prerequisites: ["[[../09-User-Group-Management/README|Module 09]]"]
next: "[[../11-Process-Management/README|Module 11]]"
---

# Module 10 — Permission, ACL, umask

> [!info] Vị trí trong giáo trình
> Part II — Intermediate · Module 10/28 · Tiên quyết: [[../09-User-Group-Management/README|Module 09 — User & Group Management]]

## Mục lục module

| File | Nội dung |
|---|---|
| [[01-Introduction]] | Giới thiệu, mục tiêu học tập |
| [[02-Theory]] | rwx, octal notation, SUID/SGID/Sticky, umask, ACL |
| [[03-Architecture]] | Sơ đồ quy trình kernel kiểm tra quyền, cấu trúc permission bit |
| [[04-Commands]] | `chmod`, `chown`, `chgrp`, `umask`, `getfacl`, `setfacl` |
| [[05-Labs]] | Phân quyền thư mục chia sẻ team, SGID cho thư mục dùng chung, ACL nâng cao |
| [[06-Troubleshooting]] | Permission denied dù quyền đúng, umask sai làm lộ file, ACL bị ghi đè bởi chmod |
| [[07-Interview]] | Câu hỏi phỏng vấn permission/ACL/SUID |
| [[08-Summary]] | Tóm tắt, cầu nối sang Module 11 |

## Learning Objectives (tổng)

1. Giải thích mô hình quyền rwx cho owner/group/other và cách biểu diễn octal.
2. Phân biệt và sử dụng đúng SUID, SGID, Sticky bit — ba bit đặc biệt hay bị hiểu sai nhất.
3. Tính toán và cấu hình `umask` để kiểm soát quyền mặc định khi tạo file/thư mục mới.
4. Sử dụng ACL (`getfacl`/`setfacl`) khi mô hình owner/group/other không đủ linh hoạt.
5. Thiết kế phân quyền thư mục chia sẻ cho team nhiều thành viên theo nguyên tắc least privilege.

## Self-Review (quy tắc tự kiểm tra)

> [!note] Đánh giá nội bộ
> - **Accuracy:** đã WebSearch xác nhận POSIX ACL vẫn là chuẩn ACL production trên ext4/XFS/Btrfs tính đến 2026 (mặc định bật khi mount); `richacl` (thay thế được đề xuất dựa trên NFSv4 ACL) **chưa bao giờ được merge vào mainline kernel** dù có patch từ 2015 — module không đề cập richacl như một lựa chọn khả dụng để tránh gây hiểu nhầm.
> - **Completeness:** đủ bảng so sánh Ưu/Nhược điểm quyền cơ bản (rwx) vs ACL.
> - **Enterprise:** Lab thiết kế thư mục chia sẻ team dùng SGID + ACL mô phỏng đúng bài toán phân quyền file server thực tế.
> - **ASCII Diagram:** 2 sơ đồ (quy trình kernel kiểm tra quyền, cấu trúc permission bit) đã đo bằng script trước khi đưa vào [[03-Architecture]].

## Cấu trúc thư mục

```
10-Permission-ACL-Umask/
├── README.md ... 08-Summary.md
├── images/ labs/ scripts/
```

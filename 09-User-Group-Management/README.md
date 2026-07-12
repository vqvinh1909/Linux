---
title: "Module 09 — User & Group Management"
tags: [linux, sysadmin, module-09, basic, useradd, passwd, shadow, sudo]
module: 09
part: "II - Intermediate"
difficulty: Intermediate
status: draft
created: 2026-07-12
prerequisites: ["[[../08-Archive-Compression/README|Module 08]]"]
next: "[[../10-Permission-ACL-Umask/README|Module 10]]"
---

# Module 09 — User & Group Management

> [!info] Vị trí trong giáo trình
> Part II — Intermediate · Module 09/28 · Tiên quyết: [[../08-Archive-Compression/README|Module 08 — Archive & Compression]]

## Mục lục module

| File | Nội dung |
|---|---|
| [[01-Introduction]] | Giới thiệu, mục tiêu học tập |
| [[02-Theory]] | `/etc/passwd`, `/etc/shadow`, `/etc/group`, UID/GID, sudo vs su |
| [[03-Architecture]] | Sơ đồ quá trình xác thực đăng nhập, quan hệ user-group |
| [[04-Commands]] | `useradd`, `usermod`, `userdel`, `groupadd`, `passwd`, `chage`, `sudo`, `su` |
| [[05-Labs]] | Tạo user/group, cấu hình sudo giới hạn, khóa tài khoản |
| [[06-Troubleshooting]] | User không đăng nhập được, sudo từ chối quyền, mật khẩu hết hạn |
| [[07-Interview]] | Câu hỏi phỏng vấn user/group/sudo |
| [[08-Summary]] | Tóm tắt, cầu nối sang Module 10 |

## Learning Objectives (tổng)

1. Giải thích cấu trúc `/etc/passwd`, `/etc/shadow`, `/etc/group` và vai trò từng trường dữ liệu.
2. Phân biệt UID/GID hệ thống và UID/GID người dùng thường; hiểu ý nghĩa UID 0 (root).
3. Quản lý vòng đời tài khoản: tạo, sửa, khóa, xóa user và group.
4. Phân biệt `sudo` và `su`; cấu hình quyền `sudo` có giới hạn qua `/etc/sudoers` / `sudoers.d`.
5. Quản lý chính sách mật khẩu (hết hạn, độ phức tạp) bằng `chage`/`passwd`.

## Self-Review (quy tắc tự kiểm tra)

> [!note] Đánh giá nội bộ
> - **Accuracy:** đã WebSearch xác nhận `UID_MIN=1000` là mặc định thống nhất trên cả Ubuntu và RHEL hiện nay (`/etc/login.defs`), UID hệ thống dùng dải 201-999 — không dùng số liệu cũ (500) của các distro đời trước.
> - **Completeness:** đủ bảng so sánh Ưu/Nhược điểm `sudo` vs `su`.
> - **Enterprise:** Lab cấu hình sudo giới hạn theo nhóm mô phỏng đúng mô hình phân quyền doanh nghiệp (least privilege), liên hệ Module 26 — Security Hardening.
> - **ASCII Diagram:** 2 sơ đồ (quy trình xác thực đăng nhập, quan hệ user-group) đã đo bằng script trước khi đưa vào [[03-Architecture]].

## Cấu trúc thư mục

```
09-User-Group-Management/
├── README.md ... 08-Summary.md
├── images/ labs/ scripts/
```

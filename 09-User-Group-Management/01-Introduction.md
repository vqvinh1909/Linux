---
title: "01 - Introduction"
module: 09
tags: [linux, sysadmin, module-09, introduction]
---

# 01 — Giới thiệu

## Giới thiệu

Mọi hệ thống doanh nghiệp đều có nhiều người dùng và nhiều mức quyền truy cập khác nhau: nhân viên chỉ đọc log, admin được cài phần mềm, dịch vụ chạy dưới tài khoản riêng không có quyền đăng nhập. Sai sót trong quản lý user/group là một trong những nguyên nhân phổ biến nhất của sự cố bảo mật (quyền quá rộng) hoặc sự cố vận hành (tài khoản dịch vụ bị khóa nhầm). Module này xây nền tảng quản lý user/group đúng chuẩn, mở đường cho phân quyền file chi tiết ở Module 10.

## Mục tiêu học tập

Xem [[README]]. Tóm tắt: `/etc/passwd`, `/etc/shadow`, UID/GID, `useradd/usermod`, `sudo` vs `su`.

## Kiến thức nền cần có trước

- Đã hoàn thành [[../08-Archive-Compression/README|Module 08]].
- Biết đọc file văn bản dạng bảng phân tách bằng dấu `:` (đã thực hành trên `/etc/passwd` ở [[../07-Text-Processing/README|Module 07]]).

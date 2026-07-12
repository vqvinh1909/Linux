---
title: "01 - Introduction"
module: 10
tags: [linux, sysadmin, module-10, introduction]
---

# 01 — Giới thiệu

## Giới thiệu

"Permission denied" là một trong những thông báo lỗi phổ biến nhất mà sysadmin gặp — và cũng là một trong những lỗi dễ debug sai nhất nếu không hiểu đúng cơ chế bên dưới. Module này giải thích chính xác cách kernel quyết định một tiến trình được phép đọc/ghi/thực thi một file hay không, mở rộng sang các bit đặc biệt (SUID/SGID/Sticky) thường gây nhầm lẫn, và ACL — công cụ khi mô hình owner/group/other cơ bản không đủ linh hoạt cho nhu cầu doanh nghiệp.

## Mục tiêu học tập

Xem [[README]]. Tóm tắt: rwx, octal, SUID/SGID/Sticky, `umask`, ACL.

## Kiến thức nền cần có trước

- Đã hoàn thành [[../09-User-Group-Management/README|Module 09]]: hiểu UID/GID, user/group.
- Biết thao tác file cơ bản từ [[../06-Filesystem-Hierarchy/README|Module 06]].

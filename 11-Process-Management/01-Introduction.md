---
title: "01 - Introduction"
module: 11
tags: [linux, sysadmin, module-11, introduction]
---

# 01 — Giới thiệu

## Giới thiệu

Server bị treo, CPU 100%, dịch vụ không phản hồi — câu hỏi đầu tiên của mọi sysadmin luôn là "tiến trình nào đang làm gì?". Module này trang bị năng lực quan sát và điều khiển tiến trình: từ chạy một script nền không bị ngắt khi đóng SSH, tới gửi đúng loại signal để một dịch vụ tắt an toàn (graceful shutdown) thay vì bị giết đột ngột, tới lên lịch tác vụ tự động chạy định kỳ.

## Mục tiêu học tập

Xem [[README]]. Tóm tắt: process state, job control, signal, `ps/top/kill/nice`, `cron/at`.

## Kiến thức nền cần có trước

- Đã hoàn thành [[../10-Permission-ACL-Umask/README|Module 10]]: hiểu UID/GID áp dụng cho tiến trình ra sao.
- Biết dùng pipe/redirection từ [[../05-Command-Line-Bash/README|Module 05]].

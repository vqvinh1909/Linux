---
title: "01 - Introduction"
module: 14
tags: [linux, sysadmin, module-14, introduction]
---

# 01 — Giới thiệu

## Giới thiệu

Ở [[../13-systemd-In-Depth/README|Module 13]] bạn đã dùng `journalctl -u` để debug service — module này giải thích sâu hơn cơ chế đằng sau: journald lưu log theo định dạng binary có cấu trúc, trong khi rsyslog kế thừa kiến trúc syslog truyền thống ghi ra file text tại `/var/log/`. Cả hai chạy song song trên hầu hết distro hiện đại. Không kiểm soát tốt log (không xoay vòng, không giới hạn dung lượng) là nguyên nhân phổ biến khiến ổ đĩa server đầy bất ngờ — module này cũng trang bị `logrotate` để giải quyết đúng vấn đề đó.

## Mục tiêu học tập

Xem [[README]]. Tóm tắt: journald vs rsyslog, `journalctl`, `logrotate`.

## Kiến thức nền cần có trước

- Đã hoàn thành [[../13-systemd-In-Depth/README|Module 13]].
- Biết dùng `grep`/`awk` từ [[../07-Text-Processing/README|Module 07]] — vẫn hữu ích khi phân tích log dạng text.

---
title: "01 - Introduction"
module: 13
tags: [linux, sysadmin, module-13, introduction]
---

# 01 — Giới thiệu

## Giới thiệu

Ở [[../04-Boot-Process/README|Module 04]] bạn đã biết systemd là PID 1, khởi động hệ thống qua các target. Module này đào sâu vào cách systemd thực sự quản lý **service** — thứ mà sysadmin tương tác hàng ngày nhiều nhất: khởi động/dừng/khởi động lại nginx, database, ứng dụng nội bộ, và tự viết unit file cho service riêng của tổ chức. Đây cũng là kiến thức nền để hiểu `systemd timer` — công cụ lên lịch hiện đại đang dần thay thế `cron` trong nhiều môi trường doanh nghiệp.

## Mục tiêu học tập

Xem [[README]]. Tóm tắt: unit type, unit file, dependency directive, `systemctl`, systemd timer.

## Kiến thức nền cần có trước

- Đã hoàn thành [[../12-Package-Management/README|Module 12]].
- Đã hiểu PID 1, target, `systemctl get-default`/`set-default` từ [[../04-Boot-Process/README|Module 04]].
- Đã biết `cron`/`at` từ [[../11-Process-Management/README|Module 11]] — dùng để so sánh với systemd timer.

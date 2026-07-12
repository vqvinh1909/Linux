---
title: "Module 13 — systemd In-Depth"
tags: [linux, sysadmin, module-13, intermediate, systemd, unit, timer]
module: 13
part: "II - Intermediate"
difficulty: Intermediate
status: draft
created: 2026-07-12
prerequisites: ["[[../12-Package-Management/README|Module 12]]", "[[../04-Boot-Process/README|Module 04]]"]
next: "[[../14-Logging/README|Module 14]]"
---

# Module 13 — systemd In-Depth

> [!info] Vị trí trong giáo trình
> Part II — Intermediate · Module 13/28 · Tiên quyết: [[../12-Package-Management/README|Module 12 — Package Management]], [[../04-Boot-Process/README|Module 04 — Boot Process]] (đã học PID 1 và tổng quan systemd)

## Mục lục module

| File | Nội dung |
|---|---|
| [[01-Introduction]] | Giới thiệu, mục tiêu học tập |
| [[02-Theory]] | Unit type, unit file structure, dependency directive, target, socket activation |
| [[03-Architecture]] | Sơ đồ quan hệ giữa các unit, quy trình khởi động một service |
| [[04-Commands]] | `systemctl`, `systemd-analyze`, `journalctl` (tổng quan) |
| [[05-Labs]] | Viết unit file service tùy chỉnh, tạo systemd timer thay cron |
| [[06-Troubleshooting]] | Service fail khi start, dependency cycle, timer không chạy |
| [[07-Interview]] | Câu hỏi phỏng vấn systemd |
| [[08-Summary]] | Tóm tắt, cầu nối sang Module 14 |

## Learning Objectives (tổng)

1. Phân biệt các loại unit systemd: service, socket, timer, target, mount, path.
2. Đọc và viết được unit file với cấu trúc `[Unit]`/`[Service]`/`[Install]` đúng chuẩn.
3. Hiểu cơ chế dependency directive (`Wants`, `Requires`, `After`, `Before`, `Conflicts`) và sự khác biệt "thứ tự" (ordering) với "phụ thuộc" (dependency).
4. Tạo systemd timer thay thế cron cho các tác vụ định kỳ, hiểu ưu thế so với cron.
5. Chẩn đoán service không khởi động được bằng `systemctl status` và `journalctl -u`.

## Self-Review (quy tắc tự kiểm tra)

> [!note] Đánh giá nội bộ
> - **Accuracy:** đã WebSearch xác nhận systemd 261 (phát hành 06/2026) là bản stable mới nhất — module tập trung vào các khái niệm cốt lõi (unit type, dependency, target, timer) đã ổn định qua nhiều năm, không phụ thuộc tính năng thử nghiệm mới (IMDS, storagectl) để tránh nội dung lỗi thời nhanh.
> - **Completeness:** đủ bảng so sánh Ưu/Nhược điểm systemd timer vs cron.
> - **Enterprise:** Lab viết unit file service tùy chỉnh cho một ứng dụng nội bộ mô phỏng đúng công việc deploy service thực tế.
> - **ASCII Diagram:** 2 sơ đồ (quan hệ giữa các unit, quy trình khởi động service) đã đo bằng script trước khi đưa vào [[03-Architecture]].

## Cấu trúc thư mục

```
13-systemd-In-Depth/
├── README.md ... 08-Summary.md
├── images/ labs/ scripts/
```

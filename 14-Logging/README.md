---
title: "Module 14 — Logging (journald, rsyslog, logrotate)"
tags: [linux, sysadmin, module-14, intermediate, journald, rsyslog, logrotate]
module: 14
part: "II - Intermediate"
difficulty: Intermediate
status: draft
created: 2026-07-12
prerequisites: ["[[../13-systemd-In-Depth/README|Module 13]]"]
next: "[[../15-Networking-Fundamentals/README|Module 15]]"
---

# Module 14 — Logging (journald, rsyslog, logrotate)

> [!info] Vị trí trong giáo trình
> Part II — Intermediate · Module 14/28 · Tiên quyết: [[../13-systemd-In-Depth/README|Module 13 — systemd In-Depth]]

## Mục lục module

| File | Nội dung |
|---|---|
| [[01-Introduction]] | Giới thiệu, mục tiêu học tập |
| [[02-Theory]] | journald vs rsyslog, log priority/facility, logrotate, log tập trung |
| [[03-Architecture]] | Sơ đồ luồng log từ tiến trình tới file/journal, cấu trúc logrotate |
| [[04-Commands]] | `journalctl`, cấu hình `rsyslog`, `logrotate` |
| [[05-Labs]] | Lọc log nâng cao, cấu hình persistent journal, viết logrotate policy |
| [[06-Troubleshooting]] | Journal chiếm hết dung lượng, log biến mất sau reboot, logrotate không chạy |
| [[07-Interview]] | Câu hỏi phỏng vấn logging |
| [[08-Summary]] | Tóm tắt, cầu nối sang Module 15 |

## Learning Objectives (tổng)

1. Phân biệt journald (binary, tích hợp systemd) và rsyslog (text, kiến trúc syslog truyền thống) — hai hệ thống chạy song song trên phần lớn distro hiện đại.
2. Hiểu khái niệm log priority (severity) và facility trong chuẩn syslog.
3. Sử dụng thành thạo `journalctl` để lọc log theo unit, thời gian, mức độ nghiêm trọng.
4. Cấu hình journal lưu trữ bền vững (persistent) thay vì chỉ trong RAM.
5. Viết chính sách xoay vòng log (`logrotate`) để tránh log chiếm hết dung lượng đĩa.

## Self-Review (quy tắc tự kiểm tra)

> [!note] Đánh giá nội bộ
> - **Accuracy:** đã WebSearch xác nhận hành vi mặc định `Storage=auto` của journald: chỉ lưu **tạm thời trong RAM** (`/run/log/journal/`, mất khi reboot) trừ khi thư mục `/var/log/journal/` tồn tại — nhiều hướng dẫn cũ khẳng định sai rằng journald luôn persistent mặc định; module nêu rõ và hướng dẫn cách bật đúng. Cũng xác nhận rsyslog và journald **chạy song song** trên RHEL/Ubuntu hiện đại, không phải journald thay thế hoàn toàn rsyslog.
> - **Completeness:** đủ bảng so sánh Ưu/Nhược điểm journald vs rsyslog.
> - **Enterprise:** Lab cấu hình forward log tới rsyslog tập trung mô phỏng bài toán log tập trung nhiều server thực tế.
> - **ASCII Diagram:** 2 sơ đồ (luồng log từ tiến trình tới lưu trữ, chu trình logrotate) đã đo bằng script trước khi đưa vào [[03-Architecture]].

## Cấu trúc thư mục

```
14-Logging/
├── README.md ... 08-Summary.md
├── images/ labs/ scripts/
```

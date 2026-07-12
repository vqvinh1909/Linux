---
title: "Module 11 — Process Management, Job Control, Signals"
tags: [linux, sysadmin, module-11, basic, process, signal, cron]
module: 11
part: "II - Intermediate"
difficulty: Intermediate
status: draft
created: 2026-07-12
prerequisites: ["[[../10-Permission-ACL-Umask/README|Module 10]]"]
next: "[[../12-Package-Management/README|Module 12]]"
---

# Module 11 — Process Management, Job Control, Signals

> [!info] Vị trí trong giáo trình
> Part II — Intermediate · Module 11/28 · Tiên quyết: [[../10-Permission-ACL-Umask/README|Module 10 — Permission, ACL, umask]]

## Mục lục module

| File | Nội dung |
|---|---|
| [[01-Introduction]] | Giới thiệu, mục tiêu học tập |
| [[02-Theory]] | Process states, fork/exec, foreground/background, signal, cron/at |
| [[03-Architecture]] | Sơ đồ vòng đời tiến trình, luồng gửi/xử lý signal |
| [[04-Commands]] | `ps`, `top`/`htop`, `kill`, `nice`/`renice`, `jobs`/`fg`/`bg`, `nohup`, `cron`, `at` |
| [[05-Labs]] | Quản lý job nền, gửi signal, lên lịch tác vụ định kỳ |
| [[06-Troubleshooting]] | Zombie process, tiến trình treo ở D state, cron không chạy |
| [[07-Interview]] | Câu hỏi phỏng vấn process/signal/cron |
| [[08-Summary]] | Tóm tắt, cầu nối sang Module 12 |

## Learning Objectives (tổng)

1. Giải thích vòng đời tiến trình: fork → exec → running → sleeping/stopped → zombie → reaped.
2. Phân biệt các process state (R/S/D/T/Z) hiển thị trong `ps`/`top`.
3. Quản lý job foreground/background trong shell (`&`, `Ctrl+Z`, `jobs`, `fg`, `bg`, `nohup`, `disown`).
4. Gửi và xử lý signal đúng cách (`SIGTERM` vs `SIGKILL` vs `SIGHUP`), hiểu vì sao `kill -9` không phải lúc nào cũng là lựa chọn đúng.
5. Lên lịch tác vụ định kỳ bằng `cron`/`at`, điều chỉnh độ ưu tiên CPU bằng `nice`/`renice`.

## Self-Review (quy tắc tự kiểm tra)

> [!note] Đánh giá nội bộ
> - **Accuracy:** đã WebSearch xác nhận 5 process state chính (R/S/D/T/Z) và ý nghĩa cột STAT của `ps` không đổi; xác nhận `htop` vẫn phổ biến hơn `top` cho công việc hàng ngày nhưng `top` vẫn là công cụ "luôn có sẵn" trên mọi distro — nêu rõ sự khác biệt về mức độ cài đặt mặc định.
> - **Completeness:** đủ bảng so sánh Ưu/Nhược điểm `cron` vs `at` vs chạy nền bằng `&`/`nohup`.
> - **Enterprise:** Lab lên lịch backup định kỳ kết hợp signal handling mô phỏng đúng công việc vận hành hàng ngày.
> - **ASCII Diagram:** 2 sơ đồ (vòng đời tiến trình, luồng gửi/xử lý signal) đã đo bằng script trước khi đưa vào [[03-Architecture]].

## Cấu trúc thư mục

```
11-Process-Management/
├── README.md ... 08-Summary.md
├── images/ labs/ scripts/
```

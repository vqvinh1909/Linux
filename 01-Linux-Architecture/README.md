---
title: "Module 01 — Linux Architecture"
tags: [linux, sysadmin, module-01, basic, kernel, architecture]
module: 01
part: "I - Basic"
difficulty: Basic
status: draft
created: 2026-07-12
prerequisites: ["[[../00-Linux-Introduction-History/README|Module 00]]"]
next: "[[../02-Virtualization-Lab-Setup/README|Module 02]]"
---

# Module 01 — Linux Architecture

> [!info] Vị trí trong giáo trình
> Part I — Basic · Module 01/28 · Tiên quyết: [[../00-Linux-Introduction-History/README|Module 00 — Linux Introduction & History]]

## Mục lục module

| File | Nội dung |
|---|---|
| [[01-Introduction]] | Giới thiệu, mục tiêu học tập, kiến thức nền cần có trước |
| [[02-Theory]] | Kernel space vs user space, monolithic kernel, system call, kernel module |
| [[03-Architecture]] | Kiến trúc kernel, thành phần, workflow, cơ chế /proc và /sys |
| [[04-Commands]] | lsmod, modprobe/insmod/rmmod, sysctl, dmesg, đọc /proc và /sys |
| [[05-Labs]] | Lab Beginner → Advanced, Enterprise Lab (kernel tuning single-host) |
| [[06-Troubleshooting]] | Lỗi module không load, sysctl sai, đọc dmesg chẩn đoán |
| [[07-Interview]] | Câu hỏi phỏng vấn liên quan tới kiến trúc kernel |
| [[08-Summary]] | Tóm tắt, key takeaways, cầu nối sang Module 02 |

## Learning Objectives (tổng)

Sau khi hoàn thành module này, người học phải:

1. Vẽ và giải thích được kiến trúc phân lớp đầy đủ của một hệ thống Linux: hardware → kernel space → ranh giới system call → user space (libc, shell, ứng dụng).
2. Giải thích được vì sao có ranh giới kernel space/user space (bảo vệ hệ thống), cơ chế phần cứng hỗ trợ ranh giới này (CPU privilege ring, MMU).
3. Phân biệt kiến trúc monolithic kernel, microkernel, hybrid kernel, và giải thích Linux thuộc loại nào cùng lý do đánh đổi (trade-off).
4. Giải thích cơ chế system call: một chương trình user space gọi tới kernel như thế nào, qua các bước cụ thể nào.
5. Sử dụng và diễn giải được nội dung của hai virtual filesystem quan trọng nhất với sysadmin: `/proc` và `/sys`.
6. Quản lý được kernel module cơ bản (xem, nạp, gỡ) và điều chỉnh tham số kernel qua `sysctl`.

## Self-Review (theo quy trình bắt buộc — xem quy tắc tự kiểm tra)

> [!note] Đánh giá nội bộ
> - **Technical Accuracy:** Đã xác minh version kernel mainline hiện hành (7.1 stable, tháng 06/2026) qua WebSearch trước khi viết ví dụ; các khái niệm kiến trúc (ring bảo vệ CPU, monolithic kernel, procfs/sysfs) là kiến thức nền tảng ổn định lâu dài, đối chiếu với Linux Kernel Documentation.
> - **Completeness:** Đã bao phủ Khái niệm, Kiến trúc, Thành phần, Workflow, Internal Working, Command, Parameters, Examples, Labs (đủ 3 mức + Enterprise dạng single-host), Troubleshooting, Common Mistakes, Interview, Best Practices, Security Notes, Performance Notes, FAQ, Summary, và bảng Ưu điểm/Nhược điểm (monolithic vs microkernel).
> - **Enterprise Review:** Enterprise Lab ở module này là kernel tuning qua sysctl cho một server đơn (single-host) — đây là công việc thực tế sysadmin hay làm, không phải kịch bản multi-VM giả tạo (multi-VM thực chiến sẽ có ở Module 28).
> - **Learning Review:** Mọi thuật ngữ mới (ring, MMU, syscall, procfs, sysfs) được định nghĩa trước khi dùng; liên kết ngược lại các khái niệm đã học ở Module 00 (kernel space đã nhắc sơ ở đó, giờ đào sâu).

## Cấu trúc thư mục

```
01-Linux-Architecture/
├── README.md
├── 01-Introduction.md
├── 02-Theory.md
├── 03-Architecture.md
├── 04-Commands.md
├── 05-Labs.md
├── 06-Troubleshooting.md
├── 07-Interview.md
├── 08-Summary.md
├── images/
├── labs/
└── scripts/
```

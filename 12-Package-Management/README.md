---
title: "Module 12 — Package Management"
tags: [linux, sysadmin, module-12, basic, apt, dnf, rpm, dpkg]
module: 12
part: "II - Intermediate"
difficulty: Intermediate
status: draft
created: 2026-07-12
prerequisites: ["[[../11-Process-Management/README|Module 11]]"]
next: "[[../13-systemd-In-Depth/README|Module 13]]"
---

# Module 12 — Package Management

> [!info] Vị trí trong giáo trình
> Part II — Intermediate · Module 12/28 · Tiên quyết: [[../11-Process-Management/README|Module 11 — Process Management]]

## Mục lục module

| File | Nội dung |
|---|---|
| [[01-Introduction]] | Giới thiệu, mục tiêu học tập |
| [[02-Theory]] | Package/repository, dependency resolution, GPG signing, APT/DPKG vs DNF/RPM |
| [[03-Architecture]] | Sơ đồ quy trình cài đặt package, cấu trúc repository |
| [[04-Commands]] | `apt`, `dpkg`, `dnf`, `rpm` |
| [[05-Labs]] | Cài/gỡ/nâng cấp package, dựng local repo, giải quyết dependency conflict |
| [[06-Troubleshooting]] | Dependency hell, GPG key lỗi, lock file bị giữ, package bị hold |
| [[07-Interview]] | Câu hỏi phỏng vấn package management |
| [[08-Summary]] | Tóm tắt, cầu nối sang Module 13 |

## Learning Objectives (tổng)

1. Giải thích khái niệm package, repository, và dependency resolution.
2. Phân biệt package manager cấp thấp (`dpkg`/`rpm` — thao tác trực tiếp trên file `.deb`/`.rpm`) và cấp cao (`apt`/`dnf` — tự động giải quyết dependency, tải từ repository).
3. Sử dụng thành thạo `apt` trên Debian/Ubuntu và `dnf` trên RHEL-family để cài, gỡ, nâng cấp, tìm kiếm package.
4. Hiểu vai trò của GPG signing trong việc xác minh tính toàn vẹn package.
5. Chẩn đoán và xử lý các lỗi package thường gặp: dependency conflict, lock file, GPG key hết hạn.

## Self-Review (quy tắc tự kiểm tra)

> [!note] Đánh giá nội bộ
> - **Accuracy:** đã WebSearch xác nhận DNF5 (viết lại bằng C++, thay Python) là mặc định từ Fedora 41 trở đi và đã áp dụng cho RHEL 10/AlmaLinux 10/Rocky Linux 10 — module dùng cú pháp DNF5 hiện hành thay vì DNF4 cũ, đồng thời ghi chú DNF4 vẫn tương thích cú pháp cơ bản.
> - **Completeness:** đủ bảng so sánh Ưu/Nhược điểm APT/DPKG vs DNF/RPM, và so sánh nhanh với định dạng universal package (Snap/Flatpak/AppImage).
> - **Enterprise:** Lab dựng local APT/DNF repository mô phỏng tình huống mạng nội bộ cách ly (air-gapped) không truy cập Internet trực tiếp.
> - **ASCII Diagram:** 2 sơ đồ (quy trình cài đặt package, cấu trúc repository) đã đo bằng script trước khi đưa vào [[03-Architecture]].

## Cấu trúc thư mục

```
12-Package-Management/
├── README.md ... 08-Summary.md
├── images/ labs/ scripts/
```

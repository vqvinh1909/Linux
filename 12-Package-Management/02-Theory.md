---
title: "02 - Theory"
module: 12
tags: [linux, sysadmin, module-12, theory, package]
---

# 02 — Lý thuyết: Package, Repository, Dependency

## Package là gì?

Một package (`.deb` cho Debian/Ubuntu, `.rpm` cho RHEL-family) là một archive có cấu trúc chuẩn hóa, gồm: binary/file thực tế, metadata (tên, phiên bản, mô tả, danh sách dependency), script cài đặt/gỡ bỏ (pre-install, post-install...), và checksum để xác minh tính toàn vẹn.

## Package manager cấp thấp vs cấp cao

| Cấp | Debian/Ubuntu | RHEL-family | Vai trò |
|---|---|---|---|
| Cấp thấp | `dpkg` | `rpm` | Cài/gỡ **trực tiếp một file package cụ thể** đã có sẵn trên đĩa, **không tự tải** hay giải quyết dependency |
| Cấp cao | `apt` (APT) | `dnf` (DNF) | Tải package từ repository, **tự động giải quyết dependency**, gọi `dpkg`/`rpm` bên dưới để thực thi cài đặt thật |

**Nguyên lý quan trọng:** `apt`/`dnf` không phải là công nghệ đóng gói khác — chúng là lớp quản lý **bên trên** `dpkg`/`rpm`, thêm khả năng tải từ mạng và tự động cài luôn các dependency còn thiếu. Khi `apt install` báo lỗi dependency mà `dpkg -i` gặp trước đó, bản chất là cùng một vấn đề nhìn từ hai lớp khác nhau.

## Repository — kho package tập trung

Repository là một máy chủ (hoặc thư mục local) chứa nhiều package cùng một file metadata index (danh sách package, phiên bản, dependency của từng package). Khi chạy `apt update`/`dnf makecache`, công cụ tải về **metadata index** này (không phải toàn bộ package) để biết phiên bản mới nhất có sẵn — đây là lý do phải chạy `update`/`makecache` trước khi cài để tránh cài phiên bản đã lỗi thời khỏi index cache cũ.

## Dependency Resolution — giải quyết phụ thuộc

Khi cài package A, nếu A cần package B (dependency) mà B chưa có, package manager cấp cao sẽ tự động tìm và cài thêm B. Bài toán trở nên phức tạp khi có **conflict**: package A cần B phiên bản ≥ 2.0, nhưng package C đã cài sẵn cần B phiên bản < 2.0 — đây là gốc rễ của "dependency hell", vấn đề mà DNF/APT hiện đại giải quyết tốt hơn nhiều so với thời kỳ chỉ có `rpm`/`dpkg` cấp thấp (thập niên 1990-2000, thời điểm các công cụ cấp cao chưa ra đời).

## GPG Signing — xác minh nguồn gốc package

Mọi repository chính thức ký số (GPG) từng package hoặc metadata index bằng private key của nhà phát triển/distro. Khi cài đặt, package manager xác minh chữ ký bằng public key đã được tin cậy từ trước (cài sẵn hoặc thêm thủ công) — đảm bảo package không bị giả mạo hay chỉnh sửa trên đường truyền (man-in-the-middle).

> [!warning] Không bao giờ tắt kiểm tra GPG để "cho nhanh"
> Một số hướng dẫn không chính thức khuyên dùng cờ như `--no-check-certificate` hoặc `[trusted=yes]` để bỏ qua lỗi GPG — đây là hành vi **cực kỳ nguy hiểm** trên production, vô hiệu hóa toàn bộ cơ chế xác minh tính toàn vẹn, mở đường cho package độc hại. Luôn chẩn đoán và sửa đúng nguyên nhân lỗi GPG (xem [[06-Troubleshooting]]).

## Ưu điểm và Nhược điểm: APT/DPKG vs DNF/RPM

| Tiêu chí | APT/DPKG (Debian/Ubuntu) | DNF/RPM (RHEL-family) |
|---|---|---|
| Tốc độ giải quyết dependency | Tốt | DNF5 (viết lại bằng C++, mặc định từ Fedora 41 và đã áp dụng cho RHEL 10/Rocky 10/AlmaLinux 10) nhanh hơn đáng kể so với DNF4 (Python) trước đây |
| Định dạng package | `.deb` | `.rpm` |
| Quản lý repository | `/etc/apt/sources.list` + `sources.list.d/` | `/etc/yum.repos.d/*.repo` |
| Rollback phiên bản cũ | Khó hơn, cần giữ file `.deb` cũ thủ công | Tương tự, `dnf history undo` hỗ trợ hoàn tác giao dịch gần nhất tốt hơn |
| Triết lý phát hành | Ubuntu: chu kỳ 6 tháng + LTS 2 năm/lần; Debian: ổn định, chu kỳ dài | RHEL: ổn định dài hạn (10 năm hỗ trợ), Fedora: cập nhật nhanh (bản thử nghiệm công nghệ mới cho RHEL) |

## So sánh nhanh với định dạng universal package (Snap/Flatpak/AppImage)

Ngoài package hệ thống truyền thống, hệ sinh thái Linux hiện đại còn có các định dạng "universal" đóng gói kèm mọi dependency vào trong chính nó — không phụ thuộc repository hệ thống:

| Định dạng | Đặc điểm | Nhược điểm chính |
|---|---|---|
| Snap (Canonical) | Tự động cập nhật, chạy sandbox | Khởi động chậm hơn (đặc biệt lần đầu), gây tranh cãi vì Ubuntu mặc định ưu tiên Snap cho một số gói |
| Flatpak | Phổ biến cho ứng dụng desktop, sandbox mạnh | Chủ yếu dùng cho GUI app, ít phù hợp cho công cụ sysadmin dòng lệnh |
| AppImage | Không cần cài đặt, chạy trực tiếp một file | Không tự động cập nhật, không quản lý tập trung được qua package manager |

**Trong ngữ cảnh sysadmin quản trị server**, package hệ thống (`.deb`/`.rpm` qua `apt`/`dnf`) vẫn là chuẩn chính — các định dạng universal chủ yếu phổ biến trên desktop Linux, ít dùng cho phần mềm hạ tầng server.

## FAQ

**Hỏi: Vì sao `apt upgrade` và `apt full-upgrade` (hay `dist-upgrade`) cho kết quả khác nhau?**
Trả lời: `apt upgrade` chỉ nâng cấp package hiện có **mà không cài thêm/gỡ bớt** package nào khác; nếu nâng cấp một package đòi hỏi cài thêm dependency mới hoặc gỡ package cũ không tương thích, `apt upgrade` sẽ **giữ nguyên, không nâng cấp** package đó. `apt full-upgrade` cho phép cài thêm/gỡ bớt package khi cần để hoàn tất nâng cấp — mạnh hơn nhưng rủi ro hơn nếu chạy không kiểm tra trước (`--dry-run` hoặc `-s`).

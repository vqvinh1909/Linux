---
title: "Module 17 — DNS & Name Resolution"
tags: [linux, sysadmin, module-17, intermediate, dns, resolved, dig]
module: 17
part: "II - Intermediate"
difficulty: Intermediate
status: draft
created: 2026-07-12
prerequisites: ["[[../16-Remote-Access-File-Transfer/README|Module 16]]"]
next: "[[../18-Firewall/README|Module 18]]"
---

# Module 17 — DNS & Name Resolution

> [!info] Vị trí trong giáo trình
> Part II — Intermediate · Module 17/28 · Tiên quyết: [[../16-Remote-Access-File-Transfer/README|Module 16 — Remote Access & File Transfer]]

## Mục lục module

| File | Nội dung |
|---|---|
| [[01-Introduction]] | Giới thiệu, mục tiêu học tập |
| [[02-Theory]] | DNS hierarchy, record type, recursive vs iterative, systemd-resolved |
| [[03-Architecture]] | Sơ đồ quy trình phân giải tên miền, thứ tự tra cứu `nsswitch.conf` |
| [[04-Commands]] | `dig`, `nslookup`, `host`, `resolvectl`, `/etc/hosts` |
| [[05-Labs]] | Tra cứu DNS record, cấu hình DNS tùy chỉnh, dùng `/etc/hosts` cho lab nội bộ |
| [[06-Troubleshooting]] | Không phân giải được tên miền, DNS cache cũ, thứ tự tra cứu sai |
| [[07-Interview]] | Câu hỏi phỏng vấn DNS |
| [[08-Summary]] | Tóm tắt, cầu nối sang Module 18 |

## Learning Objectives (tổng)

1. Giải thích kiến trúc phân cấp DNS (root, TLD, authoritative) và các loại record phổ biến.
2. Phân biệt truy vấn recursive và iterative.
3. Hiểu vai trò `systemd-resolved` và stub resolver (`127.0.0.53`) trên hệ thống hiện đại.
4. Sử dụng `dig`/`nslookup`/`host` để tra cứu và chẩn đoán DNS.
5. Cấu hình `/etc/hosts` và `nsswitch.conf` cho môi trường lab nội bộ không có DNS server riêng.

## Self-Review (quy tắc tự kiểm tra)

> [!note] Đánh giá nội bộ
> - **Accuracy:** đã WebSearch xác nhận `systemd-resolved` là DNS resolver mặc định trên Ubuntu từ 16.10 và ngày càng phổ biến trên Fedora/RHEL hiện đại, với `/etc/resolv.conf` là symlink trỏ tới `/run/systemd/resolve/stub-resolv.conf` (stub resolver tại `127.0.0.53`) — module trình bày đúng kiến trúc 2 lớp này thay vì coi `/etc/resolv.conf` là file cấu hình tĩnh trực tiếp như tài liệu cũ.
> - **Completeness:** đủ bảng so sánh Ưu/Nhược điểm recursive vs iterative resolver.
> - **Enterprise:** Lab cấu hình `/etc/hosts` cho cụm nội bộ mô phỏng tình huống lab/staging chưa có DNS server riêng.
> - **ASCII Diagram:** 2 sơ đồ (quy trình phân giải tên miền đầy đủ, thứ tự tra cứu NSS) đã đo bằng script trước khi đưa vào [[03-Architecture]].

## Cấu trúc thư mục

```
17-DNS-Name-Resolution/
├── README.md ... 08-Summary.md
├── images/ labs/ scripts/
```

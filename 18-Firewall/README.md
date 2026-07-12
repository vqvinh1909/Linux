---
title: "Module 18 — Firewall"
tags: [linux, sysadmin, module-18, intermediate, nftables, firewalld, ufw]
module: 18
part: "II - Intermediate"
difficulty: Intermediate
status: draft
created: 2026-07-12
prerequisites: ["[[../17-DNS-Name-Resolution/README|Module 17]]"]
next: "[[../19-Storage-Fundamentals/README|Module 19]]"
---

# Module 18 — Firewall

> [!info] Vị trí trong giáo trình
> Part II — Intermediate · Module 18/28 (module cuối Part II) · Tiên quyết: [[../17-DNS-Name-Resolution/README|Module 17 — DNS & Name Resolution]]

## Mục lục module

| File | Nội dung |
|---|---|
| [[01-Introduction]] | Giới thiệu, mục tiêu học tập |
| [[02-Theory]] | netfilter/nftables, stateful vs stateless, zone (firewalld), default-deny |
| [[03-Architecture]] | Sơ đồ luồng packet qua netfilter, kiến trúc 3 lớp firewall hiện đại |
| [[04-Commands]] | `nft`, `firewalld`/`firewall-cmd`, `ufw` |
| [[05-Labs]] | Mở/đóng port, cấu hình zone, chính sách default-deny cho cụm 3 VM |
| [[06-Troubleshooting]] | Kết nối bị chặn không rõ lý do, rule đúng nhưng không có hiệu lực, tự khóa mình ngoài SSH |
| [[07-Interview]] | Câu hỏi phỏng vấn firewall |
| [[08-Summary]] | Tóm tắt Part II, cầu nối sang Part III |

## Learning Objectives (tổng)

1. Giải thích kiến trúc netfilter/nftables và vì sao nó thay thế iptables làm chuẩn kernel-level.
2. Phân biệt firewall stateful và stateless.
3. Sử dụng `firewalld`/`firewall-cmd` (RHEL-family, khái niệm zone) và `ufw` (Ubuntu, cú pháp đơn giản).
4. Viết rule `nftables` trực tiếp cho tình huống cần kiểm soát chi tiết.
5. Áp dụng nguyên tắc default-deny (chặn mặc định, chỉ mở cổng cần thiết) cho cụm server thực tế.

## Self-Review (quy tắc tự kiểm tra)

> [!note] Đánh giá nội bộ
> - **Accuracy:** đã WebSearch xác nhận `nftables` là backend kernel-level mặc định từ RHEL 8+/Debian 10+/Ubuntu 20.10+ (2019-2020 trở đi); `firewalld` dùng `nftables` làm backend mặc định trên RHEL-family; lệnh `iptables` trên hệ thống hiện đại thực chất chạy qua lớp tương thích `iptables-nft`, không còn là kernel module iptables gốc — module trình bày đúng kiến trúc 3 lớp (kernel nftables → frontend firewalld/ufw → compat iptables-nft) thay vì dạy iptables như công nghệ độc lập.
> - **Completeness:** đủ bảng so sánh Ưu/Nhược điểm `firewalld` vs `ufw` vs `nft` trực tiếp.
> - **Enterprise:** Lab áp dụng default-deny cho cụm 3 VM (web01/db01/backup01) mô phỏng đúng chính sách bảo mật mạng chuẩn doanh nghiệp.
> - **ASCII Diagram:** 2 sơ đồ (luồng packet qua netfilter hooks, kiến trúc 3 lớp firewall hiện đại) đã đo bằng script trước khi đưa vào [[03-Architecture]].

## Cấu trúc thư mục

```
18-Firewall/
├── README.md ... 08-Summary.md
├── images/ labs/ scripts/
```

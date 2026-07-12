---
title: "Module 15 — Networking Fundamentals"
tags: [linux, sysadmin, module-15, intermediate, tcpip, netplan, networkmanager]
module: 15
part: "II - Intermediate"
difficulty: Intermediate
status: draft
created: 2026-07-12
prerequisites: ["[[../14-Logging/README|Module 14]]"]
next: "[[../16-Remote-Access-File-Transfer/README|Module 16]]"
---

# Module 15 — Networking Fundamentals

> [!info] Vị trí trong giáo trình
> Part II — Intermediate · Module 15/28 · Tiên quyết: [[../14-Logging/README|Module 14 — Logging]]

## Mục lục module

| File | Nội dung |
|---|---|
| [[01-Introduction]] | Giới thiệu, mục tiêu học tập |
| [[02-Theory]] | TCP/IP model, địa chỉ IPv4/CIDR, MAC/ARP, TCP vs UDP, routing cơ bản |
| [[03-Architecture]] | Sơ đồ đóng gói dữ liệu qua các tầng, quy trình phân giải ARP |
| [[04-Commands]] | `ip`, `nmcli`, Netplan, `ping`/`traceroute`/`ss` |
| [[05-Labs]] | Cấu hình IP tĩnh, subnet, kiểm tra kết nối, đọc bảng định tuyến |
| [[06-Troubleshooting]] | Không kết nối được mạng, sai default gateway, xung đột IP |
| [[07-Interview]] | Câu hỏi phỏng vấn TCP/IP cơ bản |
| [[08-Summary]] | Tóm tắt, cầu nối sang Module 16 |

## Learning Objectives (tổng)

1. Giải thích mô hình TCP/IP 4 tầng và vai trò từng tầng.
2. Tính toán địa chỉ mạng, địa chỉ broadcast, dải host từ ký hiệu CIDR.
3. Phân biệt TCP và UDP, hiểu khi nào ứng dụng chọn giao thức nào.
4. Cấu hình địa chỉ IP tĩnh bằng Netplan (Ubuntu) và NetworkManager/`nmcli` (RHEL-family).
5. Sử dụng `ip`, `ping`, `traceroute`, `ss` để chẩn đoán kết nối mạng cơ bản.

## Self-Review (quy tắc tự kiểm tra)

> [!note] Đánh giá nội bộ
> - **Accuracy:** đã WebSearch xác nhận kiến trúc mạng hiện tại của Ubuntu: Netplan là lớp trừu tượng đọc YAML từ `/etc/netplan/`, render ra `systemd-networkd` (mặc định trên server) hoặc NetworkManager (mặc định trên desktop, tích hợp hai chiều với Netplan từ Ubuntu 23.10+); RHEL-family dùng NetworkManager/`nmcli` làm công cụ chính — module trình bày đúng phân biệt server/desktop này thay vì coi một công cụ là chuẩn duy nhất.
> - **Completeness:** đủ bảng so sánh Ưu/Nhược điểm TCP vs UDP.
> - **Enterprise:** Lab cấu hình IP tĩnh cho các VM `web01`/`db01`/`backup01` (đã tạo từ Module 02) mô phỏng đúng bước đầu tiên khi provisioning server thật.
> - **ASCII Diagram:** 2 sơ đồ (đóng gói dữ liệu qua các tầng, quy trình phân giải ARP) đã đo bằng script trước khi đưa vào [[03-Architecture]].

## Cấu trúc thư mục

```
15-Networking-Fundamentals/
├── README.md ... 08-Summary.md
├── images/ labs/ scripts/
```

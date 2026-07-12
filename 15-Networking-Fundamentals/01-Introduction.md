---
title: "01 - Introduction"
module: 15
tags: [linux, sysadmin, module-15, introduction]
---

# 01 — Giới thiệu

## Giới thiệu

Ở Module 14 bạn đã gửi log qua mạng tới một server tập trung — nhưng chưa hiểu chuyện gì thực sự xảy ra bên dưới khi gõ một địa chỉ IP. Module này xây nền tảng TCP/IP: cách dữ liệu được đóng gói qua từng tầng, cách hai máy tìm thấy nhau trên cùng mạng LAN (ARP), cách tính subnet, và cách cấu hình địa chỉ IP đúng chuẩn trên Ubuntu (Netplan) lẫn RHEL-family (NetworkManager). Đây là nền tảng bắt buộc trước khi học SSH, DNS, Firewall ở các module tiếp theo.

## Mục tiêu học tập

Xem [[README]]. Tóm tắt: TCP/IP model, CIDR, TCP vs UDP, `ip`/`nmcli`/Netplan.

## Kiến thức nền cần có trước

- Đã hoàn thành [[../14-Logging/README|Module 14]].
- Đã có các VM `web01`/`db01`/`backup01` từ [[../02-Virtualization-Lab-Setup/README|Module 02]] — dùng lại cho lab module này.

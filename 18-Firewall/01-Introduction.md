---
title: "01 - Introduction"
module: 18
tags: [linux, sysadmin, module-18, introduction]
---

# 01 — Giới thiệu

## Giới thiệu

Module này khép lại Part II với lớp phòng thủ mạng cơ bản nhất: firewall. Trước khi nói tới SSH hardening (Module 26) hay VPN, mọi server production cần trả lời được câu hỏi "port nào được mở, port nào bị chặn, và tại sao". Nhiều tài liệu vẫn dạy `iptables` như công nghệ độc lập — thực tế trên hệ thống hiện đại, `iptables` chỉ còn là lớp tương thích chạy trên nền `nftables`, và `firewalld`/`ufw` mới là công cụ sysadmin thực sự thao tác hàng ngày.

## Mục tiêu học tập

Xem [[README]]. Tóm tắt: netfilter/nftables, stateful firewall, `firewalld`/`ufw`, default-deny.

## Kiến thức nền cần có trước

- Đã hoàn thành [[../17-DNS-Name-Resolution/README|Module 17]].
- Hiểu TCP/UDP port từ [[../15-Networking-Fundamentals/README|Module 15]].

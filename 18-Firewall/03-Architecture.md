---
title: "03 - Architecture"
module: 18
tags: [linux, sysadmin, module-18, architecture, diagram]
---

# 03 — Kiến trúc & Sơ đồ

## Sơ đồ 1: Luồng gói tin qua netfilter (đơn giản hóa, tập trung INPUT)

```
+---------------------------------------------------------------------------+
|               Goi tin den tu mang ngoai (network interface)               |
+---------------------------------------------------------------------------+
                                     |
                                     v
+---------------------------------------------------------------------------+
|                  Hook PREROUTING: xu ly som (vd NAT dich)                 |
+---------------------------------------------------------------------------+
                                     |
                                     v
+---------------------------------------------------------------------------+
| Quyet dinh dinh tuyen: goi tin danh cho MAY NAY hay chi di qua (forward)? |
+---------------------------------------------------------------------------+
                                     |
                                     v
+---------------------------------------------------------------------------+
|    Danh cho may nay -> Hook INPUT: doi chieu voi cac rule (table/chain)   |
+---------------------------------------------------------------------------+
                                     |
                                     v
+---------------------------------------------------------------------------+
|     Rule khop 'accept' -> Chuyen cho tien trinh local (vd sshd, nginx)    |
+---------------------------------------------------------------------------+
                                     |
                                     v
+---------------------------------------------------------------------------+
|  Rule khop 'drop'/'reject' -> Goi tin bi loai bo, khong den duoc ung dung |
+---------------------------------------------------------------------------+
```

Đọc sơ đồ: rule firewall chặn/cho phép gói tin **trước khi** nó tới được ứng dụng — một service đang chạy đúng (`systemctl status` báo active) vẫn có thể không nhận được kết nối nào nếu bị chặn ở tầng `INPUT` này. Đây là lý do khi debug "không kết nối được service", cần kiểm tra cả tầng ứng dụng (Module 13) **và** tầng firewall — hai nguyên nhân hoàn toàn khác nhau nhưng triệu chứng bên ngoài giống hệt nhau (connection timeout/refused).

## Sơ đồ 2: Kiến trúc 3 lớp firewall hiện đại

```
+----------------------------------------------------------------------------+
|     Frontend sysadmin dung hang ngay: firewalld (RHEL) / ufw (Ubuntu)      |
|----------------------------------------------------------------------------|
| +------------------------------------------------------------------------+ |
| | Lop tuong thich: iptables-nft (dich cu phap iptables cu sang nftables) | |
| |------------------------------------------------------------------------| |
| |               +----------------------------------------+               | |
| |               | Kernel: nftables (netfilter framework) |               | |
| |               +----------------------------------------+               | |
| +------------------------------------------------------------------------+ |
+----------------------------------------------------------------------------+
```

Đọc sơ đồ: dù sysadmin gõ lệnh `firewall-cmd`, `ufw`, hay thậm chí `iptables` kiểu cũ, **tất cả cuối cùng đều sinh ra rule `nftables`** chạy trong kernel — đây là điểm hội tụ chung. `firewalld`/`ufw` là lớp trừu tượng dễ dùng nhất cho công việc hàng ngày; `iptables-nft` chỉ tồn tại để tương thích ngược với script/thói quen cũ; hiểu đúng `nftables` ở lớp trong cùng giúp debug được cả khi frontend không đủ linh hoạt cho một tình huống cụ thể.

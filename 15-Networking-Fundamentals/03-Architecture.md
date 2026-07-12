---
title: "03 - Architecture"
module: 15
tags: [linux, sysadmin, module-15, architecture, diagram]
---

# 03 — Kiến trúc & Sơ đồ

## Sơ đồ 1: Đóng gói dữ liệu qua các tầng (Encapsulation)

```
+---------------------------------------------------------+
|         Ethernet Header (Link - MAC nguon/dich)         |
|---------------------------------------------------------|
| +-----------------------------------------------------+ |
| |     IP Header (Internet - dia chi IP nguon/dich)    | |
| |-----------------------------------------------------| |
| | +-------------------------------------------------+ | |
| | | TCP/UDP Header (Transport - so port nguon/dich) | | |
| | |-------------------------------------------------| | |
| | |     +-------------------------------------+     | | |
| | |     | Du lieu ung dung (vd: HTTP request) |     | | |
| | |     +-------------------------------------+     | | |
| | +-------------------------------------------------+ | |
| +-----------------------------------------------------+ |
+---------------------------------------------------------+
```

Đọc sơ đồ: dữ liệu ứng dụng được **bọc thêm một lớp header** ở mỗi tầng khi đi xuống (Transport → Internet → Link), mỗi header chứa thông tin cần thiết cho đúng tầng đó (port cho Transport, IP cho Internet, MAC cho Link). Máy nhận thực hiện quá trình **ngược lại** — gỡ từng lớp header từ ngoài vào trong (Link → Internet → Transport → Application) để lấy lại dữ liệu gốc.

## Sơ đồ 2: Quy trình phân giải ARP

```
+------------------------------------------------------------------+
|    May A can gui goi tin toi IP 192.168.1.20 (cung mang LAN)     |
+------------------------------------------------------------------+
                                 |
                                 v
+------------------------------------------------------------------+
|        A kiem tra ARP cache: da biet MAC cua IP nay chua?        |
+------------------------------------------------------------------+
                                 |
                                 v
+------------------------------------------------------------------+
| Chua biet -> A gui ARP Request (broadcast toi FF:FF:FF:FF:FF:FF) |
+------------------------------------------------------------------+
                                 |
                                 v
+------------------------------------------------------------------+
| Moi may trong LAN nhan duoc, chi may co IP 192.168.1.20 tra loi  |
+------------------------------------------------------------------+
                                 |
                                 v
+------------------------------------------------------------------+
|    May do gui ARP Reply (unicast) kem MAC address that cua no    |
+------------------------------------------------------------------+
                                 |
                                 v
+------------------------------------------------------------------+
|   A luu vao ARP cache, gui goi tin that toi dung MAC vua biet    |
+------------------------------------------------------------------+
```

Đọc sơ đồ: ARP chỉ hoạt động **trong phạm vi cùng mạng LAN** (broadcast không vượt qua router). Khi đích ở mạng khác, máy nguồn thực chất phân giải MAC của **default gateway**, không phải MAC của đích thật — gateway mới là bên chịu trách nhiệm định tuyến tiếp. `arp -a` hoặc `ip neigh` cho phép xem ARP cache hiện tại (xem [[04-Commands]]).

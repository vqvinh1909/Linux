---
title: "08 - Summary"
module: 15
tags: [linux, sysadmin, module-15, summary]
---

# 08 — Tóm tắt

Module này xây nền tảng TCP/IP: dữ liệu đi qua 4 tầng (Application/Transport/Internet/Link), mỗi tầng bọc thêm header riêng (encapsulation). CIDR biểu diễn phần mạng/host của địa chỉ IPv4, tính được số host khả dụng bằng 2^(32-bit mạng)-2. ARP phân giải IP sang MAC trong cùng LAN; ra ngoài LAN, gói tin luôn đi qua default gateway. TCP đảm bảo tin cậy với chi phí tốc độ, UDP nhanh nhưng không đảm bảo — chọn giao thức tùy nhu cầu ứng dụng. Netplan là lớp cấu hình trên Ubuntu, render ra `systemd-networkd` (server) hoặc NetworkManager (desktop); RHEL-family dùng NetworkManager/`nmcli` trực tiếp.

**Điểm cần nhớ:**
- `ip addr add`/`ip route add` chỉ tạm thời — cấu hình bền vững qua Netplan/`nmcli`.
- Luôn `netplan try` trước `netplan apply` khi sửa mạng qua SSH.
- ARP chỉ hoạt động trong cùng LAN; ra ngoài LAN phân giải MAC của gateway, không phải đích thật.
- Debug mạng theo thứ tự tầng: IP hợp lệ → gateway → Internet → DNS.

**Tiếp theo:** [[../16-Remote-Access-File-Transfer/README|Module 16 — Remote Access & File Transfer]] dùng chính nền tảng TCP/IP vừa học để đào sâu SSH — công cụ truy cập từ xa quan trọng nhất của sysadmin.

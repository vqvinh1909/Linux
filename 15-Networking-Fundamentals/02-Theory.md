---
title: "02 - Theory"
module: 15
tags: [linux, sysadmin, module-15, theory, tcpip, cidr]
---

# 02 — Lý thuyết: TCP/IP, CIDR, ARP, TCP vs UDP

## Mô hình TCP/IP 4 tầng

| Tầng | Vai trò | Ví dụ giao thức/đơn vị dữ liệu |
|---|---|---|
| Application | Giao thức ứng dụng | HTTP, SSH, DNS |
| Transport | Vận chuyển đầu-cuối, chia port | TCP, UDP (đơn vị: segment/datagram) |
| Internet | Định tuyến giữa các mạng | IP, ICMP, ARP (đơn vị: packet) |
| Link (Network Access) | Truyền vật lý trong cùng mạng LAN | Ethernet, Wi-Fi (đơn vị: frame) |

**Nguyên lý đóng gói (encapsulation):** dữ liệu ứng dụng đi từ tầng trên xuống tầng dưới, mỗi tầng **bọc thêm header riêng** của mình quanh dữ liệu tầng trên — xem sơ đồ chi tiết ở [[03-Architecture]].

## Địa chỉ IPv4 và CIDR

Địa chỉ IPv4 gồm 32 bit, biểu diễn dạng 4 nhóm số thập phân (`192.168.1.10`). Ký hiệu CIDR (`/24`) cho biết bao nhiêu bit đầu là **phần mạng** (network), phần còn lại là **phần host**.

| Ví dụ | Số bit mạng | Subnet mask | Số host khả dụng |
|---|---|---|---|
| `192.168.1.0/24` | 24 | `255.255.255.0` | 254 (256 - địa chỉ mạng - địa chỉ broadcast) |
| `192.168.1.0/26` | 26 | `255.255.255.192` | 62 |
| `10.0.0.0/8` | 8 | `255.0.0.0` | 16,777,214 |

**Công thức nhanh:** số host khả dụng = 2^(32-số bit mạng) - 2 (trừ địa chỉ mạng và địa chỉ broadcast, cả hai không gán được cho host).

## MAC Address và ARP

Mỗi network interface có một **MAC address** (48 bit, gắn phần cứng) dùng để định danh trong tầng Link — khác hoàn toàn địa chỉ IP (tầng Internet, có thể đổi). Khi máy A muốn gửi gói tin tới máy B **trong cùng mạng LAN**, A cần biết MAC address của B tương ứng với IP đã biết — đây là vai trò của **ARP (Address Resolution Protocol)**: A gửi broadcast hỏi "ai có IP này", máy sở hữu IP đó trả lời kèm MAC address của mình.

## TCP vs UDP

| Tiêu chí | TCP | UDP |
|---|---|---|
| Kết nối | Hướng kết nối (connection-oriented), bắt tay 3 bước (3-way handshake) trước khi truyền | Không kết nối (connectionless), gửi thẳng không cần bắt tay |
| Đảm bảo truyền tin | Có — tự động phát lại gói mất, sắp xếp đúng thứ tự | Không — gói có thể mất, đến sai thứ tự, ứng dụng tự lo nếu cần |
| Tốc độ/overhead | Chậm hơn, overhead cao hơn (header lớn hơn, cơ chế xác nhận) | Nhanh hơn, overhead thấp |
| Ứng dụng điển hình | HTTP/HTTPS, SSH, truyền file (cần toàn vẹn dữ liệu) | DNS query, streaming video/voice, game online (cần tốc độ, chấp nhận mất gói nhỏ) |

## Routing cơ bản

Khi đích **không nằm trong cùng mạng LAN**, gói tin phải đi qua **default gateway** (router) — máy nguồn không cần biết đường đi toàn bộ, chỉ cần gửi cho gateway, gateway tự quyết định bước tiếp theo dựa trên bảng định tuyến của chính nó. Đây là nguyên lý "định tuyến từng chặng" (hop-by-hop routing), không có máy nào biết trước toàn bộ đường đi.

## Ưu điểm và Nhược điểm: TCP vs UDP

| Tiêu chí | TCP | UDP |
|---|---|---|
| Ưu điểm | Tin cậy, tự phục hồi khi mất gói, đúng thứ tự | Nhanh, độ trễ thấp, ít overhead |
| Nhược điểm | Chậm hơn, tốn tài nguyên duy trì kết nối | Không đảm bảo tin cậy, ứng dụng phải tự xử lý nếu cần |
| Khi nào dùng | Cần toàn vẹn dữ liệu tuyệt đối (web, SSH, database) | Cần tốc độ, chấp nhận mất mát nhỏ (DNS, video call) |

## FAQ

**Hỏi: Vì sao DNS dùng UDP nhưng đôi khi lại dùng TCP?**
Trả lời: DNS query thông thường (nhỏ, dưới 512 byte truyền thống) dùng UDP vì nhanh và đủ tin cậy cho một truy vấn đơn giản. Khi response quá lớn để vừa một gói UDP (ví dụ zone transfer giữa các DNS server, hoặc dùng DNSSEC), DNS tự động chuyển sang TCP để đảm bảo truyền đủ và đúng thứ tự — chi tiết học ở Module 17.

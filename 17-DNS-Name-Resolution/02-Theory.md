---
title: "02 - Theory"
module: 17
tags: [linux, sysadmin, module-17, theory, dns]
---

# 02 — Lý thuyết: DNS Hierarchy, Record, Resolver

## Kiến trúc phân cấp DNS

DNS tổ chức theo cây phân cấp, đọc từ phải sang trái trong một tên miền: `www.example.com.` (dấu `.` cuối cùng, thường ẩn, đại diện gốc):

| Tầng | Ví dụ | Vai trò |
|---|---|---|
| Root | `.` | 13 cụm root server toàn cầu, biết TLD server nào quản lý `.com`, `.org`... |
| TLD (Top-Level Domain) | `.com` | Biết authoritative server nào quản lý `example.com` |
| Authoritative | `example.com` | Server thực sự lưu trữ record của tên miền này (A, MX, TXT...) |

Không server nào biết toàn bộ Internet — mỗi tầng chỉ biết "hỏi tầng tiếp theo ở đâu", tương tự nguyên lý hop-by-hop routing đã học ở Module 15.

## Record Type phổ biến

| Loại record | Vai trò |
|---|---|
| `A` | Ánh xạ tên miền → địa chỉ IPv4 |
| `AAAA` | Ánh xạ tên miền → địa chỉ IPv6 |
| `CNAME` | Bí danh (alias) trỏ tới một tên miền khác |
| `MX` | Mail server chịu trách nhiệm nhận email cho tên miền |
| `TXT` | Dữ liệu text tùy ý (thường dùng xác minh domain, cấu hình SPF/DKIM chống spam) |
| `NS` | Chỉ định authoritative name server cho tên miền |
| `PTR` | Ánh xạ ngược: địa chỉ IP → tên miền (reverse DNS) |

## Recursive vs Iterative Resolution

| Loại | Ai làm việc nặng | Ví dụ |
|---|---|---|
| **Recursive** | Resolver (thường là DNS server ISP hoặc `8.8.8.8`) tự đi hỏi hộ toàn bộ chuỗi root→TLD→authoritative, chỉ trả về **kết quả cuối cùng** cho client | Máy người dùng hỏi DNS server của ISP |
| **Iterative** | Mỗi server chỉ trả lời "tôi không biết, nhưng hỏi server X" — bên hỏi (thường chính là recursive resolver) phải tự đi tiếp từng bước | Recursive resolver hỏi lần lượt root → TLD → authoritative |

**Nguyên lý:** máy người dùng hầu như luôn thực hiện truy vấn **recursive** (nhàn nhã, chỉ hỏi một lần), còn recursive resolver "ở giữa" mới là bên thực hiện các truy vấn **iterative** đi khắp hệ thống phân cấp thay cho người dùng.

## `systemd-resolved` — kiến trúc DNS resolver hiện đại

Trên hệ thống Linux hiện đại (Ubuntu từ 16.10, ngày càng phổ biến trên Fedora/RHEL), `/etc/resolv.conf` **không còn** là file cấu hình tĩnh đọc trực tiếp — nó là **symlink** trỏ tới `/run/systemd/resolve/stub-resolv.conf`, file này chỉ chứa **một DNS server duy nhất: `127.0.0.53`** (localhost, cổng chuẩn 53).

> [!note] Vì sao chỉ thấy `127.0.0.53` trong `resolv.conf`?
> `127.0.0.53` là **stub resolver** do `systemd-resolved` chạy — mọi ứng dụng gửi truy vấn DNS tới địa chỉ local này, `systemd-resolved` mới là bên thực sự chuyển tiếp truy vấn ra DNS server thật (ví dụ từ DHCP hoặc cấu hình tĩnh), có cache riêng, hỗ trợ nhiều interface với DNS server khác nhau cùng lúc (hữu ích khi có VPN). Đây **không phải** lỗi hay cấu hình sai — là kiến trúc thiết kế có chủ đích.

## Thứ tự tra cứu: `nsswitch.conf`

File `/etc/nsswitch.conf` quyết định **thứ tự nguồn tra cứu** khi hệ thống cần phân giải tên (không chỉ DNS — còn user/group, v.v.):

```
hosts: files dns
```

Nghĩa là: kiểm tra `/etc/hosts` (`files`) **trước**, chỉ hỏi DNS (`dns`) nếu không tìm thấy trong đó — đây là lý do một entry sai trong `/etc/hosts` có thể "che" mất DNS record thật, khiến việc debug dễ nhầm lẫn.

## Ưu điểm và Nhược điểm: Recursive vs Iterative (góc nhìn triển khai DNS server)

| Tiêu chí | Recursive Resolver | Authoritative Server (chỉ trả lời iterative) |
|---|---|---|
| Ưu điểm | Tiện cho client (một truy vấn, một kết quả), có cache giảm tải hệ thống | Tải nhẹ hơn nhiều (không phải tự đi hỏi hộ), bảo mật hơn (giảm bề mặt tấn công cache poisoning) |
| Nhược điểm | Tốn tài nguyên hơn (phải tự đi toàn bộ chuỗi phân giải, duy trì cache) | Không tiện cho client thông thường, chỉ phù hợp vai trò "biết câu trả lời của chính mình" |
| Vai trò thực tế | DNS server ISP, `8.8.8.8`, `1.1.1.1` | Root server, TLD server, name server riêng của từng tên miền |

## FAQ

**Hỏi: Sửa `/etc/resolv.conf` trực tiếp có tác dụng không trên hệ thống dùng `systemd-resolved`?**
Trả lời: Nếu là symlink trỏ tới `stub-resolv.conf`, sửa trực tiếp sẽ **bị ghi đè** lại bởi `systemd-resolved` ở lần cập nhật tiếp theo (ví dụ khi DHCP renew). Cách đúng là cấu hình qua Netplan (`nameservers:`, đã học ở Module 15) hoặc `resolvectl` (xem [[04-Commands]]), để `systemd-resolved` quản lý nhất quán.

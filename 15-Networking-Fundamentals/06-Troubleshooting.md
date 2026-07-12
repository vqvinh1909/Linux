---
title: "06 - Troubleshooting"
module: 15
tags: [linux, sysadmin, module-15, troubleshooting]
---

# 06 — Troubleshooting

## Sự cố 1: Máy không kết nối được Internet dù có địa chỉ IP

**Chẩn đoán theo thứ tự (từ tầng thấp lên cao):**
```bash
ip addr show                  # co dia chi IP hop le khong
ip route show                   # co default gateway khong
ping -c 2 <IP cua gateway>        # ping duoc gateway khong (tang Link/Internet)
ping -c 2 8.8.8.8                   # ping duoc IP ngoai Internet khong (tang Internet, loai tru DNS)
ping -c 2 google.com                  # phan giai duoc ten mien khong (tang ung dung, DNS)
```

**Nguyên lý chẩn đoán:** đi từ tầng thấp lên tầng cao (địa chỉ IP hợp lệ → gateway phản hồi → Internet phản hồi → DNS hoạt động) giúp khoanh vùng chính xác lớp nào đang gặp vấn đề, tránh đoán mò.

## Sự cố 2: Sai default gateway

**Triệu chứng:** ping được các máy trong cùng LAN nhưng không ra được Internet.

**Chẩn đoán:**
```bash
ip route show default
```

**Khắc phục:** sửa lại route qua Netplan/`nmcli` (xem [[04-Commands]]) — không sửa tạm bằng `ip route` vì sẽ mất khi reboot.

## Sự cố 3: Xung đột địa chỉ IP (IP conflict)

**Triệu chứng:** kết nối mạng chập chờn, đôi khi mất kết nối đột ngột, log kernel báo "duplicate address detected".

**Chẩn đoán:**
```bash
ip neigh show | grep <IP nghi ngo>
arping -D -I eth0 <IP nghi ngo>     # kiem tra co may khac dang dung IP nay khong
```

**Nguyên nhân gốc:** hai máy trong cùng mạng LAN được gán cùng một địa chỉ IP tĩnh (thường do lỗi thao tác thủ công hoặc chồng chéo giữa dải IP tĩnh và dải DHCP).

## Sự cố 4: `netplan apply` làm mất kết nối SSH

**Nguyên nhân gốc:** cấu hình YAML sai (interface sai tên, IP sai subnet) khiến interface mạng bị đưa về trạng thái không đúng, cắt đứt phiên SSH đang dùng để sửa chính nó.

**Phòng ngừa:** luôn dùng `sudo netplan try` (tự động rollback sau 120 giây nếu không xác nhận) thay vì `netplan apply` trực tiếp khi sửa cấu hình mạng từ xa qua SSH.

**Khắc phục khi đã xảy ra:** cần truy cập console vật lý/console hypervisor (như đã học ở Module 02/04) để sửa lại file YAML trực tiếp, không qua SSH được nữa.

## Common Mistakes

- Dùng `ip addr add`/`ip route add` để "sửa nhanh" rồi quên rằng thay đổi này mất sau reboot.
- Sửa cấu hình mạng qua SSH bằng `netplan apply` trực tiếp thay vì `netplan try`.
- Nhầm lẫn địa chỉ mạng hoặc địa chỉ broadcast với địa chỉ host khả dụng khi tính CIDR thủ công.
- Không kiểm tra theo đúng thứ tự tầng khi debug (nhảy thẳng vào nghi ngờ DNS trong khi chưa xác nhận có route hay không).

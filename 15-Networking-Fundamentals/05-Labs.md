---
title: "05 - Labs"
module: 15
tags: [linux, sysadmin, module-15, labs]
---

# 05 — Labs

## Lab 1 (Beginner): Khảo sát cấu hình mạng hiện tại

```bash
ip addr show
ip route show
ip neigh show
cat /etc/resolv.conf
```

## Lab 2 (Beginner): Tính toán CIDR

Cho mạng `192.168.10.0/26`. Xác định: địa chỉ mạng, địa chỉ broadcast, dải IP host khả dụng, tổng số host.

Câu hỏi tự kiểm: làm lại với `/28` và `/22`, so sánh số host khả dụng.

## Lab 3 (Intermediate): Cấu hình IP tĩnh bằng Netplan (trên `web01`)

```bash
sudo tee /etc/netplan/01-static.yaml << 'EOF'
network:
  version: 2
  renderer: networkd
  ethernets:
    eth1:
      dhcp4: false
      addresses:
        - 192.168.56.11/24
EOF

sudo netplan try     # doi 120s, gui Enter de xac nhan neu con ket noi duoc
ip addr show eth1
```

## Lab 4 (Intermediate): Chẩn đoán kết nối bằng `ping`/`traceroute`/`ss`

```bash
ping -c 4 db01.internal
traceroute 8.8.8.8
ss -tulnp | grep :22        # kiem tra SSH dang lang nghe port nao
```

## Lab 5 (Mini Project — Advanced): Cấu hình mạng cho 3 máy `web01`/`db01`/`backup01`

Kịch bản: hoàn thiện lại cấu hình mạng tĩnh cho cả 3 VM đã tạo ở Module 02, chuẩn bị cho các module Remote Access/Firewall sau này.

```bash
# Tren web01
sudo tee /etc/netplan/01-static.yaml << 'EOF'
network:
  version: 2
  renderer: networkd
  ethernets:
    eth1:
      dhcp4: false
      addresses: [192.168.56.11/24]
EOF
sudo netplan apply

# Tren db01 (tuong tu, doi IP thanh .12)
# Tren backup01 (tuong tu, doi IP thanh .13)

# Kiem tra ca 3 may ping duoc lan nhau
ping -c 2 192.168.56.12    # tu web01 ping db01
ping -c 2 192.168.56.13    # tu web01 ping backup01
```

Câu hỏi tự kiểm: vì sao dùng `netplan apply` trực tiếp (không `try`) ở đây có thể chấp nhận được trong lab, nhưng nguy hiểm trên server production đang truy cập qua SSH từ xa?

## Lab 6 (Enterprise)

> [!note] Ghi chú phạm vi
> Lab 5 đã là bước nền tảng của một triển khai Enterprise thực tế — thiết lập mạng tĩnh nhất quán cho cụm nhiều máy là bước đầu tiên bắt buộc trước khi triển khai bất kỳ dịch vụ nào (web, database, backup) cần giao tiếp với nhau. Một kịch bản đầy đủ hơn (VLAN, routing giữa nhiều subnet, NAT) sẽ mở rộng ở Module 18 — Firewall và Module 28 — Enterprise Capstone Project.

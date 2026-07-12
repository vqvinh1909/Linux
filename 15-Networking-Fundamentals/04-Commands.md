---
title: "04 - Commands"
module: 15
tags: [linux, sysadmin, module-15, commands]
---

# 04 — Lệnh: ip, nmcli, Netplan, ping, traceroute, ss

## `ip` — công cụ chuẩn hiện đại (thay thế `ifconfig`/`route` cũ)

```bash
ip addr show                    # (hoac 'ip a') xem dia chi IP tren moi interface
ip addr add 192.168.1.50/24 dev eth0    # gan IP tam thoi (mat khi reboot, chi de test)
ip link show                      # xem trang thai interface (UP/DOWN)
ip link set eth0 up                 # bat interface
ip route show                         # xem bang dinh tuyen, bao gom default gateway
ip neigh show                           # xem ARP cache (thay the 'arp -a' cu)
```

> [!note] `ip addr add` chỉ tạm thời
> Lệnh `ip` thao tác trực tiếp trên kernel, có hiệu lực ngay nhưng **mất khi reboot** — dùng để test nhanh. Cấu hình bền vững phải qua Netplan (Ubuntu) hoặc NetworkManager (RHEL-family), xem bên dưới.

## Netplan — cấu hình mạng trên Ubuntu

File YAML tại `/etc/netplan/*.yaml`:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:
      dhcp4: false
      addresses:
        - 192.168.1.50/24
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses: [8.8.8.8, 1.1.1.1]
```

```bash
sudo netplan try         # ap dung tam thoi, TU DONG ROLLBACK neu khong xac nhan trong 120s
sudo netplan apply         # ap dung chinh thuc, VINH VIEN
```

**Best Practice:** luôn dùng `netplan try` trước `netplan apply` khi sửa cấu hình mạng qua SSH — nếu cấu hình sai làm mất kết nối, `netplan try` tự động rollback sau 120 giây, tránh bị khóa ngoài server (locked out).

## NetworkManager / `nmcli` — chính trên RHEL-family, và desktop Ubuntu

```bash
nmcli connection show                  # xem danh sach ket noi
nmcli device status                       # xem trang thai tung interface
sudo nmcli connection modify eth0 ipv4.addresses 192.168.1.50/24
sudo nmcli connection modify eth0 ipv4.gateway 192.168.1.1
sudo nmcli connection modify eth0 ipv4.dns "8.8.8.8,1.1.1.1"
sudo nmcli connection modify eth0 ipv4.method manual
sudo nmcli connection up eth0             # ap dung thay doi
```

## `ping` / `traceroute` / `mtr` — kiểm tra kết nối

```bash
ping -c 4 8.8.8.8              # gui 4 goi ICMP, dung sau do (khong -c se gui vo han)
traceroute 8.8.8.8                # xem tung chang (hop) tren duong di
mtr 8.8.8.8                         # ket hop ping + traceroute lien tuc, de chan doan mat goi
```

## `ss` — xem socket đang mở (thay thế `netstat` cũ)

```bash
ss -tulnp        # t=TCP, u=UDP, l=listening, n=hien so thay ten, p=hien ten tien trinh
ss -t state established     # chi xem cac ket noi TCP dang thiet lap
```

| Tham số | Ý nghĩa |
|---|---|
| `-t` | TCP |
| `-u` | UDP |
| `-l` | Chỉ cổng đang lắng nghe (listening) |
| `-n` | Hiện số thay vì phân giải tên |
| `-p` | Hiện tên tiến trình sở hữu socket (cần quyền root cho tiến trình không thuộc user) |

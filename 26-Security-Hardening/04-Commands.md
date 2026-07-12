---
title: "04 - Commands"
module: 26
tags: [linux, sysadmin, module-26, commands]
---

# 04 — Lệnh: SELinux, AppArmor, fail2ban, SSH hardening

## SELinux (RHEL/Rocky/AlmaLinux)

```bash
getenforce                                    # xem che do hien tai: Enforcing/Permissive/Disabled
sudo setenforce 0                               # chuyen tam thoi sang Permissive (KHONG dung lau tren production)

sestatus                                       # xem chi tiet trang thai SELinux
ls -Z /var/www/html                          # xem SELinux context (label) cua file

# Khi mot hanh vi hop le bi chan (false positive)
sudo ausearch -m avc -ts recent               # tim log denial gan nhat
sudo audit2allow -a -M mypolicy                 # tao policy module tu log denial
sudo semodule -i mypolicy.pp                     # cai dat policy module vua tao
```

## AppArmor (Ubuntu/Debian)

```bash
sudo aa-status                                # xem cac profile dang enforce/complain
sudo aa-enforce /etc/apparmor.d/usr.sbin.nginx    # chuyen 1 profile sang enforce
sudo aa-complain /etc/apparmor.d/usr.sbin.nginx   # chuyen sang complain (ghi log, KHONG chan)

# Khi gap loi bi chan
sudo cat /var/log/apparmor/denials.log         # hoac journalctl -xe | grep apparmor
sudo aa-logprof                                    # cong cu tuong tac de tao rule tu log denial
```

## `fail2ban`

```bash
sudo apt install fail2ban                       # cai dat (Debian/Ubuntu)

# Cau hinh - LUON sua trong jail.local, KHONG sua jail.conf truc tiep
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
```

```ini
# /etc/fail2ban/jail.local
[sshd]
enabled = true
port = 22
maxretry = 5
bantime = 3600
findtime = 600

[recidive]
enabled = true
bantime = 604800
findtime = 86400
maxretry = 5
```

```bash
sudo systemctl restart fail2ban
sudo fail2ban-client status sshd                # xem trang thai jail sshd, danh sach IP dang bi ban
sudo fail2ban-client unban <IP>                # go ban thu cong neu can
```

## SSH Hardening

```bash
# /etc/ssh/sshd_config
```
```
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
AllowUsers deploy_user
```

```bash
# Tao khoa Ed25519 (khuyen nghi 2026)
ssh-keygen -t ed25519 -C "vinh@backup01"

sudo systemctl restart sshd
sudo sshd -t                                     # kiem tra cu phap TRUOC khi restart (tranh khoa minh ngoai)
```

> [!danger] Luôn kiểm tra `sshd -t` và giữ 1 session SSH đang mở trước khi restart
> Nếu cấu hình sai và restart `sshd`, bạn có thể tự khóa mình ngoài server (đặc biệt nguy hiểm trên server chỉ truy cập qua SSH). Luôn giữ một phiên SSH đang kết nối mở song song để có thể sửa lại nếu restart thất bại.

## Giới hạn SSH theo IP qua firewall

```bash
sudo firewall-cmd --permanent --zone=trusted --add-source=10.0.0.0/24
sudo firewall-cmd --permanent --remove-service=ssh --zone=public
sudo firewall-cmd --permanent --zone=trusted --add-service=ssh
sudo firewall-cmd --reload
```

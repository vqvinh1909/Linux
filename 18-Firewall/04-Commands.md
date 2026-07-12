---
title: "04 - Commands"
module: 18
tags: [linux, sysadmin, module-18, commands]
---

# 04 — Lệnh: nft, firewall-cmd, ufw

## `ufw` — Ubuntu/Debian (đơn giản nhất)

```bash
sudo ufw status                      # xem trang thai (active/inactive) va rule hien tai
sudo ufw enable                        # bat firewall (mac dinh: deny incoming, allow outgoing)
sudo ufw allow 22/tcp                    # mo port SSH
sudo ufw allow from 192.168.56.0/24 to any port 5432   # chi cho phep subnet noi bo truy cap PostgreSQL
sudo ufw deny 23                           # tu choi tuong minh mot port (vd Telnet)
sudo ufw delete allow 22/tcp                 # xoa mot rule da tao
sudo ufw status numbered                       # xem rule kem so thu tu (de xoa chinh xac)
```

> [!warning] Luôn `allow 22/tcp` TRƯỚC khi `ufw enable` nếu đang SSH từ xa
> `ufw enable` áp dụng chính sách deny-incoming mặc định ngay lập tức — nếu chưa có rule cho phép port SSH, bạn sẽ tự khóa mình ngoài server tức thì.

## `firewalld` / `firewall-cmd` — RHEL-family

```bash
sudo firewall-cmd --state                    # kiem tra dang chay khong
sudo firewall-cmd --get-active-zones           # xem interface nao thuoc zone nao
sudo firewall-cmd --zone=public --add-service=ssh --permanent    # mo dich vu SSH (permanent = ben vung qua reboot)
sudo firewall-cmd --zone=public --add-port=8080/tcp --permanent    # mo port cu the
sudo firewall-cmd --reload                                           # ap dung cau hinh permanent, KHONG ngat ket noi dang co
sudo firewall-cmd --zone=public --list-all                             # xem toan bo rule cua zone
sudo firewall-cmd --zone=public --remove-service=ssh --permanent         # xoa rule
```

> [!note] `--permanent` không có hiệu lực ngay
> Cờ `--permanent` chỉ ghi vào cấu hình lưu trữ, **không** áp dụng runtime ngay lập tức — luôn cần `firewall-cmd --reload` sau đó (hoặc dùng thêm rule tạm thời song song bằng lệnh không có `--permanent` để test ngay).

## `nft` — thao tác trực tiếp nftables (kiểm soát chi tiết nhất)

```bash
sudo nft list ruleset                  # xem toan bo rule hien tai
sudo nft add table inet myfilter          # tao table moi
sudo nft add chain inet myfilter input '{ type filter hook input priority 0; policy drop; }'
sudo nft add rule inet myfilter input tcp dport 22 accept
sudo nft add rule inet myfilter input ct state established,related accept
sudo nft delete rule inet myfilter input handle <so_handle>
```

**Best Practice:** khi test rule `nft` mới trên server chỉ truy cập qua SSH, luôn thêm rule `ct state established,related accept` (cho phép traffic phản hồi của kết nối đã có) và rule accept SSH **trước khi** đặt `policy drop` cho chain input — tránh tự khóa mình ngoài server.

## Kiểm tra port đang lắng nghe (liên hệ Module 15)

```bash
ss -tulnp                # xem service nao dang mo cong nao, doi chieu voi rule firewall
```

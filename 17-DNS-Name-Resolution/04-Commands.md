---
title: "04 - Commands"
module: 17
tags: [linux, sysadmin, module-17, commands]
---

# 04 — Lệnh: dig, nslookup, host, resolvectl

## `dig` — công cụ tra cứu DNS chi tiết nhất

```bash
dig example.com                    # tra cuu A record, hien day du thong tin (header, answer, timing)
dig example.com +short               # chi in ket qua ngan gon
dig example.com MX                     # tra cuu record loai MX
dig example.com NS                       # xem authoritative name server
dig -x 8.8.8.8                             # reverse lookup: IP -> ten mien (PTR)
dig @8.8.8.8 example.com                     # chi dinh tuong minh DNS server can hoi (bo qua resolver mac dinh)
dig +trace example.com                         # mo phong TUNG BUOC iterative: root -> TLD -> authoritative
```

**Best Practice:** `dig +trace` là công cụ học tập/chẩn đoán tốt nhất để **thấy tận mắt** quy trình iterative đã học ở [[02-Theory]] — mỗi dòng output tương ứng một bước hỏi-đáp thực tế.

## `nslookup` / `host` — công cụ đơn giản hơn

```bash
nslookup example.com
host example.com
host -t MX example.com
```

## `resolvectl` — quản lý `systemd-resolved`

```bash
resolvectl status                  # xem DNS server dang dung CHO TUNG interface
resolvectl query example.com         # truy van qua chinh systemd-resolved (co the khac dig neu dung DNS khac)
resolvectl statistics                  # xem thong ke cache
sudo resolvectl flush-caches             # xoa cache DNS local
```

> [!note] `dig` và `resolvectl query` có thể cho kết quả khác nhau
> `dig` mặc định hỏi thẳng DNS server đã cấu hình (bỏ qua `systemd-resolved`), trong khi `resolvectl query` đi qua đúng luồng mà mọi ứng dụng khác trên hệ thống thực sự dùng. Khi debug "ứng dụng phân giải sai nhưng `dig` lại đúng", luôn kiểm tra bằng `resolvectl query` để thấy đúng những gì hệ thống thực sự thấy.

## `/etc/hosts` — ánh xạ tĩnh cục bộ

```bash
sudo tee -a /etc/hosts << 'EOF'
192.168.56.11   web01.internal   web01
192.168.56.12   db01.internal    db01
192.168.56.13   backup01.internal backup01
EOF
```

**Best Practice:** dùng `/etc/hosts` cho môi trường lab/staging nội bộ chưa có DNS server riêng — nhớ rằng thay đổi này **chỉ có hiệu lực trên đúng máy đó**, không lan tỏa như DNS record thật.

## `/etc/nsswitch.conf` — thứ tự tra cứu

```bash
grep "^hosts" /etc/nsswitch.conf
# hosts: files dns
```

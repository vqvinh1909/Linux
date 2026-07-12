---
title: "05 - Labs"
module: 17
tags: [linux, sysadmin, module-17, labs]
---

# 05 — Labs

## Lab 1 (Beginner): Tra cứu DNS cơ bản

```bash
dig example.com +short
dig example.com MX +short
dig example.com NS +short
host example.com
```

## Lab 2 (Beginner): Xem quy trình iterative bằng `+trace`

```bash
dig +trace example.com
```

Câu hỏi tự kiểm: đếm xem output có bao nhiêu "bước" (root → TLD → authoritative), ghi lại tên các server xuất hiện ở mỗi bước.

## Lab 3 (Intermediate): Khảo sát `systemd-resolved`

```bash
resolvectl status
cat /etc/resolv.conf          # xac nhan la symlink
readlink -f /etc/resolv.conf    # xem duong dan thuc su tro toi dau
resolvectl query example.com
```

## Lab 4 (Intermediate): Cấu hình `/etc/hosts` cho cụm lab nội bộ

```bash
sudo tee -a /etc/hosts << 'EOF'
192.168.56.11   web01.internal   web01
192.168.56.12   db01.internal    db01
192.168.56.13   backup01.internal backup01
EOF

ping -c 2 web01
ssh vinh@db01     # thay vi phai nho IP 192.168.56.12
```

## Lab 5 (Mini Project — Advanced): Chẩn đoán "DNS trả về sai" bằng cách phân biệt tầng cache

Kịch bản: một tên miền nội bộ vừa đổi IP, nhưng ứng dụng vẫn kết nối tới IP cũ.

```bash
# Buoc 1: kiem tra /etc/hosts co dong nao "che" DNS khong
grep example.internal /etc/hosts

# Buoc 2: kiem tra cache cua systemd-resolved
resolvectl query example.internal

# Buoc 3: xoa cache local, thu lai
sudo resolvectl flush-caches
resolvectl query example.internal

# Buoc 4: hoi thang DNS server, bo qua moi cache local
dig @<DNS-server-that> example.internal +short
```

Câu hỏi tự kiểm: nếu bước 4 đã trả về đúng IP mới nhưng bước 2/3 vẫn sai, kết luận nguyên nhân nằm ở đâu?

## Lab 6 (Enterprise)

> [!note] Ghi chú phạm vi
> Lab 5 mô phỏng đúng một tình huống chẩn đoán DNS thực tế mà sysadmin gặp thường xuyên khi vận hành hệ thống — phân biệt lỗi ở tầng ứng dụng, cache local, hay chính DNS server. Triển khai một DNS server nội bộ đầy đủ (BIND/Unbound, zone file, secondary server) nằm ngoài phạm vi module cơ bản này nhưng nguyên lý phân giải cốt lõi đã được thực hành đầy đủ ở đây — đủ nền tảng để tự học công cụ DNS server cụ thể khi cần.

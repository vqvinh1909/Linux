---
title: "05 - Labs"
module: 18
tags: [linux, sysadmin, module-18, labs]
---

# 05 — Labs

## Lab 1 (Beginner): Bật `ufw` an toàn (trên Ubuntu VM)

```bash
sudo ufw allow 22/tcp        # LUON lam buoc nay TRUOC
sudo ufw enable
sudo ufw status verbose
```

## Lab 2 (Beginner): Khảo sát `firewalld` (trên RHEL-family VM)

```bash
sudo firewall-cmd --state
sudo firewall-cmd --get-default-zone
sudo firewall-cmd --zone=public --list-all
```

## Lab 3 (Intermediate): Mở port cho một ứng dụng cụ thể

```bash
# Ubuntu
sudo ufw allow 8080/tcp
sudo ss -tulnp | grep 8080

# RHEL-family
sudo firewall-cmd --zone=public --add-port=8080/tcp --permanent
sudo firewall-cmd --reload
sudo firewall-cmd --zone=public --list-ports
```

## Lab 4 (Intermediate): Giới hạn truy cập theo subnet nguồn

Kịch bản: `db01` chỉ nên chấp nhận kết nối PostgreSQL (5432) từ `web01`, không cho phép từ bất kỳ đâu khác.

```bash
# Tren db01 (Ubuntu)
sudo ufw allow from 192.168.56.11 to any port 5432 proto tcp
sudo ufw deny 5432/tcp    # tu choi moi nguon khac (rule cu the hon uu tien truoc)
```

Câu hỏi tự kiểm: thử kết nối tới `db01:5432` từ `backup01` (không phải `web01`) — kết quả nên là gì?

## Lab 5 (Mini Project — Advanced): Default-deny cho toàn bộ cụm `web01`/`db01`/`backup01`

Kịch bản: áp dụng chính sách bảo mật chuẩn — mỗi máy chỉ mở đúng port cần thiết cho vai trò của nó, mọi thứ khác bị chặn mặc định.

```bash
# web01: chi mo SSH (22) va HTTP/HTTPS (80, 443)
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable

# db01: chi mo SSH va PostgreSQL TU web01
sudo ufw default deny incoming
sudo ufw allow 22/tcp
sudo ufw allow from 192.168.56.11 to any port 5432 proto tcp
sudo ufw enable

# backup01: chi mo SSH va port rsync (873) TU web01 va db01
sudo ufw default deny incoming
sudo ufw allow 22/tcp
sudo ufw allow from 192.168.56.11 to any port 873 proto tcp
sudo ufw allow from 192.168.56.12 to any port 873 proto tcp
sudo ufw enable
```

Kiểm tra toàn bộ:
```bash
sudo ufw status verbose      # chay tren tung may, xac nhan dung chinh sach da dinh
```

Câu hỏi tự kiểm: vì sao chính sách này (mỗi máy chỉ mở đúng port cần cho vai trò của nó) hiệu quả hơn nhiều so với việc chỉ mở firewall ở "cửa ngõ" (một firewall trung tâm duy nhất) — liên hệ khái niệm "defense in depth".

## Lab 6 (Enterprise)

> [!note] Ghi chú phạm vi
> Lab 5 ở trên chính là bài toán Enterprise chuẩn — áp dụng default-deny theo từng vai trò máy (host-based firewall) là lớp phòng thủ bổ sung quan trọng bên cạnh firewall trung tâm/network firewall, theo nguyên tắc "defense in depth". Một triển khai đầy đủ hơn (firewall trung tâm, IDS/IPS, network segmentation qua VLAN) nằm ngoài phạm vi giáo trình Linux Administrator cơ bản nhưng nguyên lý host-based firewall cốt lõi đã được thực hành đầy đủ ở đây.

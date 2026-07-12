---
title: "04 - Commands"
module: 24
tags: [linux, sysadmin, module-24, commands]
---

# 04 — Lệnh: top, vmstat, iostat, sar, lsof

## Tổng quan nhanh

```bash
uptime                                   # load average 1/5/15 phut
vmstat 1 5                                  # cap nhat moi 1 giay, 5 lan - xem xu huong
```

## CPU và tiến trình

```bash
top                                         # tuong tac, mac dinh sap xep theo %CPU
htop                                        # giao dien truc quan hon, ho tro chuot/scroll
ps aux --sort=-%cpu | head -10           # 10 tien trinh dung CPU nhieu nhat (khong tuong tac)
ps aux --sort=-%mem | head -10           # 10 tien trinh dung RAM nhieu nhat
```

## Memory

```bash
free -h                                    # chu y cot "available", khong phai "free"
cat /proc/meminfo | head -5              # chi tiet hon, cap kernel
```

## Disk I/O

```bash
sudo apt install sysstat                # cai dat goi chua iostat/sar (Debian/Ubuntu)
iostat -x 1 5                               # -x: extended stats (them %util, await)
iotop                                       # tuong tac, xem TIEN TRINH nao gay I/O (can sudo)
```

## `sar` — dữ liệu lịch sử

```bash
sudo systemctl enable --now sysstat        # bat thu thap dinh ky (mac dinh moi 10 phut)
sar -u 1 5                                    # CPU real-time (nhu vmstat)
sar -u -f /var/log/sysstat/sa12               # xem lai CPU ngay 12 trong thang (du lieu LICH SU)
sar -r -f /var/log/sysstat/sa12               # xem lai memory ngay 12
```

## `lsof` — tìm tiến trình đang mở file/port

```bash
sudo lsof /var/log/syslog                # tien trinh nao dang mo file nay
sudo lsof -i :443                             # tien trinh nao dang lang nghe/dung port 443
sudo lsof -u vinh                             # moi file dang mo boi user vinh
sudo lsof +D /mnt/data                     # moi file dang mo trong thu muc (huu ich truoc khi umount)
```

> [!note] Best Practice — trước khi `umount` báo "device busy"
> `lsof +D /mount_point` giúp xác định chính xác tiến trình nào đang giữ file trong thư mục đó, thay vì đoán mò hoặc dùng `umount -f` (force, có thể gây mất dữ liệu chưa ghi xong).

## Kiểm tra nhanh toàn diện trong 1 lệnh

```bash
vmstat 1 5 && echo "---" && free -h && echo "---" && iostat -x 1 3
```

---
title: "05 - Labs"
module: 24
tags: [linux, sysadmin, module-24, labs]
---

# 05 — Labs

## Lab 1 (Beginner): Đọc hiểu `vmstat`/`free`/`uptime` ở trạng thái nghỉ

```bash
uptime
vmstat 1 5
free -h
```

Ghi lại các chỉ số cơ bản (load average, `id`, `available`) khi hệ thống không tải — dùng làm baseline so sánh sau này.

## Lab 2 (Intermediate): Mô phỏng CPU-bound và quan sát

```bash
# Tao tai CPU nhan tao (chi de test, KHONG chay tren production)
yes > /dev/null &
top          # quan sat %us tang cao, %id giam
kill %1        # dung tai
```

## Lab 3 (Intermediate): Mô phỏng I/O-bound và quan sát

```bash
sudo apt install sysstat
dd if=/dev/zero of=/tmp/testfile bs=1M count=2000 &
iostat -x 1 5      # quan sat %util tang cao, await tang
vmstat 1 5           # quan sat cot 'wa' tang cao dong thoi
```

## Lab 4 (Intermediate): Tìm tiến trình chiếm RAM/CPU nhiều nhất

```bash
ps aux --sort=-%mem | head -5
ps aux --sort=-%cpu | head -5
```

## Lab 5 (Advanced): Thiết lập `sar` thu thập dữ liệu lịch sử

```bash
sudo systemctl enable --now sysstat
# Cho vai gio hoac mo phong bang cach chay thu cong
sudo sa1 1 1                              # thu thap 1 mau ngay lap tuc (thay vi cho cron)
sar -u -f /var/log/sysstat/sa$(date +%d)    # xem lai du lieu vua thu thap
```

## Lab 6 (Advanced): Tìm tiến trình giữ file khi `umount` báo lỗi

```bash
sudo mount /dev/vg_data/lv_test /mnt/test
cd /mnt/test && sleep 300 &                # gia lap 1 tien trinh dang "giu" thu muc
cd /
sudo umount /mnt/test                          # se bao loi "device busy"
sudo lsof +D /mnt/test                            # tim dung tien trinh dang giu
kill %1
sudo umount /mnt/test                          # thu lai, thanh cong
```

## Lab 7 (Mini Project — Enterprise): Điều tra sự cố "server chậm lúc 3 giờ sáng"

Kịch bản: `db01` được báo cáo chạy chậm bất thường lúc 3h sáng hôm qua, nhưng hiện tại (giờ làm việc) mọi thứ bình thường. Không ai trực tiếp quan sát lúc xảy ra sự cố.

```bash
# Buoc 1: xac nhan sysstat da duoc bat tu truoc (neu chua, khong co du lieu de dieu tra)
sudo systemctl status sysstat

# Buoc 2: xem lai du lieu lich su tai thoi diem 3h sang
sar -u -s 03:00:00 -e 04:00:00 -f /var/log/sysstat/sa$(date -d yesterday +%d)
sar -r -s 03:00:00 -e 04:00:00 -f /var/log/sysstat/sa$(date -d yesterday +%d)
sar -d -s 03:00:00 -e 04:00:00 -f /var/log/sysstat/sa$(date -d yesterday +%d)

# Buoc 3: doi chieu voi log ung dung/cron tai cung thoi diem (Module 14)
journalctl --since "yesterday 03:00" --until "yesterday 04:00"
```

Câu hỏi tự kiểm: nếu `sysstat` chưa từng được bật trước khi sự cố xảy ra, bạn còn cách nào khác để điều tra một sự cố đã qua hay không?

## Lab 8 (Enterprise)

> [!note] Ghi chú phạm vi
> Lab 7 là tình huống điều tra sự cố thực tế rất phổ biến trong vận hành production — minh họa rõ vì sao việc **bật `sar` từ trước** (không phải sau khi sự cố xảy ra) là một phần thiết yếu của việc chuẩn bị hạ tầng doanh nghiệp, tương tự việc bật logging (Module 14) trước khi cần điều tra.

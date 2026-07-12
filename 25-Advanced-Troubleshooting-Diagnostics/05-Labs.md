---
title: "05 - Labs"
module: 25
tags: [linux, sysadmin, module-25, labs]
---

# 05 — Labs

## Lab 1 (Beginner): `strace` một lệnh đơn giản

```bash
strace ls /tmp 2>&1 | head -20
```

Đọc output, xác định các syscall quen thuộc (`open`/`openat`, `read`, `close`) và liên hệ lại với Module 06 (filesystem).

## Lab 2 (Intermediate): Chẩn đoán lỗi "file not found" bằng `strace`

```bash
# Tao 1 chuong trinh gia lap loi thieu file config
mkdir -p /tmp/labtest && cd /tmp/labtest
cat > app.sh << 'SCRIPT'
#!/usr/bin/env bash
cat /etc/myapp/config.yaml
SCRIPT
chmod +x app.sh

strace -e trace=open,openat ./app.sh 2>&1 | grep ENOENT
```

## Lab 3 (Intermediate): Bắt gói tin với `tcpdump`

```bash
sudo tcpdump -i any -nn port 80 -c 10          # bat 10 goi tin dau tien tren cong 80
# Tren terminal khac, tao traffic de quan sat:
curl http://example.com
```

## Lab 4 (Advanced): Chẩn đoán ETIMEDOUT vs ECONNREFUSED

```bash
# Mo phong ECONNREFUSED - ket noi toi cong khong co gi lang nghe
strace -e trace=network -T nc -zv localhost 9999 2>&1 | tail -5

# Mo phong ETIMEDOUT - ket noi toi IP khong ton tai/khong phan hoi (dieu chinh timeout ngan de test nhanh)
strace -e trace=network -T timeout 5 nc -zv 10.255.255.1 9999 2>&1 | tail -5
```

So sánh 2 kết quả `strace`, xác nhận đúng như lý thuyết ở [[02-Theory]].

## Lab 5 (Mini Project — Advanced): Điều tra "web01 không kết nối được db01"

Kịch bản: dựng lại tình huống thực tế trên 2 VM `web01` và `db01`, cố tình chặn cổng 5432 bằng firewall (Module 18) trên `db01`, sau đó điều tra từ `web01` mà **chưa biết trước nguyên nhân**.

```bash
# Tren db01: co tinh chan
sudo firewall-cmd --add-rich-rule='rule family="ipv4" port port=5432 protocol=tcp reject' 

# Tren web01: dieu tra theo dung quy trinh 3 buoc trong 04-Commands
ss -tlnp | grep 5432                                     # (chay tren db01 qua ssh)
strace -e trace=network -T -p <PID_app_ket_noi_db>
sudo tcpdump -i eth0 -nn port 5432                     # (chay tren db01, quan sat khi web01 thu ket noi)
```

Câu hỏi tự kiểm: kết quả `strace` trên `web01` cho thấy `ETIMEDOUT` hay `ECONNREFUSED`? Điều này có khớp với việc dùng rule `reject` (gửi RST ngay) so với `drop` (không phản hồi gì) trong firewall không? Thử đổi `reject` thành `drop` và quan sát sự khác biệt.

## Lab 6 (Enterprise)

> [!note] Ghi chú phạm vi
> Lab 5 minh họa một kỹ năng debug rất thực tế: phân biệt `REJECT` (gửi phản hồi từ chối — client nhận `ECONNREFUSED` gần như ngay lập tức) và `DROP` (im lặng bỏ gói tin — client phải chờ hết timeout mới nhận `ETIMEDOUT`) trong cấu hình firewall. Đây là kiến thức bắc cầu trực tiếp giữa Module 18 (Firewall) và Module 25, thường xuất hiện trong phỏng vấn Mid-level.

---
title: "06 - Troubleshooting"
module: 14
tags: [linux, sysadmin, module-14, troubleshooting]
---

# 06 — Troubleshooting

## Sự cố 1: `/var/log/journal` chiếm hết dung lượng đĩa

**Chẩn đoán:**
```bash
journalctl --disk-usage
du -sh /var/log/journal/*
```

**Khắc phục:**
```bash
sudo journalctl --vacuum-size=200M      # cat bot cho vua 200M
sudo journalctl --vacuum-time=30d         # xoa log cu hon 30 ngay
```

**Phòng ngừa:** đặt `SystemMaxUse=` trong `/etc/systemd/journald.conf` (xem [[04-Commands]]) thay vì để journal phát triển không giới hạn.

## Sự cố 2: Log biến mất hoàn toàn sau khi reboot

**Nguyên nhân gốc:** journal đang ở chế độ volatile (`Storage=auto` mặc định, `/var/log/journal/` chưa tồn tại) — đã giải thích ở [[02-Theory]].

**Khắc phục:** tạo `/var/log/journal/` và đặt `Storage=persistent` (xem [[04-Commands]]) **trước khi** sự cố cần điều tra xảy ra — không có cách khôi phục log đã mất sau khi RAM bị xóa lúc reboot.

## Sự cố 3: Log không xuất hiện trong file mới sau khi `logrotate` chạy

**Triệu chứng:** `app.log` mới tạo ra rỗng hoặc không nhận log mới, trong khi `app.log.1` vẫn tiếp tục phình to.

**Nguyên nhân gốc:** ứng dụng vẫn giữ file descriptor cũ trỏ tới file đã bị đổi tên (đã giải thích ở [[03-Architecture]]) — thiếu bước `postrotate` báo ứng dụng mở lại file mới.

**Khắc phục:** thêm đúng lệnh reload/restart phù hợp với ứng dụng vào khối `postrotate` trong cấu hình logrotate.

## Sự cố 4: `logrotate` không chạy đúng lịch

**Chẩn đoán:**
```bash
systemctl status logrotate.timer    # (tren distro dung systemd timer thay cron cho logrotate)
cat /var/lib/logrotate/status         # xem lan chay gan nhat cua tung file cau hinh
sudo logrotate -d /etc/logrotate.d/myapp    # dry-run de xem logrotate CO DINH chay khong va vi sao
```

**Nguyên nhân thường gặp:** file cấu hình trong `/etc/logrotate.d/` có lỗi cú pháp làm cả tiến trình `logrotate` dừng sớm (một file lỗi có thể ảnh hưởng các file cấu hình khác được xử lý sau nó), hoặc file log chưa đạt điều kiện xoay vòng (`notifempty` với file rỗng, hoặc chưa đủ thời gian theo `daily`/`weekly`).

## Common Mistakes

- Tưởng journald luôn persistent mặc định, không kiểm tra `/etc/systemd/journald.conf` trước khi cần điều tra sự cố sau reboot.
- Quên `postrotate` khiến ứng dụng tiếp tục ghi vào file đã bị đổi tên.
- Đặt `rsyslog` forward log qua UDP (`@`) cho dữ liệu quan trọng cần độ tin cậy cao — UDP có thể mất gói, nên cân nhắc TCP (`@@`) cho log cần đảm bảo toàn vẹn.
- Không giới hạn `SystemMaxUse=` cho journal, để nó phát triển tới khi chiếm hết dung lượng đĩa.

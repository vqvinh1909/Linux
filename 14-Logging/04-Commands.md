---
title: "04 - Commands"
module: 14
tags: [linux, sysadmin, module-14, commands]
---

# 04 — Lệnh: journalctl, rsyslog, logrotate

## `journalctl` — truy vấn journal

```bash
journalctl                          # xem toan bo journal (tu cu nhat)
journalctl -r                         # dao nguoc, moi nhat truoc
journalctl -u nginx                     # loc theo unit
journalctl -f                             # theo doi real-time (giong tail -f)
journalctl --since "2026-07-12 08:00"       # loc theo thoi gian bat dau
journalctl --since "1 hour ago" --until "30 minutes ago"   # khoang thoi gian
journalctl -p err                             # chi hien loi tu muc 'err' tro len (nghiem trong hon)
journalctl -k                                   # chi xem log kernel (tuong duong dmesg)
journalctl _PID=1234                              # loc theo PID cu the
journalctl -b                                       # chi log tu lan boot GAN NHAT
journalctl -b -1                                      # log cua lan boot TRUOC do (neu con luu)
journalctl --disk-usage                                 # xem journal dang chiem bao nhieu dung luong
```

## Cấu hình journald persistent storage

```bash
sudo mkdir -p /var/log/journal
sudo systemd-tmpfiles --create --prefix /var/log/journal
sudo systemctl restart systemd-journald
```

Hoặc sửa tường minh trong `/etc/systemd/journald.conf`:
```ini
[Journal]
Storage=persistent
SystemMaxUse=500M
```

| Tham số | Ý nghĩa |
|---|---|
| `Storage=persistent` | Luôn ghi vào `/var/log/journal/` (đĩa), không rơi về RAM |
| `SystemMaxUse=` | Giới hạn tổng dung lượng journal được phép chiếm |
| `MaxRetentionSec=` | Tự động xóa log cũ hơn khoảng thời gian này |

## `rsyslog` — cấu hình định tuyến log

File cấu hình chính: `/etc/rsyslog.conf`, các rule bổ sung trong `/etc/rsyslog.d/*.conf`.

```
# Vi du: ghi rieng moi log facility 'auth' vao file rieng
auth,authpriv.*                /var/log/auth.log

# Vi du: gui log toi rsyslog server tap trung qua UDP
*.*                             @logserver.internal:514
# (dung @@ thay vi @ neu muon dung TCP thay vi UDP)
```

```bash
sudo systemctl restart rsyslog        # ap dung cau hinh moi
sudo rsyslogd -N1                       # kiem tra cu phap cau hinh TRUOC khi restart
```

## `logrotate` — cấu hình xoay vòng log

File cấu hình mẫu `/etc/logrotate.d/myapp`:
```
/var/log/myapp/*.log {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    postrotate
        systemctl reload myapp > /dev/null 2>&1 || true
    endscript
}
```

| Directive | Ý nghĩa |
|---|---|
| `daily` / `weekly` / `monthly` | Tần suất xoay vòng |
| `rotate N` | Giữ lại tối đa N bản cũ, xóa bản cũ hơn |
| `compress` | Nén bản cũ bằng gzip |
| `delaycompress` | Trì hoãn nén bản mới nhất 1 chu kỳ (tránh nén file ứng dụng còn đang ghi dở) |
| `missingok` | Không báo lỗi nếu file log không tồn tại |
| `notifempty` | Không xoay vòng nếu file log rỗng |
| `postrotate` / `endscript` | Script chạy sau khi xoay vòng — thường dùng để báo ứng dụng mở lại file log mới |

```bash
sudo logrotate -d /etc/logrotate.d/myapp     # dry-run, xem se lam gi ma KHONG thuc thi
sudo logrotate -f /etc/logrotate.d/myapp        # buoc chay ngay, bo qua lich trinh
```

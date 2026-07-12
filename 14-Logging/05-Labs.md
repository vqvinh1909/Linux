---
title: "05 - Labs"
module: 14
tags: [linux, sysadmin, module-14, labs]
---

# 05 — Labs

## Lab 1 (Beginner): Truy vấn journal cơ bản

```bash
journalctl -u sshd --since today
journalctl -p err --since "1 hour ago"
journalctl --disk-usage
```

## Lab 2 (Beginner): Bật persistent journal

```bash
sudo mkdir -p /var/log/journal
sudo systemd-tmpfiles --create --prefix /var/log/journal
sudo systemctl restart systemd-journald
sudo reboot     # (hoac cho lan reboot ke tiep)
journalctl -b -1     # sau khi reboot, kiem tra log cua lan boot TRUOC van con
```

## Lab 3 (Intermediate): Định tuyến log qua rsyslog

```bash
sudo tee /etc/rsyslog.d/60-myapp.conf << 'EOF'
if $programname == 'myapp' then /var/log/myapp-custom.log
& stop
EOF
sudo rsyslogd -N1
sudo systemctl restart rsyslog

logger -t myapp "day la mot dong log test tu logger"
cat /var/log/myapp-custom.log
```

## Lab 4 (Intermediate): Viết chính sách `logrotate`

```bash
sudo mkdir -p /var/log/myapp
sudo tee /var/log/myapp/app.log << 'EOF'
du lieu log mau
EOF

sudo tee /etc/logrotate.d/myapp << 'EOF'
/var/log/myapp/*.log {
    daily
    rotate 7
    compress
    missingok
    notifempty
}
EOF

sudo logrotate -d /etc/logrotate.d/myapp     # dry-run truoc
sudo logrotate -f /etc/logrotate.d/myapp        # buoc chay that
ls -la /var/log/myapp/
```

## Lab 5 (Mini Project — Advanced): Log tập trung đơn giản

Kịch bản: `web01` cần gửi log tới `backup01` (đóng vai trò log server tập trung) để phân tích tập trung, đề phòng `web01` bị xâm nhập và log local bị xóa.

Trên `backup01` (log server):
```bash
sudo tee -a /etc/rsyslog.conf << 'EOF'
module(load="imudp")
input(type="imudp" port="514")
EOF
sudo systemctl restart rsyslog
sudo ufw allow 514/udp    # (hoac firewalld tuong duong, hoc sau o Module 18)
```

Trên `web01` (client gửi log):
```bash
sudo tee /etc/rsyslog.d/90-forward.conf << 'EOF'
*.* @backup01.internal:514
EOF
sudo systemctl restart rsyslog

logger "test log tu web01 gui toi backup01"
```

Trên `backup01`, kiểm tra:
```bash
journalctl -f | grep "test log tu web01"   # hoac kiem tra /var/log/syslog tren backup01
```

Câu hỏi tự kiểm: vì sao log tập trung là biện pháp bảo mật quan trọng — liên hệ tình huống kẻ tấn công xóa log local để xóa dấu vết.

## Lab 6 (Enterprise)

> [!note] Ghi chú phạm vi
> Lab 5 ở trên chính là kịch bản Enterprise thực tế — log tập trung (centralized logging) là yêu cầu bắt buộc trong hầu hết chuẩn bảo mật doanh nghiệp (PCI-DSS, ISO 27001) nhằm đảm bảo log không bị xóa/sửa bởi kẻ tấn công đã chiếm được quyền trên máy nguồn. Một triển khai đầy đủ hơn (mã hóa TLS khi truyền log, xoay vòng tập trung, tích hợp SIEM) nằm ngoài phạm vi giáo trình Linux Administrator cơ bản này nhưng nguyên lý cốt lõi (rsyslog forward) đã được thực hành đầy đủ ở đây.

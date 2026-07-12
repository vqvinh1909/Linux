---
title: "05 - Labs"
module: 13
tags: [linux, sysadmin, module-13, labs]
---

# 05 — Labs

## Lab 1 (Beginner): Điều khiển service có sẵn

```bash
sudo systemctl status sshd
sudo systemctl restart sshd
systemctl is-active sshd
systemctl is-enabled sshd
```

## Lab 2 (Beginner): Viết unit file service đầu tiên

```bash
sudo tee /opt/hello.sh << 'EOF'
#!/bin/bash
while true; do echo "Hello tu myapp, $(date)"; sleep 5; done
EOF
sudo chmod +x /opt/hello.sh

sudo tee /etc/systemd/system/hello.service << 'EOF'
[Unit]
Description=Hello Demo Service

[Service]
Type=simple
ExecStart=/opt/hello.sh
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now hello
journalctl -u hello -f       # nhan Ctrl+C de thoat theo doi
```

## Lab 3 (Intermediate): Kiểm tra dependency ordering

```bash
sudo systemctl status network.target
systemctl list-dependencies hello.service
```

Câu hỏi tự kiểm: thêm `After=network.target` vào `hello.service`, chạy lại `daemon-reload` + `restart`, giải thích vì sao thứ tự khởi động thay đổi (hoặc không) tùy tình huống.

## Lab 4 (Intermediate): Tạo systemd timer thay `cron`

```bash
sudo tee /etc/systemd/system/backup-etc.service << 'EOF'
[Unit]
Description=Backup /etc hang dem

[Service]
Type=oneshot
ExecStart=/usr/local/bin/backup-etc.sh
EOF

sudo tee /etc/systemd/system/backup-etc.timer << 'EOF'
[Timer]
OnCalendar=*-*-* 02:00:00
Persistent=true

[Install]
WantedBy=timers.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now backup-etc.timer
systemctl list-timers | grep backup-etc
```

## Lab 5 (Mini Project — Advanced): Service tự phục hồi khi crash

Kịch bản: một ứng dụng nội bộ thỉnh thoảng crash, cần tự khởi động lại nhưng tránh vòng lặp restart vô hạn nếu lỗi nghiêm trọng (crash loop).

```bash
sudo tee /etc/systemd/system/myapp.service << 'EOF'
[Unit]
Description=My Application (auto-restart voi gioi han)
StartLimitIntervalSec=60
StartLimitBurst=3

[Service]
Type=simple
ExecStart=/opt/myapp/bin/myapp
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now myapp
systemctl status myapp
```

Câu hỏi tự kiểm: `StartLimitIntervalSec=60` và `StartLimitBurst=3` phối hợp với nhau như thế nào để ngăn crash loop? Điều gì xảy ra khi vượt giới hạn này?

## Lab 6 (Enterprise)

> [!note] Ghi chú phạm vi
> Lab 5 ở trên đã là một tình huống Enterprise thực tế — cấu hình service tự phục hồi có giới hạn (tránh crash loop gây quá tải hệ thống) là yêu cầu chuẩn khi deploy bất kỳ ứng dụng nội bộ nào lên production. Một kịch bản đầy đủ hơn (kết hợp health check, alerting khi service liên tục fail) cần thêm kiến thức về monitoring — sẽ mở rộng ở Module 27/28.

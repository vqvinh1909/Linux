---
title: "04 - Commands"
module: 13
tags: [linux, sysadmin, module-13, commands]
---

# 04 — Lệnh: systemctl, systemd-analyze, journalctl

## `systemctl` — điều khiển service/unit

```bash
sudo systemctl start nginx           # khoi dong ngay
sudo systemctl stop nginx              # dung ngay
sudo systemctl restart nginx             # dung roi khoi dong lai
sudo systemctl reload nginx                # nap lai config, KHONG ngat ket noi dang co (neu service ho tro)
sudo systemctl enable nginx                  # tu khoi dong cung he thong (tao symlink), KHONG chay ngay
sudo systemctl disable nginx                   # bo tu khoi dong cung he thong
sudo systemctl enable --now nginx                # enable VA start cung luc
systemctl status nginx                             # xem trang thai chi tiet
systemctl is-active nginx                            # chi in active/inactive (dung tot trong script)
systemctl is-enabled nginx                             # chi in enabled/disabled
```

```bash
systemctl list-units --type=service --state=running    # liet ke service dang chay
systemctl list-unit-files --state=enabled                # liet ke unit da enable
systemctl list-dependencies nginx                          # xem cay dependency cua mot unit
```

```bash
sudo systemctl daemon-reload      # BAT BUOC sau khi sua file .service thu cong, truoc khi restart
```

> [!warning] Luôn `daemon-reload` sau khi sửa unit file
> systemd cache nội dung unit file trong bộ nhớ; sửa trực tiếp file `.service` trên đĩa mà không chạy `daemon-reload` khiến `systemctl restart` vẫn dùng cấu hình **cũ** — một trong những lỗi phổ biến nhất khi mới làm việc với systemd.

## `systemd-analyze` — phân tích hiệu năng boot

```bash
systemd-analyze                    # tong thoi gian boot (kernel + userspace)
systemd-analyze blame                # liet ke service nao khoi dong lau nhat
systemd-analyze critical-chain         # chuoi dependency quyet dinh thoi gian boot toi thieu
systemd-analyze verify myapp.service     # kiem tra loi cu phap unit file TRUOC khi dua vao dung
```

## `journalctl` — xem log của systemd (chi tiết ở Module 14)

```bash
journalctl -u nginx                # xem log CHI cua mot unit cu the
journalctl -u nginx -f                # theo doi log real-time (giong tail -f)
journalctl -u nginx --since "1 hour ago"   # loc theo thoi gian
journalctl -xe                          # xem log gan nhat kem giai thich loi chi tiet
```

## Viết và cài đặt một unit file tùy chỉnh

```bash
sudo tee /etc/systemd/system/myapp.service << 'EOF'
[Unit]
Description=My Custom Application
After=network.target

[Service]
Type=simple
ExecStart=/opt/myapp/bin/myapp
Restart=on-failure
RestartSec=5
User=myappuser

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now myapp
systemctl status myapp
```

**Best Practice:** unit file tự viết đặt tại `/etc/systemd/system/` (ưu tiên cao nhất, override unit cùng tên từ package), **không** đặt vào `/usr/lib/systemd/system/` hay `/lib/systemd/system/` (dành cho package quản lý — dễ bị ghi đè khi nâng cấp gói).

## `systemctl mask` — chặn hoàn toàn một unit

```bash
sudo systemctl mask ten.service    # tao symlink toi /dev/null - unit KHONG THE duoc start du bang cach nao
sudo systemctl unmask ten.service    # go chan
```

**Khác biệt với `disable`:** `disable` chỉ ngăn tự khởi động cùng hệ thống, vẫn có thể `start` thủ công; `mask` chặn triệt để mọi cách khởi động (kể cả làm dependency của unit khác).

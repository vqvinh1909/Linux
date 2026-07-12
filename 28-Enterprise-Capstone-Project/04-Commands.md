---
title: "04 - Commands"
module: 28
tags: [linux, sysadmin, module-28, commands]
---

# 04 — Tổng hợp lệnh triển khai toàn hệ thống

> Đây là bảng tổng hợp tham chiếu nhanh — mỗi lệnh đã được giải thích chi tiết ở module tương ứng. Xem lại module gốc nếu cần ôn lại lý do/cơ chế.

## Giai đoạn 1: Quản trị user tập trung (Module 09)

```bash
# Tren CA 3 VM - dam bao UID/GID nhat quan
sudo groupadd -g 2001 opsteam
sudo useradd -u 2001 -g opsteam -m -s /bin/bash deploy_user
```

## Giai đoạn 2: Storage nền tảng cho `db01` (Module 19-21)

```bash
# Tren db01
sudo pvcreate /dev/sdb /dev/sdc
sudo vgcreate vg_data /dev/sdb /dev/sdc
sudo lvcreate -L 20G -n lv_db vg_data
sudo mkfs.xfs /dev/vg_data/lv_db
sudo mount /dev/vg_data/lv_db /var/lib/postgresql
```

## Giai đoạn 3: Firewall giữa các VM (Module 18)

```bash
# Tren web01 - chi mo 22 (gioi han IP), 80, 443
sudo firewall-cmd --permanent --zone=trusted --add-source=10.0.0.100/32   # IP quan tri
sudo firewall-cmd --permanent --zone=public --add-service=http --add-service=https
sudo firewall-cmd --reload

# Tren db01 - chi cho phep 5432 TU web01
sudo firewall-cmd --permanent --zone=trusted --add-rich-rule='rule family="ipv4" source address="10.0.0.10/32" port port=5432 protocol=tcp accept'
sudo firewall-cmd --reload
```

## Giai đoạn 4: SSH Hardening + MAC + fail2ban (Module 26)

```bash
# Tren CA 3 VM
sudo sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin no/;s/^#\?PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
sudo sshd -t && sudo systemctl restart sshd
sudo systemctl enable --now fail2ban
getenforce   # hoac aa-status, xac nhan MAC dang enforcing
```

## Giai đoạn 5: Log tập trung (Module 14)

```bash
# Tren backup01 (dong vai tro rsyslog server)
echo 'module(load="imudp")
input(type="imudp" port="514")' | sudo tee /etc/rsyslog.d/10-server.conf
sudo systemctl restart rsyslog

# Tren web01 va db01 (dong vai tro rsyslog client)
echo '*.* @@backup01:514' | sudo tee /etc/rsyslog.d/90-forward.conf
sudo systemctl restart rsyslog
```

## Giai đoạn 6: Backup định kỳ có kiểm thử (Module 22-23)

```bash
# Tren db01 - script backup tu dong (ket hop Module 22 shell scripting)
cat > /usr/local/bin/backup_db.sh << 'SCRIPT'
#!/usr/bin/env bash
set -euo pipefail
SRC="/var/lib/postgresql"
DEST_ROOT="/backup/db01"
TODAY=$(date +%F)
YESTERDAY=$(date -d yesterday +%F)
mkdir -p "$DEST_ROOT/$TODAY"
if [[ -d "$DEST_ROOT/$YESTERDAY" ]]; then
    rsync -a -e ssh --link-dest="backup01:$DEST_ROOT/$YESTERDAY" "$SRC/" "backup01:$DEST_ROOT/$TODAY/"
else
    rsync -a -e ssh "$SRC/" "backup01:$DEST_ROOT/$TODAY/"
fi
SCRIPT
chmod +x /usr/local/bin/backup_db.sh

# Cron chay hang ngay
echo "0 2 * * * /usr/local/bin/backup_db.sh" | crontab -
```

## Giai đoạn 7: Giám sát hiệu năng (Module 24)

```bash
# Tren CA 3 VM
sudo systemctl enable --now sysstat
```

## Giai đoạn 8: Xác minh toàn bộ hệ thống

```bash
# Health check tong hop (ket hop Module 22 script + Module 24 monitoring)
for host in web01 db01 backup01; do
    echo "=== $host ==="
    ssh "$host" 'uptime; df -h / ; systemctl is-active sshd fail2ban sysstat'
done
```

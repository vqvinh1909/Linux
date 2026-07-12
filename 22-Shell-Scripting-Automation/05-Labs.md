---
title: "05 - Labs"
module: 22
tags: [linux, sysadmin, module-22, labs]
---

# 05 — Labs

## Lab 1 (Beginner): Script kiểm tra dung lượng đĩa

Viết script `check_disk.sh` in cảnh báo nếu bất kỳ filesystem nào dùng trên 80% dung lượng.

```bash
#!/usr/bin/env bash
set -euo pipefail

threshold=80
df -h --output=pcent,target | tail -n +2 | while read -r pcent target; do
    pcent_num="${pcent%\%}"
    if (( pcent_num > threshold )); then
        echo "[CANH BAO] $target dang dung ${pcent_num}% (nguong ${threshold}%)"
    fi
done
```

## Lab 2 (Beginner): Script kiểm tra dịch vụ đang chạy

Viết script nhận tên dịch vụ qua tham số dòng lệnh, báo trạng thái.

```bash
#!/usr/bin/env bash
set -euo pipefail
svc="${1:?Usage: $0 <service_name>}"

if systemctl is-active --quiet "$svc"; then
    echo "$svc: OK - dang chay"
else
    echo "$svc: LOI - khong chay"
    exit 1
fi
```

## Lab 3 (Intermediate): Script dọn log tự động, chạy qua cron

Viết script xóa file `.log` cũ hơn 30 ngày trong `/var/log/myapp/`, ghi log hành động vào một file riêng, dùng `trap` để đảm bảo ghi log ngay cả khi bị ngắt giữa chừng.

```bash
#!/usr/bin/env bash
set -euo pipefail

LOGDIR="/var/log/myapp"
ACTIONLOG="/var/log/cleanup_action.log"

log() { echo "$(date '+%F %T') $*" >> "$ACTIONLOG"; }
trap 'log "Script ket thuc (exit code $?)"' EXIT

log "Bat dau don log cu hon 30 ngay trong $LOGDIR"
find "$LOGDIR" -name "*.log" -mtime +30 -print -delete >> "$ACTIONLOG"
log "Hoan tat"
```

Đăng ký chạy hàng ngày qua cron (xem lại Module 11):
```bash
crontab -e
# them dong:
0 3 * * * /usr/local/bin/cleanup_logs.sh
```

## Lab 4 (Intermediate): Script backup idempotent với xử lý lỗi đầy đủ

```bash
#!/usr/bin/env bash
set -euo pipefail

SRC="/etc"
DEST="/backup/etc_$(date +%F).tar.gz"

if [[ -f "$DEST" ]]; then
    echo "Backup hom nay da ton tai, bo qua: $DEST"
    exit 0
fi

tar -czf "$DEST" "$SRC" \
    && echo "Backup thanh cong: $DEST" \
    || { echo "Backup THAT BAI" >&2; exit 1; }
```

## Lab 5 (Advanced): Kiểm tra script bằng `shellcheck` và sửa lỗi

Cố tình viết một script có lỗi quoting (`rm $file` không có ngoặc kép), chạy `shellcheck`, đọc cảnh báo, sửa lại đúng.

```bash
shellcheck lab5_broken.sh
# doc canh bao SC2086 (Double quote to prevent globbing and word splitting)
```

## Lab 6 (Mini Project — Enterprise): Script kiểm tra sức khỏe toàn bộ 3 VM

Kịch bản: viết một script chạy trên `web01` qua SSH (Module 16) đến `db01` và `backup01`, kiểm tra: dịch vụ chính đang chạy, dung lượng đĩa dưới ngưỡng, RAID (nếu có) không degraded — tổng hợp báo cáo một trang.

```bash
#!/usr/bin/env bash
set -euo pipefail

HOSTS=("db01" "backup01")

for host in "${HOSTS[@]}"; do
    echo "=== Kiem tra $host ==="
    ssh "$host" 'df -h / | tail -1; systemctl is-active postgresql 2>/dev/null || true'
done
```

> [!note] Phạm vi Enterprise
> Lab 6 là mô hình thu nhỏ của một script health-check tập trung — trong doanh nghiệp thực tế, việc này thường được thay thế bằng công cụ giám sát chuyên dụng (Zabbix — Module 24), nhưng hiểu cách viết script kiểm tra thủ công là nền tảng trước khi vận hành công cụ giám sát tự động.

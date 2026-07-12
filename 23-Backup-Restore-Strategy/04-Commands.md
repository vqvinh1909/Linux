---
title: "04 - Commands"
module: 23
tags: [linux, sysadmin, module-23, commands]
---

# 04 — Lệnh: tar, rsync, dd, restic

## Backup bằng `tar` (Full, đơn giản)

```bash
sudo tar -czf /backup/etc_$(date +%F).tar.gz /etc
sudo tar -tzf /backup/etc_2026-07-12.tar.gz          # liet ke noi dung, KHONG giai nen (kiem tra nhanh)
sudo tar -xzf /backup/etc_2026-07-12.tar.gz -C /restore_test/    # restore vao thu muc rieng de test
```

## Backup incremental tiết kiệm dung lượng bằng `rsync --link-dest`

```bash
#!/usr/bin/env bash
set -euo pipefail

SRC="/var/www"
DEST_ROOT="/backup/www"
TODAY=$(date +%F)
YESTERDAY=$(date -d yesterday +%F)

mkdir -p "$DEST_ROOT/$TODAY"

if [[ -d "$DEST_ROOT/$YESTERDAY" ]]; then
    rsync -a --delete --link-dest="$DEST_ROOT/$YESTERDAY" "$SRC/" "$DEST_ROOT/$TODAY/"
else
    rsync -a "$SRC/" "$DEST_ROOT/$TODAY/"       # lan dau tien - Full
fi
```

## Backup off-site bằng `rsync` qua SSH

```bash
rsync -avz -e ssh /var/www/ backup01:/backup/www_$(date +%F)/
```

## Clone toàn bộ ổ đĩa bằng `dd`

```bash
lsblk                                           # XAC NHAN dung device truoc khi chay
sudo dd if=/dev/sda of=/dev/sdb bs=4M status=progress conv=sync,noerror
```

> [!danger] Luôn `lsblk` xác nhận trước khi chạy `dd`
> Đảo ngược `if`/`of` hoặc gõ nhầm device sẽ ghi đè dữ liệu vĩnh viễn, không có cảnh báo, không có undo.

## Backup hiện đại với `restic` (mã hóa + dedup)

```bash
restic init --repo /backup/restic_repo                  # khoi tao repository (chi 1 lan)
restic -r /backup/restic_repo backup /var/www              # backup (tu dong dedup + ma hoa)
restic -r /backup/restic_repo snapshots                       # liet ke cac ban snapshot
restic -r /backup/restic_repo restore latest --target /restore_test/    # restore ban moi nhat
```

## Kiểm thử restore (bước bắt buộc, không phải tùy chọn)

```bash
# Quy trinh kiem thu restore dinh ky:
# 1. Chon 1 ban backup ngau nhien (khong luon chon ban moi nhat)
# 2. Restore vao MOI TRUONG RIENG, khong dung production
# 3. Xac minh du lieu: checksum, mo file, kiem tra ung dung chay duoc

sha256sum /var/www/index.html                       # checksum ban goc (luu lai truoc khi co su co)
sha256sum /restore_test/var/www/index.html            # so sanh sau khi restore
```

> [!note] Best Practice — lịch kiểm thử restore
> Tối thiểu hàng quý, kiểm thử restore một bản backup ngẫu nhiên (không phải luôn bản mới nhất) vào môi trường tách biệt, đo thời gian thực hiện (đối chiếu với RTO đã đặt ra) và xác minh tính toàn vẹn dữ liệu bằng checksum.

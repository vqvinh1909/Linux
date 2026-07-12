---
title: "04 - Commands"
module: 22
tags: [linux, sysadmin, module-22, commands]
---

# 04 — Cú pháp & Công cụ

## Khung script chuẩn

```bash
#!/usr/bin/env bash
set -euo pipefail

log_info()  { echo "[INFO] $*"; }
log_error() { echo "[ERROR] $*" >&2; }

cleanup() {
    log_info "Don dep truoc khi thoat..."
    rm -f "${tmpfile:-}"
}
trap cleanup EXIT

tmpfile=$(mktemp)
log_info "Bat dau script: $0"
```

## Biến, điều kiện, vòng lặp

```bash
name="web01"

if [[ "$name" == web* ]]; then
    echo "Day la web server"
elif [[ "$name" == db* ]]; then
    echo "Day la database server"
else
    echo "Khong xac dinh"
fi

for f in /var/log/*.log; do
    echo "Dang xu ly: $f"
done

count=0
while (( count < 5 )); do
    echo "Vong lap thu $count"
    (( count++ ))
done
```

> [!note] `[[ ]]` thay vì `[ ]`
> `[[ ]]` là builtin của Bash, an toàn hơn `[ ]` (test truyền thống POSIX) vì không word-split hay glob-expand biến bên trong, hỗ trợ toán tử `&&`/`||`/`==` (pattern matching) trực tiếp.

## Tham số dòng lệnh với `getopts`

```bash
#!/usr/bin/env bash
set -euo pipefail

usage() { echo "Usage: $0 -u <user> -d <days>"; exit 1; }

while getopts "u:d:h" opt; do
    case "$opt" in
        u) user="$OPTARG" ;;
        d) days="$OPTARG" ;;
        h) usage ;;
        *) usage ;;
    esac
done

: "${user:?Thieu tham so -u}"      # bao loi neu $user chua duoc gan (nho set -u)
: "${days:?Thieu tham so -d}"
```

## Hàm và exit code

```bash
check_service() {
    local svc="$1"
    if systemctl is-active --quiet "$svc"; then
        return 0
    else
        return 1
    fi
}

if check_service "nginx"; then
    log_info "nginx dang chay"
else
    log_error "nginx KHONG chay"
    exit 1
fi
```

## Idempotent pattern — kiểm tra trước khi hành động

```bash
if ! id "deploy" &>/dev/null; then
    useradd -m -s /bin/bash deploy
    log_info "Da tao user deploy"
else
    log_info "User deploy da ton tai, bo qua"
fi
```

## Kiểm tra chất lượng script với `shellcheck`

```bash
sudo apt install shellcheck        # cai dat (Debian/Ubuntu)
shellcheck ten_script.sh              # chay kiem tra, in ra canh bao/loi kem giai thich
```

> [!warning] Chạy `shellcheck` trước khi đưa script vào cron/production
> `shellcheck` phát hiện phần lớn lỗi quoting, word-splitting, biến chưa khai báo — những lỗi Bash không báo khi parse cú pháp nhưng gây sự cố thật khi script chạy với dữ liệu thực tế. Nên tích hợp `shellcheck` vào pipeline CI/CD (Module 27) cho mọi script quan trọng.

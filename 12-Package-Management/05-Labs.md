---
title: "05 - Labs"
module: 12
tags: [linux, sysadmin, module-12, labs]
---

# 05 — Labs

## Lab 1 (Beginner): Cài, gỡ, nâng cấp cơ bản

```bash
sudo apt update
sudo apt install -y tree
tree --version
sudo apt remove -y tree
sudo apt install -y tree        # cai lai, quan sat toc do (thuong nhanh hon vi da co cache)
```

## Lab 2 (Beginner): Tra cứu thông tin package

```bash
apt show nginx           # (hoac dnf info nginx tren RHEL-family)
dpkg -L bash                # xem moi file thuoc ve package bash
dpkg -S /bin/bash             # tim nguoc lai: file nay thuoc package nao
```

## Lab 3 (Intermediate): Xử lý dependency thủ công với `dpkg`

```bash
cd /tmp
apt download htop            # tai ve file .deb ma KHONG cai (chi de thuc hanh)
sudo dpkg -i htop_*.deb
sudo apt install -f            # neu thieu dependency, lenh nay tu dong sua
```

## Lab 4 (Intermediate): Rollback bằng `dnf history` (trên máy RHEL-family)

```bash
sudo dnf install -y htop
dnf history                     # tim ID giao dich vua roi
sudo dnf history undo <ID>        # hoan tac
htop --version                      # xac nhan da bi go
```

## Lab 5 (Mini Project — Advanced): Dựng local APT repository (mô phỏng môi trường air-gapped)

Kịch bản: một mạng nội bộ không có Internet trực tiếp, cần một repository local để các máy trong mạng cài đặt package.

```bash
sudo apt install -y dpkg-dev apache2
mkdir -p /var/www/html/repo/pool

# copy vai file .deb mau vao thu muc pool
cp /var/cache/apt/archives/*.deb /var/www/html/repo/pool/ 2>/dev/null

cd /var/www/html/repo
dpkg-scanpackages pool /dev/null | gzip -9c > pool/Packages.gz

# tren MAY CLIENT khac, tro toi repo local nay:
echo "deb [trusted=yes] http://<ip-may-nay>/repo pool/" | sudo tee /etc/apt/sources.list.d/local-repo.list
sudo apt update
apt search <ten-package-vua-them>
```

Câu hỏi tự kiểm: vì sao dùng `[trusted=yes]` ở đây là chấp nhận được cho lab nội bộ nhưng **không** nên dùng trên repository sản xuất kết nối Internet? Liên hệ lại phần GPG signing ở [[02-Theory]].

## Lab 6 (Enterprise)

> [!note] Ghi chú phạm vi
> Lab 5 ở trên chính là một kịch bản Enterprise thực tế — mạng air-gapped hoặc mạng nội bộ hạn chế truy cập Internet trực tiếp là tình huống phổ biến trong môi trường doanh nghiệp có yêu cầu bảo mật cao (ngân hàng, chính phủ). Một triển khai đầy đủ hơn (đồng bộ mirror tự động, ký GPG cho repo nội bộ, phân phối qua nhiều datacenter) sẽ được mở rộng ở Module 27 — Enterprise Deployment Patterns.

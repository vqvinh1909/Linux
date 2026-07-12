---
title: "05 - Labs"
module: 16
tags: [linux, sysadmin, module-16, labs]
---

# 05 — Labs

## Lab 1 (Beginner): Tạo và triển khai SSH key

```bash
ssh-keygen -t ed25519 -C "lab-module16"
ssh-copy-id -i ~/.ssh/id_ed25519.pub vinh@192.168.56.11
ssh vinh@192.168.56.11        # phai dang nhap KHONG can go mat khau
```

## Lab 2 (Beginner): Cấu hình `~/.ssh/config`

```bash
cat >> ~/.ssh/config << 'EOF'
Host web01
    HostName 192.168.56.11
    User vinh
    IdentityFile ~/.ssh/id_ed25519
EOF
chmod 600 ~/.ssh/config
ssh web01
```

## Lab 3 (Intermediate): So sánh `scp` và `rsync`

```bash
dd if=/dev/urandom of=testfile.bin bs=1M count=50 2>/dev/null
time scp testfile.bin vinh@web01:/tmp/
time rsync -avz testfile.bin vinh@web01:/tmp/

# sua nho 1 byte trong file, roi dong bo lai
echo "x" >> testfile.bin
time scp testfile.bin vinh@web01:/tmp/       # truyen lai TOAN BO 50MB
time rsync -avz testfile.bin vinh@web01:/tmp/  # chi truyen PHAN THAY DOI, nhanh hon nhieu
```

## Lab 4 (Intermediate): Port Forwarding

```bash
# Gia su db01 chay PostgreSQL tren port 5432, chi accessible tu web01
ssh -L 5433:db01.internal:5432 vinh@web01

# Tren mot terminal KHAC (cung may local), ket noi nhu the PostgreSQL chay ngay local:
psql -h localhost -p 5433 -U postgres
```

## Lab 5 (Mini Project — Advanced): Hardening SSH cho cụm 3 VM

Kịch bản: chuyển toàn bộ `web01`/`db01`/`backup01` sang chỉ chấp nhận đăng nhập bằng key, tắt hẳn đăng nhập bằng mật khẩu và đăng nhập root trực tiếp.

```bash
# Tren TUNG may (sau khi da xac nhan key-based login hoat dong tot!)
sudo sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
sudo sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
sudo sshd -t                          # BAT BUOC kiem tra cu phap truoc
sudo systemctl restart sshd

# Tu may khac, xac nhan dang nhap bang key van hoat dong, mat khau bi tu choi
ssh vinh@192.168.56.11
ssh -o PreferredAuthentications=password vinh@192.168.56.11   # PHAI BI TU CHOI
```

Câu hỏi tự kiểm: vì sao bước `sudo sshd -t` là **bắt buộc**, không phải tùy chọn, trước khi restart? Điều gì có thể xảy ra nếu bỏ qua bước này trên server chỉ truy cập được qua SSH?

## Lab 6 (Enterprise)

> [!note] Ghi chú phạm vi
> Lab 5 chính là bước hardening SSH chuẩn doanh nghiệp — vô hiệu hóa đăng nhập mật khẩu và root trực tiếp là yêu cầu bảo mật cơ bản gần như mọi chuẩn tuân thủ (CIS Benchmark, PCI-DSS) đều bắt buộc. Các lớp hardening sâu hơn (Fail2ban chống brute-force, giới hạn theo IP, MFA) sẽ học ở Module 26 — Security Hardening.

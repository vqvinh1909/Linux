---
title: "05 - Labs"
module: 26
tags: [linux, sysadmin, module-26, labs]
---

# 05 — Labs

## Lab 1 (Beginner): Kiểm tra trạng thái MAC hiện tại

```bash
getenforce            # neu la RHEL-based
sudo aa-status         # neu la Ubuntu/Debian
```

## Lab 2 (Intermediate): Tạo policy exception cho SELinux denial

```bash
# Gia lap tinh huong: doi web root sang thu muc khong dung, gay AVC denial
sudo mkdir -p /custom_www
echo "<h1>Test</h1>" | sudo tee /custom_www/index.html
sudo sed -i 's|DocumentRoot .*|DocumentRoot "/custom_www"|' /etc/httpd/conf/httpd.conf
sudo systemctl restart httpd
curl localhost                                  # se loi 403 do SELinux chan

sudo ausearch -m avc -ts recent                # xac nhan co AVC denial
sudo audit2allow -a -M mycustomweb
sudo semodule -i mycustomweb.pp
curl localhost                                  # bay gio thanh cong
```

## Lab 3 (Intermediate): Thiết lập `fail2ban` cho SSH

```bash
sudo apt install fail2ban
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
# sua [sshd] enabled=true, maxretry=3 de test nhanh
sudo systemctl restart fail2ban

# Tu may khac, co tinh dang nhap sai 3-4 lan
ssh -p 22 wronguser@<IP_server>

# Kiem tra
sudo fail2ban-client status sshd
```

## Lab 4 (Advanced): SSH Hardening đầy đủ

```bash
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
sudo sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
sudo sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
sudo sshd -t                                      # KIEM TRA cu phap truoc
sudo systemctl restart sshd

# Xac nhan tu may khac: dang nhap bang mat khau phai BI TU CHOI, bang khoa phai THANH CONG
ssh -o PubkeyAuthentication=no user@server         # ky vong: that bai
ssh -i ~/.ssh/id_ed25519 user@server                 # ky vong: thanh cong
```

## Lab 5 (Mini Project — Enterprise): Áp dụng đầy đủ Defense-in-Depth cho `backup01`

Kịch bản: `backup01` lưu trữ dữ liệu backup nhạy cảm (Module 23), cần được hardening ở mức cao nhất trong 3 VM.

```bash
# Lop 1-2: SSH key-only + firewall gioi han IP quan tri
sudo sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin no/;s/^#\?PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
sudo firewall-cmd --permanent --zone=trusted --add-source=10.0.0.100/32   # chi may quan tri
sudo firewall-cmd --reload

# Lop 3: va loi tu dong
sudo dnf install dnf-automatic
sudo systemctl enable --now dnf-automatic.timer

# Lop 4: xac nhan MAC dang enforcing
getenforce

# Lop 5: fail2ban voi jail recidive
sudo systemctl enable --now fail2ban

# Lop 6: xac nhan log duoc day ve rsyslog trung tam (Module 14)
sudo systemctl status rsyslog
```

Câu hỏi tự kiểm: nếu chỉ được chọn 2 trong 6 lớp trên do giới hạn thời gian triển khai, bạn sẽ chọn 2 lớp nào và vì sao?

## Lab 6 (Enterprise)

> [!note] Ghi chú phạm vi
> Lab 5 áp dụng đúng thứ tự ưu tiên đã học ở [[02-Theory]]: khóa truy cập trước, giảm bề mặt tấn công tiếp theo, vá lỗi và các lớp bổ sung sau cùng — đây là quy trình hardening chuẩn cho mọi server production nhạy cảm trong doanh nghiệp.

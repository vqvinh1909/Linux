---
title: "05 - Labs"
module: 09
tags: [linux, sysadmin, module-09, labs]
---

# 05 — Labs

## Lab 1 (Beginner): Tạo user và group cơ bản

```bash
sudo groupadd developers
sudo useradd -m -s /bin/bash -G developers -c "Test User" testuser1
sudo passwd testuser1

id testuser1                       # xem UID, GID, cac nhom
getent passwd testuser1             # xem dong /etc/passwd cua user nay
```

## Lab 2 (Beginner): Khảo sát `/etc/shadow`

```bash
sudo cat /etc/shadow | grep testuser1
sudo chage -l testuser1
```

Câu hỏi tự kiểm: vì sao lệnh `cat /etc/shadow` cần `sudo` trong khi `cat /etc/passwd` thì không?

## Lab 3 (Intermediate): Tài khoản dịch vụ (service account)

```bash
sudo useradd -r -s /usr/sbin/nologin svc-backup
id svc-backup
su - svc-backup    # thu dang nhap -> phai bi tu choi vi shell la nologin
```

## Lab 4 (Intermediate): Khóa và mở khóa tài khoản

```bash
sudo usermod -L testuser1     # khoa
sudo passwd -S testuser1        # kiem tra trang thai (L = locked)
sudo usermod -U testuser1       # mo khoa
```

## Lab 5 (Mini Project — Advanced): Cấu hình sudo giới hạn theo nguyên tắc Least Privilege

Kịch bản: team vận hành có một nhân viên junior (`testuser1`) chỉ cần quyền khởi động lại dịch vụ `nginx`, không cần toàn quyền root.

```bash
sudo visudo -f /etc/sudoers.d/testuser1
```

Nội dung:
```
testuser1 ALL=(root) NOPASSWD: /usr/bin/systemctl restart nginx, /usr/bin/systemctl status nginx
```

Kiểm tra:
```bash
sudo -u testuser1 sudo -l                              # xem quyen duoc cap
sudo -u testuser1 sudo systemctl restart nginx           # phai chay duoc, khong hoi mat khau
sudo -u testuser1 sudo systemctl restart sshd             # phai BI TU CHOI (ngoai pham vi cho phep)
```

Câu hỏi tự kiểm: vì sao nên tạo file riêng trong `/etc/sudoers.d/` thay vì thêm trực tiếp dòng đó vào `/etc/sudoers`?

## Lab 6 (Enterprise): Chuẩn hóa quản lý user cho team nhiều thành viên

Kịch bản: một team DevOps gồm 3 vai trò — Junior (chỉ xem log), Mid (được restart service), Senior (toàn quyền sudo) — cần được cấp quyền khác nhau, có thể audit.

```bash
sudo groupadd team-junior
sudo groupadd team-mid
sudo groupadd team-senior

sudo useradd -m -G team-junior jr01
sudo useradd -m -G team-mid mid01
sudo useradd -m -G team-senior,sudo sr01

# Junior: chi doc log
sudo visudo -f /etc/sudoers.d/team-junior
```
Nội dung file `team-junior`:
```
%team-junior ALL=(root) NOPASSWD: /usr/bin/journalctl, /bin/cat /var/log/*
```

```bash
# Mid: duoc restart cac service quan trong
sudo visudo -f /etc/sudoers.d/team-mid
```
Nội dung file `team-mid`:
```
%team-mid ALL=(root) NOPASSWD: /usr/bin/systemctl restart nginx, /usr/bin/systemctl restart postgresql
```

Viết vào báo cáo lab: vì sao gán quyền theo **nhóm** (`%team-junior`) thay vì theo từng user riêng lẻ giúp việc quản lý dễ dàng hơn khi team có 20+ thành viên và nhân sự thay đổi thường xuyên.

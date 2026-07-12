---
title: "05 - Labs"
module: 10
tags: [linux, sysadmin, module-10, labs]
---

# 05 — Labs

## Lab 1 (Beginner): `chmod` cơ bản

```bash
mkdir -p ~/lab10 && cd ~/lab10
touch file1.txt
chmod 644 file1.txt && ls -l file1.txt
chmod u+x file1.txt && ls -l file1.txt
chmod 600 file1.txt && ls -l file1.txt
```

## Lab 2 (Beginner): Quan sát `umask`

```bash
umask
touch newfile.txt && ls -l newfile.txt        # quyen mac dinh cua file
mkdir newdir && ls -ld newdir                    # quyen mac dinh cua thu muc
umask 027
touch newfile2.txt && ls -l newfile2.txt          # so sanh voi newfile.txt o tren
```

## Lab 3 (Intermediate): SUID thực hành

```bash
cp /bin/cat ~/lab10/mycat
chmod u+s ~/lab10/mycat
ls -l ~/lab10/mycat        # phai thay chu 's' o vi tri owner-execute
```

Câu hỏi tự kiểm: giải thích vì sao trong thực tế, đặt SUID trên các lệnh copy như thế này rất nguy hiểm nếu binary gốc có lỗ hổng — liên hệ trước Module 26.

## Lab 4 (Intermediate): SGID và Sticky Bit cho thư mục chia sẻ

```bash
sudo mkdir -p /shared/team
sudo chgrp developers /shared/team
sudo chmod 2775 /shared/team          # 2 = SGID

# kiem tra: file moi tao trong day tu dong thuoc group developers
sudo -u testuser1 touch /shared/team/test-sgid.txt
ls -l /shared/team/test-sgid.txt        # group phai la "developers", khong phai primary group cua testuser1
```

```bash
sudo mkdir -p /shared/public
sudo chmod 1777 /shared/public          # 1 = Sticky

sudo -u testuser1 touch /shared/public/a.txt
sudo -u jr01 rm /shared/public/a.txt      # PHAI BI TU CHOI - khong phai owner cua file
```

## Lab 5 (Mini Project — Advanced): ACL cho thư mục chia sẻ nhiều team

Kịch bản: `/shared/project-x` cần: team `developers` đọc-ghi, team `qa` chỉ đọc, user `manager01` toàn quyền — nhưng owner/group cơ bản không đủ vì có tới 3 nhóm quyền khác nhau.

```bash
sudo mkdir -p /shared/project-x
sudo chown root:developers /shared/project-x
sudo chmod 2770 /shared/project-x

sudo setfacl -m g:qa:rx /shared/project-x
sudo setfacl -m u:manager01:rwx /shared/project-x
sudo setfacl -Rm d:g:qa:rx /shared/project-x           # default ACL cho file moi
sudo setfacl -Rm d:u:manager01:rwx /shared/project-x

getfacl /shared/project-x
```

Câu hỏi tự kiểm: nếu chỉ dùng `chmod`/`chown` (không ACL), có cách nào đạt được đúng 3 mức quyền khác nhau (developers rw, qa r, manager01 rwx) trên cùng một thư mục không? Vì sao ACL là công cụ bắt buộc ở đây.

## Lab 6 (Enterprise)

> [!note] Ghi chú phạm vi
> Lab 5 ở trên đã là một tình huống Enterprise thực tế — thư mục chia sẻ nhiều team với yêu cầu phân quyền không thể biểu diễn bằng mô hình owner/group/other cơ bản, buộc phải dùng ACL. Đây là bài toán sysadmin gặp thường xuyên khi vận hành file server nội bộ (Samba/NFS) cho nhiều phòng ban — sẽ mở rộng thêm về chia sẻ qua mạng ở các module Networking sau này.

---
title: "05 - Labs"
module: 06
tags: [linux, sysadmin, module-06, labs]
---

# 05 — Labs

## Lab 1 (Beginner): Khảo sát FHS trên máy thật

1. Trên VM `web01` (đã tạo ở Module 02), chạy `ls -la /` và đối chiếu từng thư mục với bảng ở [[02-Theory]].
2. Xác định `/bin` có phải symlink không: `ls -la / | grep bin`.
3. Ghi lại: hệ thống của bạn có dùng usrmerge hay không (xem [[03-Architecture]]).

## Lab 2 (Beginner): Quan sát inode

1. Tạo file: `echo "hello" > test.txt`
2. Xem số inode: `stat test.txt` hoặc `ls -i test.txt`
3. Đổi tên file: `mv test.txt renamed.txt` → chạy lại `stat renamed.txt`, quan sát: số inode có đổi không? Vì sao (liên hệ nguyên lý `mv` ở [[04-Commands]])?

## Lab 3 (Intermediate): Hard Link vs Soft Link thực hành

```bash
echo "du lieu goc" > file_a.txt
ln file_a.txt file_a_hardlink.txt
ln -s file_a.txt file_a_symlink.txt

ls -li file_a.txt file_a_hardlink.txt file_a_symlink.txt
# So inode cua file_a.txt va file_a_hardlink.txt phai GIONG NHAU
# So inode cua file_a_symlink.txt phai KHAC

rm file_a.txt
cat file_a_hardlink.txt     # Van doc duoc noi dung
cat file_a_symlink.txt      # Loi: No such file or directory (broken symlink)
```

Câu hỏi tự kiểm: vì sao `file_a_hardlink.txt` vẫn đọc được sau khi xóa `file_a.txt`, còn `file_a_symlink.txt` thì không? Trả lời bằng đúng thuật ngữ "link count" và "inode".

## Lab 4 (Intermediate): `find` nâng cao

```bash
mkdir -p ~/lab04/{app,logs,tmp}
touch ~/lab04/logs/app.log ~/lab04/logs/error.log ~/lab04/tmp/cache.tmp

find ~/lab04 -type f -name "*.log"
find ~/lab04 -type f -mtime -1
find ~/lab04 -type f -name "*.tmp" -exec rm {} \;
```

## Lab 5 (Mini Project — Intermediate/Advanced): Xây cây thư mục ứng dụng chuẩn FHS

Kịch bản: bạn triển khai một ứng dụng nội bộ tên `myapp`, cần đặt các thành phần vào đúng vị trí theo chuẩn FHS thay vì gom hết vào một chỗ (lỗi phổ biến của người mới).

```bash
sudo mkdir -p /opt/myapp/bin
sudo mkdir -p /etc/myapp
sudo mkdir -p /var/log/myapp
sudo mkdir -p /var/lib/myapp
sudo mkdir -p /run/myapp

echo "config demo" | sudo tee /etc/myapp/myapp.conf
sudo touch /var/log/myapp/myapp.log
sudo ln -s /opt/myapp/bin/myapp /usr/local/bin/myapp   # symlink de goi lenh ngan gon
```

Giải thích yêu cầu (viết vào báo cáo lab): vì sao binary vào `/opt`, config vào `/etc`, log vào `/var/log`, dữ liệu runtime/PID vào `/run` — không gom chung vào `/opt/myapp` hết.

## Lab 6 (Enterprise)

> [!note] Ghi chú phạm vi
> Theo Master TOC, Module 06 thuộc Part I — Basic, tập trung xây nền tảng filesystem cho một máy đơn lẻ. Một kịch bản Enterprise đúng nghĩa (ví dụ: chuẩn hóa cấu trúc thư mục `/opt`, `/etc`, `/var` đồng bộ qua nhiều server bằng golden image hoặc configuration management) đòi hỏi kiến thức về triển khai đa máy và automation chưa học tới (xem Module 27 — Enterprise Deployment Patterns). Vì vậy module này **không đưa ra Enterprise Lab riêng** để tránh dựng tình huống giả tạo — Lab 5 ở trên đã mô phỏng đúng tư duy "đặt đúng file vào đúng thư mục theo FHS" mà một ứng dụng enterprise thực tế cần tuân thủ.

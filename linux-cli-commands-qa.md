# Linux CLI — Tổng hợp lệnh & Hỏi đáp (Đầy đủ)

> Kết hợp tài liệu khóa học SAP Bootcamp 2026 + ZeroToMastery + GeeksforGeeks + SysAdmin Cheatsheet 2026.

---

## Mục lục
1. [Keyboard Shortcuts & Bash History](#1-keyboard-shortcuts--bash-history)
2. [Điều hướng thư mục](#2-điều-hướng-thư-mục)
3. [File & Directory](#3-file--directory)
4. [Xem nội dung file](#4-xem-nội-dung-file)
5. [Tìm kiếm](#5-tìm-kiếm)
6. [Disk](#6-disk)
7. [Process & CPU](#7-process--cpu)
8. [Memory & Swap](#8-memory--swap)
9. [Phân quyền & Ownership](#9-phân-quyền--ownership)
10. [Network](#10-network)
11. [Service Management (systemd)](#11-service-management-systemd)
12. [Pipe & Redirect](#12-pipe--redirect)
13. [Log & Monitoring](#13-log--monitoring)
14. [SSH & File Transfer](#14-ssh--file-transfer)
15. [Hardware Info](#15-hardware-info)
16. [Bash Aliases & Variables](#16-bash-aliases--variables)
17. [Q&A Phỏng vấn — Fresher (0–2 năm)](#17-qa-phỏng-vấn--fresher-02-năm)
18. [Q&A Phỏng vấn — Mid-level (2–5 năm)](#18-qa-phỏng-vấn--mid-level-25-năm)
19. [Lab thực hành](#19-lab-thực-hành)
20. [Cheat sheet — Nhớ nhanh](#20-cheat-sheet--nhớ-nhanh)

---

## 1. Keyboard Shortcuts & Bash History

```bash
# Shortcuts
Ctrl + L        # Clear màn hình
Ctrl + C        # Dừng lệnh đang chạy
Ctrl + Z        # Tạm dừng (sleep) process
Ctrl + A        # Di chuyển cursor về đầu dòng
Ctrl + E        # Di chuyển cursor về cuối dòng
Ctrl + U        # Xóa toàn bộ dòng
Ctrl + R        # Tìm ngược lịch sử lệnh
Tab Tab         # Gợi ý lệnh / file

# Bash History
history                 # Xem toàn bộ lịch sử lệnh
history | grep ssh      # Tìm lệnh SSH đã dùng
!!                      # Chạy lại lệnh trước
!20                     # Chạy lệnh số 20 trong history
history -c              # Xóa toàn bộ history
```

---

## 2. Điều hướng thư mục

```bash
pwd             # Thư mục hiện tại
cd /var/log     # Di chuyển đến thư mục
cd ~            # Về home directory
cd -            # Quay lại thư mục trước
cd ..           # Lên thư mục cha
ls              # Liệt kê file
ls -l           # Chi tiết (quyền, owner, size)
ls -la          # Bao gồm file ẩn
ls -lh          # Kích thước human-readable
ls -lt          # Sắp xếp theo thời gian chỉnh sửa
ls -lS          # Sắp xếp theo kích thước
tree .          # Hiển thị cây thư mục
```

---

## 3. File & Directory

```bash
# Tạo
touch file.txt              # Tạo file rỗng
mkdir myfolder              # Tạo thư mục
mkdir -p /a/b/c             # Tạo thư mục lồng nhau

# Copy
cp file1 file2              # Copy file
cp -r dir1/ dir2/           # Copy thư mục
cp -p file1 file2           # Giữ nguyên permissions

# Di chuyển / Đổi tên
mv file1 file2              # Đổi tên
mv file1 /tmp/              # Di chuyển

# Xóa
rm file.txt                 # Xóa file
rm -r folder/               # Xóa thư mục
rm -rf folder/              # Xóa không hỏi (cẩn thận!)
shred -vu -n 100 file.txt   # Xóa an toàn (không khôi phục được)

# Symbolic link
ln -s /path/source /path/target     # Tạo symlink
ls -l | grep "^l"                   # Xem symlink
```

---

## 4. Xem nội dung file

```bash
cat file.txt            # Xem toàn bộ file
cat -n file.txt         # Xem kèm số dòng
less file.txt           # Xem phân trang (q để thoát)
more file.txt           # Xem phân trang (đơn giản hơn)
head -n 20 file.txt     # 20 dòng đầu
tail -n 20 file.txt     # 20 dòng cuối
tail -f /var/log/syslog # Xem log REALTIME
watch -n 3 "ls -l"      # Refresh mỗi 3 giây
```

---

## 5. Tìm kiếm

```bash
# grep — tìm trong nội dung file
grep "error" file.txt           # Tìm dòng chứa "error"
grep -i "error" file.txt        # Không phân biệt hoa/thường
grep -r "error" /var/log/       # Tìm đệ quy trong thư mục
grep -v "error" file.txt        # Loại trừ dòng chứa "error"
grep -n "error" file.txt        # Hiển thị số dòng
grep -c "error" file.txt        # Đếm số dòng khớp
grep -w "fail" file.txt         # Khớp cả từ (không phải "failure")
grep -A 3 "error" file.txt      # Hiển thị 3 dòng sau kết quả

# find — tìm file
find / -name "*.conf" 2>/dev/null       # Tìm file .conf, bỏ qua lỗi
find /var -type f -size +100M           # File lớn hơn 100MB
find /var/log -name "*.log" -mtime +30  # File .log cũ hơn 30 ngày
find / -type f -perm /4000              # Tìm file có SUID

# locate — tìm nhanh (cần cài)
sudo apt install plocate
sudo updatedb
locate nginx.conf
locate -i filename      # Case insensitive
```

---

## 6. Disk

```bash
df -h                           # Dung lượng disk toàn hệ thống
df -h /var                      # Dung lượng partition /var
du -sh /var/*                   # Dung lượng từng thư mục trong /var
du -sh /* 2>/dev/null | sort -rh | head -10   # Top 10 thư mục nặng nhất
lsblk                           # Xem phân vùng disk dạng cây
fdisk -l                        # Liệt kê tất cả disk
ncdu                            # Xem disk usage interactive (cần cài)

# Xử lý disk full — quy trình chuẩn
df -h                           # Bước 1: partition nào full?
du -sh /var/*                   # Bước 2: thư mục nào nặng?
find /var -type f -size +100M   # Bước 3: file nào lớn?
find /var/log -name "*.log" -mtime +30 -delete   # Bước 4: xóa log cũ
```

---

## 7. Process & CPU

```bash
top                             # Realtime CPU/RAM/Process
htop                            # top đẹp hơn (cần cài)
ps aux                          # Tất cả process
ps aux --sort=-%cpu | head -10  # Top 10 process ăn CPU
ps aux --sort=-%mem | head -10  # Top 10 process ăn RAM
ps -ef --forest                 # Hiển thị cây process
pgrep nginx                     # Tìm PID theo tên
pstree                          # Cây process

# Kill process
kill <PID>              # Gửi SIGTERM (tắt nhẹ nhàng)
kill -9 <PID>           # Gửi SIGKILL (tắt cứng, không dọn dẹp)
kill -HUP <PID>         # Reload config (dùng cho nginx, apache...)
pkill nginx             # Kill theo tên process
killall nginx           # Kill tất cả process cùng tên

# Background / Foreground
command &               # Chạy background
jobs                    # Xem jobs đang chạy background
fg %1                   # Đưa job 1 về foreground
bg %1                   # Tiếp tục job 1 ở background
nohup command &         # Chạy không bị kill khi logout

# Giám sát I/O
vmstat 1                # CPU, memory, I/O theo giây
iostat                  # I/O per disk
iotop                   # Top process theo I/O (cần cài)
```

---

## 8. Memory & Swap

```bash
free -h                 # RAM và swap (human-readable)
cat /proc/meminfo       # Chi tiết bộ nhớ

# Swap
swapon --show           # Xem swap hiện tại
fallocate -l 2G /swapfile   # Tạo swap file 2GB
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile
# Thêm vào /etc/fstab để persistent:
# /swapfile none swap sw 0 0
```

---

## 9. Phân quyền & Ownership

```bash
# Xem quyền
ls -l file.txt
stat file.txt

# chmod — số
chmod 644 file.txt      # rw-r--r--  (file thường)
chmod 755 script.sh     # rwxr-xr-x  (script)
chmod 600 id_rsa        # rw-------  (private key SSH)
chmod 777 file          # TRÁNH dùng trên production!

# chmod — ký tự
chmod +x script.sh      # Cấp quyền execute
chmod u+r file          # Thêm read cho owner
chmod g-w file          # Bỏ write của group
chmod o-rwx file        # Bỏ hết quyền của others

# Bảng quyền nhanh
# 7 = rwx | 6 = rw- | 5 = r-x | 4 = r-- | 0 = ---

# chown — đổi owner
chown user file.txt
chown user:group file.txt
chown -R user:group /var/app/   # Đệ quy

# Special permissions
chmod u+s executable    # SUID — chạy với quyền owner
chmod g+s /var/shared/  # SGID — file mới kế thừa group
chmod o+t /tmp/         # Sticky bit — chỉ owner mới xóa được file của mình
```

---

## 10. Network

```bash
ip a                        # Xem IP tất cả interface
ip addr show eth0           # Xem IP interface cụ thể
ip route show               # Xem bảng routing
ping google.com             # Kiểm tra kết nối
curl -I http://example.com  # HTTP request (xem header)
wget https://example.com/file.iso   # Download file
wget -c url                 # Resume download bị ngắt

# Port & Connection
ss -tuln                    # Port đang listen (nhanh, thay netstat)
ss -tulpn                   # Kèm process name và PID
netstat -tuln               # Port đang listen (cũ hơn)
ss -tulpn | grep :80        # Kiểm tra port 80 có mở không
lsof -iTCP -sTCP:LISTEN     # File mở theo TCP LISTEN

# DNS
dig google.com              # DNS lookup chi tiết
nslookup google.com         # DNS lookup đơn giản
cat /etc/resolv.conf        # Xem DNS server đang dùng

# Firewall
# Ubuntu
ufw status
ufw allow 22
ufw allow 80/tcp
ufw enable

# CentOS/RHEL
firewall-cmd --list-all
firewall-cmd --add-service=http --permanent
firewall-cmd --reload
```

---

## 11. Service Management (systemd)

```bash
systemctl status nginx          # Xem trạng thái service
systemctl start nginx           # Khởi động service
systemctl stop nginx            # Dừng service
systemctl restart nginx         # Restart service
systemctl reload nginx          # Reload config (không restart)
systemctl enable nginx          # Tự động start khi boot
systemctl disable nginx         # Không start khi boot
systemctl is-enabled nginx      # Kiểm tra có enable không
systemctl list-units            # Xem tất cả unit đang chạy

# SSH cụ thể
# Ubuntu
sudo systemctl status ssh
sudo systemctl restart ssh
# CentOS
sudo systemctl status sshd
sudo systemctl restart sshd

# Xem log service
journalctl -u nginx             # Log của nginx
journalctl -u nginx -f          # Log realtime
journalctl -b -1                # Log của lần boot trước
journalctl --since "1 hour ago" # Log 1 giờ gần nhất

# Boot analysis
systemd-analyze                 # Thời gian boot
systemd-analyze blame           # Service nào làm chậm boot
```

---

## 12. Pipe & Redirect

```bash
# Pipe |
ps aux | grep nginx             # Lọc process nginx
cat file.txt | wc -l            # Đếm số dòng
ls -lSh /etc/ | head -10        # 10 file lớn nhất trong /etc
cat /var/log/auth.log | grep "Failed" | wc -l   # Đếm login thất bại

# Redirect
command > file.txt              # Ghi stdout vào file (ghi đè)
command >> file.txt             # Append vào file
command 2> error.log            # Ghi stderr vào file
command > file.txt 2>&1         # Ghi cả stdout + stderr vào file
command 2>/dev/null             # Bỏ qua lỗi (stderr vào thùng rác)

# Ví dụ thực tế
find / -name "*.conf" 2>/dev/null | head -20
du -sh /* 2>/dev/null | sort -rh | head -10
```

---

## 13. Log & Monitoring

```bash
# Vị trí log quan trọng
/var/log/syslog         # Log hệ thống (Ubuntu)
/var/log/messages       # Log hệ thống (CentOS)
/var/log/auth.log       # Log xác thực, SSH (Ubuntu)
/var/log/secure         # Log xác thực, SSH (CentOS)
/var/log/kern.log       # Log kernel
/var/log/nginx/         # Log nginx
/var/log/apache2/       # Log Apache

# Xem log
tail -f /var/log/syslog                     # Realtime
grep "Failed password" /var/log/auth.log    # Tìm login thất bại
grep -i "error" /var/log/nginx/error.log    # Lỗi nginx

# Logrotate — quản lý log
cat /etc/logrotate.conf
logrotate -f /etc/logrotate.conf    # Force rotate ngay
```

---

## 14. SSH & File Transfer

```bash
# SSH
ssh user@server                     # Kết nối SSH
ssh -p 2222 user@server             # SSH port tùy chỉnh
ssh -v user@server                  # Verbose (debug)

# SSH Key (passwordless)
ssh-keygen -t rsa -b 4096           # Tạo key pair
ssh-copy-id user@server             # Copy public key lên server
cat ~/.ssh/authorized_keys          # Xem key đã authorized

# Config SSH bảo mật (/etc/ssh/sshd_config)
# Port 2222                         # Đổi port
# PermitRootLogin no                # Tắt login root
# PasswordAuthentication no         # Tắt login bằng mật khẩu
# AllowUsers vinh admin             # Chỉ cho phép user cụ thể

# SCP — copy file
scp file.txt user@server:~/                 # Upload
scp user@server:~/file.txt .                # Download
scp -P 2222 file.txt user@server:~/         # Port tùy chỉnh
scp -r folder/ user@server:~/              # Copy thư mục

# Rsync — sync file (tốt hơn SCP)
rsync -av /source/ user@server:/dest/       # Sync lên server
rsync -av --delete /etc/ ~/backup/          # Sync + xóa file thừa
rsync -av -e 'ssh -p 2222' /etc/ user@server:~/backup/
```

---

## 15. Hardware Info

```bash
uname -r                    # Phiên bản kernel
uname -a                    # Toàn bộ thông tin hệ thống
cat /etc/os-release         # Distro đang dùng
uptime                      # Uptime + load average
lscpu                       # Thông tin CPU
free -h                     # RAM
lsblk                       # Disk
lshw -short                 # Tổng hợp hardware (cần cài)
lspci                       # Thiết bị PCI
cat /proc/cpuinfo           # Chi tiết CPU
cat /proc/meminfo           # Chi tiết RAM
dmidecode -t memory         # RAM slots, tốc độ
```

---

## 16. Bash Aliases & Variables

```bash
# Aliases hữu ích — thêm vào ~/.bashrc
alias c='clear'
alias ll='ls -la'
alias ports='ss -tulpn'
alias update='sudo apt update && sudo apt upgrade -y'
alias sshconfig='sudo vim /etc/ssh/sshd_config'
alias myip='curl ifconfig.me'
alias diskcheck='df -h && du -sh /* 2>/dev/null | sort -rh | head -10'

# Variables
echo $PATH              # Đường dẫn executable
echo $HOME              # Home directory
echo $USER              # User hiện tại
echo $SHELL             # Shell đang dùng
export MYVAR="value"    # Set biến môi trường
```

---

## 17. Q&A Phỏng vấn — Fresher (0–2 năm)

### Q1: Làm sao kiểm tra kernel version và distro đang dùng?
```bash
uname -r                # Kernel version
cat /etc/os-release     # Distro
```

### Q2: Lệnh nào xem log realtime?
**A:** `tail -f /var/log/syslog` — flag `-f` (follow) tự cập nhật khi có dòng mới.

### Q3: `2>/dev/null` có nghĩa là gì?
**A:** Bỏ qua stderr (lỗi). `2` = file descriptor của stderr, `/dev/null` = thùng rác Linux.

### Q4: Phân biệt `df -h` và `du -sh`?
**A:**
- `df -h` → tổng quan disk của toàn partition → dùng để biết **partition nào full**
- `du -sh` → dung lượng thư mục cụ thể → dùng để biết **cái gì đang chiếm chỗ**

### Q5: Phân biệt `kill` và `kill -9`?
**A:**
- `kill` → SIGTERM (15): yêu cầu process tự tắt an toàn, dọn dẹp trước
- `kill -9` → SIGKILL (9): kernel tắt ngay, không dọn dẹp → dùng khi process treo

### Q6: Pipe `|` và redirect `>` khác nhau thế nào?
**A:**
- `|` → truyền output lệnh này làm input lệnh khác
- `>` → ghi output vào file (ghi đè)
- `>>` → append vào file

### Q7: `chmod 755` có nghĩa là gì?
**A:** Owner: `rwx` (7), Group: `r-x` (5), Others: `r-x` (5) → Script chạy được bởi tất cả nhưng chỉ owner mới sửa được.

### Q8: Symbolic link là gì?
**A:** Con trỏ tới file/thư mục khác. Tạo bằng `ln -s source target`. Dùng để quản lý version hoặc path mà không cần copy file.

### Q9: User bị "Permission denied" — kiểm tra gì?
**A:**
1. `ls -l file` → xem quyền
2. `stat file` → xem owner
3. Kiểm tra SELinux/AppArmor nếu quyền đúng mà vẫn lỗi

### Q10: Cron job không chạy — debug thế nào?
**A:**
1. Kiểm tra cron service: `systemctl status cron`
2. Dùng absolute path trong script (cron không có `$PATH` đầy đủ)
3. Xem log: `grep CRON /var/log/syslog`
4. Kiểm tra quyền: `chmod +x script.sh`

---

## 18. Q&A Phỏng vấn — Mid-level (2–5 năm)

### Q11: Server disk full 100% — xử lý thế nào?
```bash
df -h                                           # Partition nào full?
du -sh /var/* | sort -rh | head -10             # Thư mục nào nặng?
find /var -type f -size +100M                   # File lớn hơn 100MB
find /var/log -name "*.log" -mtime +30 -delete  # Xóa log cũ
journalctl --vacuum-time=7d                     # Dọn journal log
```

### Q12: CPU 100% — xử lý thế nào?
```bash
top                                     # Xem realtime
ps aux --sort=-%cpu | head -10          # Process nào ăn CPU?
# Nếu process bình thường → điều tra app
# Nếu không bình thường → kill -9 <PID>
```

### Q13: Service chạy nhưng user không truy cập được — debug thế nào?
1. `ss -tulpn | grep <port>` → service có listen không?
2. `ufw status` / `firewall-cmd --list-all` → firewall có chặn không?
3. `getenforce` / `sestatus` → SELinux có chặn không?
4. Xem application log

### Q14: Load average cao nhưng CPU thấp — ý nghĩa là gì?
**A:** Thường là **I/O wait** — process đang bị block chờ disk hoặc network. Kiểm tra bằng `vmstat`, `iostat`, `iotop`.

### Q15: LVM là gì và tại sao dùng trong production?
**A:** Logical Volume Manager — quản lý disk linh hoạt, cho phép resize volume không cần downtime. Tốt hơn partition cố định vì có thể mở rộng online:
```bash
lvextend -L +10G /dev/vg0/lv_var
resize2fs /dev/vg0/lv_var       # ext4
xfs_growfs /var                 # XFS
```

### Q16: SSH login đột ngột không được — debug thế nào?
```bash
systemctl status sshd               # Service còn chạy không?
ss -tulpn | grep :22                # Port 22 có listen không?
grep "Failed\|error" /var/log/auth.log  # Xem log auth
df -h                               # Disk full cũng làm SSH fail!
```

### Q17: Cấu hình passwordless SSH?
```bash
ssh-keygen -t rsa -b 4096       # Tạo key (nhấn Enter các bước)
ssh-copy-id user@server         # Copy public key lên server
ssh user@server                 # Test thử
```

### Q18: Server tự reboot lúc đêm — điều tra thế nào?
```bash
journalctl -b -1        # Log của lần boot trước
last reboot             # Lịch sử reboot
dmesg | grep -i "oom"   # OOM killer có kill không?
```

### Q19: Process crash sau vài giờ chạy — nguyên nhân thường là gì?
**A:** Memory leak, resource exhaustion, hoặc dependency không ổn định. Không nên restart liên tục mà phải monitor memory/resource theo thời gian và phân tích log.

### Q20: rsync tốt hơn scp ở điểm nào?
**A:** rsync chỉ transfer phần đã thay đổi (delta), hỗ trợ resume, nén data, có thể xóa file thừa ở đích. Phù hợp backup và sync lớn.

---

## 19. Lab thực hành

### LAB 1 — Disk full 100% (Production Incident)
```bash
# Tình huống: app không ghi log được
df -h
sudo du -sh /* 2>/dev/null | sort -rh | head -10
du -sh /var/*
find /var -type f -size +100M
find /var/log -name "*.log" -mtime +30 -delete
journalctl --vacuum-time=7d
```

### LAB 2 — CPU 100%
```bash
# Tình huống: server chậm bất thường
top
ps aux --sort=-%cpu | head -10
# Lấy PID từ kết quả trên
kill -9 <PID>
```

### LAB 3 — Kiểm tra service không accessible
```bash
systemctl status nginx
ss -tulpn | grep :80
ufw status
curl -I http://localhost
journalctl -u nginx -n 50
```

### LAB 4 — Tìm ai đang login SSH thất bại
```bash
grep "Failed password" /var/log/auth.log | awk '{print $11}' | sort | uniq -c | sort -rn | head -10
```

---

## 20. Cheat sheet — Nhớ nhanh

```
# Troubleshooting nhanh
Disk full?          → df -h → du -sh → find -size +100M → xóa log cũ
CPU cao?            → top → ps aux --sort=-%cpu → kill -9
RAM thấp?           → free -h → ps aux --sort=-%mem → kill
Port bị chặn?       → ss -tulpn → ufw status → firewall-cmd
SSH không vào?      → systemctl status sshd → df -h → /var/log/auth.log
Service không chạy? → systemctl status → journalctl -u <service>
Log realtime?       → tail -f /var/log/syslog

# Quyền file
644 → file bình thường (rw-r--r--)
755 → script / thư mục (rwxr-xr-x)
600 → SSH private key (rw-------)
777 → TRÁNH dùng production

# Distro chọn nhanh
Dev / Cloud         → Ubuntu
Ngân hàng / CP      → RHEL / AlmaLinux / Rocky
Nhà máy / SAP       → SUSE
Security / Pentest  → Kali
```

---

*Tài liệu học tập — Linux CLI | SAP Bootcamp 2026*
*Nguồn tham khảo: ZeroToMastery, GeeksforGeeks, SysAdmin Cheatsheet 2026*

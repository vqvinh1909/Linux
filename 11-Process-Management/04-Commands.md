---
title: "04 - Commands"
module: 11
tags: [linux, sysadmin, module-11, commands]
---

# 04 — Lệnh: ps, top/htop, kill, nice, jobs, cron, at

## `ps` — xem tiến trình tại một thời điểm (snapshot)

```bash
ps aux                        # tat ca tien trinh, dinh dang BSD (khong dau gach ngang)
ps -ef                         # tat ca tien trinh, dinh dang UNIX/System V
ps aux --sort=-%cpu             # sap xep theo % CPU giam dan
ps aux --sort=-%mem              # sap xep theo % RAM giam dan
ps -p 1234 -o pid,ppid,stat,cmd   # xem chi tiet mot PID cu the
pstree -p                          # xem quan he cha-con dang cay
```

| Cột quan trọng | Ý nghĩa |
|---|---|
| `PID` | Process ID |
| `PPID` | Parent PID |
| `STAT` | Trạng thái tiến trình (R/S/D/T/Z, xem [[02-Theory]]) |
| `%CPU`, `%MEM` | Tỉ lệ dùng CPU/RAM |
| `TIME` | Tổng thời gian CPU đã dùng (không phải thời gian chạy thực tế) |

## `top` / `htop` — theo dõi thời gian thực

```bash
top                # cong cu co san tren MOI distro
htop                 # can cai them (apt/dnf install htop), giao dien mau, de dieu huong hon
```

**Best Practice:** dùng `htop` cho công việc hàng ngày (dễ nhìn, dễ thao tác `kill`/`renice` trực tiếp bằng phím tắt); vẫn cần biết `top` vì nó luôn có sẵn trên mọi hệ thống, kể cả server tối giản mới cài chưa kịp cài thêm gói.

## `kill` / `killall` / `pkill` — gửi signal

```bash
kill 1234              # gui SIGTERM (mac dinh, so 15) toi PID 1234
kill -9 1234             # gui SIGKILL - buoc dung ngay, dung khi SIGTERM khong hieu qua
kill -HUP 1234             # gui SIGHUP - nhieu daemon dung de nap lai config
killall nginx                # gui signal toi MOI tien trinh co ten "nginx"
pkill -f "python.*worker"      # gui signal theo pattern khop dong lenh day du
```

> [!warning] Thứ tự đúng khi dừng một dịch vụ thủ công
> Luôn thử `kill` (SIGTERM) trước, đợi vài giây kiểm tra tiến trình đã thoát chưa (`ps -p PID`), chỉ dùng `kill -9` nếu tiến trình không phản hồi sau thời gian hợp lý. Dừng bằng `SIGKILL` ngay từ đầu có thể làm mất dữ liệu chưa ghi hoặc để lại file lock/tạm gây lỗi lần khởi động kế tiếp.

## `jobs` / `fg` / `bg` / `nohup` / `disown`

```bash
long-running-script.sh &        # chay nen
jobs                              # xem danh sach job cua shell hien tai
fg %1                              # dua job so 1 ve foreground
Ctrl+Z                               # tam dung job foreground hien tai
bg %1                                 # cho job da dung tiep tuc chay nen

nohup long-running-script.sh > out.log 2>&1 &    # chay nen, khong bi SIGHUP khi dong SSH
disown -h %1                                        # bo job khoi bang theo doi cua shell (khong con nhan SIGHUP)
```

## `nice` / `renice` — độ ưu tiên CPU

```bash
nice -n 10 ./heavy-script.sh      # chay voi do uu tien thap hon (nhuong CPU)
renice -n -5 -p 1234                 # doi do uu tien cua tien trinh DANG CHAY (can quyen root neu am)
```

## `cron` — lên lịch chạy lặp lại

```bash
crontab -e                    # sua cron cua user hien tai
crontab -l                      # xem danh sach cron job hien tai
```

Cú pháp một dòng crontab: `phut gio ngay-trong-thang thang ngay-trong-tuan lenh`

```
0 2 * * *   /usr/local/bin/backup-etc.sh          # chay 2:00 sang moi ngay
*/15 * * * * /usr/local/bin/healthcheck.sh          # chay moi 15 phut
0 9 * * 1     /usr/local/bin/weekly-report.sh          # 9:00 sang moi thu Hai
```

**Best Practice:** luôn dùng **đường dẫn tuyệt đối** trong crontab (cho cả lệnh lẫn file input/output) — môi trường `cron` chạy với `PATH` tối giản, khác hẳn shell tương tác, là nguyên nhân phổ biến nhất khiến "script chạy tay được nhưng cron không chạy".

## `at` — lên lịch chạy một lần

```bash
echo "systemctl restart nginx" | at 23:00           # chay mot lan luc 23:00 hom nay
at now + 30 minutes                                    # nhap lenh tuong tac, chay sau 30 phut
atq                                                       # xem danh sach job at dang cho
atrm 3                                                      # xoa job so 3
```

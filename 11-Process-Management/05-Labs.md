---
title: "05 - Labs"
module: 11
tags: [linux, sysadmin, module-11, labs]
---

# 05 — Labs

## Lab 1 (Beginner): Quan sát tiến trình

```bash
ps aux | head -20
ps aux --sort=-%cpu | head -5
pstree -p | head -20
```

## Lab 2 (Beginner): Job control cơ bản

```bash
sleep 300 &
jobs
fg %1
# nhan Ctrl+Z de dung
bg %1
jobs
kill %1              # dung job bang chinh so job, khong can biet PID
```

## Lab 3 (Intermediate): Signal handling trong script

```bash
cat > ~/lab11/trap-demo.sh << 'EOF'
#!/bin/bash
trap 'echo "Da nhan SIGTERM, dang don dep..."; exit 0' SIGTERM
echo "PID cua script: $$"
while true; do sleep 1; done
EOF
chmod +x ~/lab11/trap-demo.sh
~/lab11/trap-demo.sh &
sleep 2
kill %1                # gui SIGTERM, quan sat output "Da nhan SIGTERM..."
```

## Lab 4 (Intermediate): Tạo và quan sát zombie process (mục đích học thuật)

```bash
cat > ~/lab11/zombie-demo.sh << 'EOF'
#!/bin/bash
sleep 2 &
CHILD_PID=$!
wait $CHILD_PID    # neu XOA dong nay, tien trinh con se thanh zombie tam thoi
EOF
chmod +x ~/lab11/zombie-demo.sh
```

Câu hỏi tự kiểm: chạy phiên bản có `wait` và phiên bản đã xóa `wait`, dùng `ps aux | grep Z` để quan sát khác biệt. Giải thích vì sao.

## Lab 5 (Mini Project — Advanced): Lên lịch backup tự động bằng cron

Kịch bản: tự động hóa script backup đã viết ở [[../08-Archive-Compression/05-Labs|Lab 5, Module 08]], chạy hàng đêm.

```bash
crontab -e
```
Thêm dòng:
```
0 2 * * * /usr/local/bin/backup-etc.sh >> /var/log/backup-etc.log 2>&1
```

```bash
# kiem tra cron dang chay dung gio bang cach test truoc voi 'at'
echo "/usr/local/bin/backup-etc.sh" | at now + 1 minute
sleep 70 && cat /var/log/backup-etc.log
```

Câu hỏi tự kiểm: vì sao nên thêm `>> log 2>&1` vào cuối dòng crontab? Điều gì xảy ra nếu không có, và script gặp lỗi?

## Lab 6 (Enterprise)

> [!note] Ghi chú phạm vi
> Lab 5 đã mô phỏng đúng công việc thực tế: tự động hóa backup bằng cron kết hợp ghi log để theo dõi/audit. Một kịch bản Enterprise đầy đủ hơn (kết hợp giám sát cron job có chạy thành công hay không, cảnh báo khi thất bại) đòi hỏi kiến thức về monitoring (Zabbix — Module ngoài phạm vi phần Linux Administrator này) và log tập trung — sẽ được xây dựng lại ở Module 28 — Enterprise Capstone Project.

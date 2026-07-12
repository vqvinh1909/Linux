---
title: "05 - Labs"
module: 07
tags: [linux, sysadmin, module-07, labs]
---

# 05 — Labs

## Chuẩn bị dữ liệu mẫu

```bash
mkdir -p ~/lab07 && cd ~/lab07
cat > access.log << 'EOF'
192.168.1.10 - - [12/Jul/2026:10:01:23] "GET /index.html HTTP/1.1" 200 512
192.168.1.11 - - [12/Jul/2026:10:01:45] "GET /login HTTP/1.1" 404 0
192.168.1.10 - - [12/Jul/2026:10:02:10] "POST /login HTTP/1.1" 500 0
192.168.1.12 - - [12/Jul/2026:10:03:00] "GET /index.html HTTP/1.1" 200 512
192.168.1.10 - - [12/Jul/2026:10:03:44] "GET /favicon.ico HTTP/1.1" 404 0
EOF
```

## Lab 1 (Beginner): `grep` cơ bản

```bash
grep "404" access.log
grep -c "200" access.log
grep -v "200" access.log        # cac dong khong phai ma 200
```

## Lab 2 (Beginner): `sed` thay thế an toàn

```bash
sed 's/GET/get/' access.log                 # xem thu, chua sua file
sed -i.bak 's/HTTP\/1.1/HTTP\/1.0/g' access.log   # sua that, co backup
diff access.log.bak access.log               # kiem tra thay doi
```

## Lab 3 (Intermediate): `awk` trích xuất và tính toán

```bash
awk '{print $1}' access.log                          # cot IP
awk '{print $9}' access.log                           # cot ma HTTP status
awk '$9 == 404 {print $1, $7}' access.log             # IP va URL cua cac request 404
awk '{count[$9]++} END{for (c in count) print c, count[c]}' access.log   # dem theo status code
```

## Lab 4 (Intermediate): Pipeline thống kê Top IP

```bash
awk '{print $1}' access.log | sort | uniq -c | sort -rn
```

Câu hỏi tự kiểm: vì sao phải `sort` trước khi `uniq -c`? Điều gì xảy ra nếu bỏ qua bước `sort`?

## Lab 5 (Mini Project — Advanced): Phân tích log Nginx tìm dấu hiệu tấn công

Kịch bản: bạn nghi ngờ có brute-force login vào trang `/login`.

```bash
# Buoc 1: loc moi request toi /login
grep "/login" access.log > login_attempts.log

# Buoc 2: dem so request theo tung IP
awk '{print $1}' login_attempts.log | sort | uniq -c | sort -rn

# Buoc 3: neu mot IP co qua nhieu request /login trong thoi gian ngan -> nghi van brute-force
awk '$1=="192.168.1.10" {print $4}' login_attempts.log
```

Viết vào báo cáo lab: pipeline trên có thể mở rộng thế nào để chạy tự động mỗi phút và cảnh báo khi một IP vượt ngưỡng (liên hệ trước tới Module 22 — Shell Scripting và Module 11 — cron).

## Lab 6 (Enterprise)

> [!note] Ghi chú phạm vi
> Đây là kỹ năng nền tảng dùng xuyên suốt công việc sysadmin (phân tích log, viết script giám sát), chưa đủ ngữ cảnh cho một Enterprise Lab đa dịch vụ riêng biệt. Lab 5 ở trên đã mô phỏng đúng một tình huống thực chiến (phát hiện brute-force qua log Nginx) mà một sysadmin cấp Junior/Mid thường gặp; kịch bản đa máy/tự động hóa đầy đủ sẽ được xây dựng lại ở Module 28 — Enterprise Capstone Project khi đã có đủ kiến thức về cron, script và alerting.

---
title: "05 - Labs"
module: 08
tags: [linux, sysadmin, module-08, labs]
---

# 05 — Labs

## Lab 1 (Beginner): Đóng gói và giải nén cơ bản

```bash
mkdir -p ~/lab08/data && cd ~/lab08
echo "sample data" > data/file1.txt
echo "more data" > data/file2.txt

tar -cvf archive.tar data/
tar -tvf archive.tar          # kiem tra noi dung truoc khi giai nen
mkdir restore && tar -xvf archive.tar -C restore
diff -r data restore/data      # xac nhan giong het ban goc
```

## Lab 2 (Beginner): So sánh dung lượng nén

```bash
dd if=/dev/urandom of=random.bin bs=1M count=5 2>/dev/null   # du lieu ngau nhien, kho nen
head -c 5000000 /var/log/syslog > text.bin 2>/dev/null || yes "log line lap lai nhieu lan" | head -c 5000000 > text.bin

for f in random.bin text.bin; do
  cp $f ${f}.gz.src && gzip -k ${f}.gz.src
  cp $f ${f}.xz.src && xz -k ${f}.xz.src
  cp $f ${f}.zst.src && zstd -k -q ${f}.zst.src
done
ls -lh *.gz *.xz *.zst
```

Câu hỏi tự kiểm: dữ liệu ngẫu nhiên (`random.bin`) và dữ liệu văn bản lặp lại (`text.bin`) nén khác nhau thế nào? Vì sao?

## Lab 3 (Intermediate): Nén với nhiều thuật toán, đo thời gian

```bash
time tar -czf backup.tar.gz data/
time tar -cJf backup.tar.xz data/
time tar --zstd -cf backup.tar.zst data/
ls -lh backup.tar.*
```

Ghi lại vào báo cáo lab: thuật toán nào nhanh nhất, thuật toán nào cho file nhỏ nhất, đánh đổi ra sao.

## Lab 4 (Intermediate): Đóng gói backup có loại trừ file không cần thiết

```bash
tar --exclude='*.log' --exclude='*.tmp' -czvf app-backup.tar.gz /opt/myapp
```

## Lab 5 (Mini Project — Advanced): Script backup + nén xoay vòng

Kịch bản: viết một quy trình backup thư mục `/etc` hàng ngày, đặt tên file theo ngày, tự nén bằng zstd để tiết kiệm dung lượng lưu trữ dài hạn.

```bash
#!/bin/bash
BACKUP_DIR="/var/backups/etc"
DATE=$(date +%F)
mkdir -p "$BACKUP_DIR"
tar --zstd -cf "$BACKUP_DIR/etc-backup-$DATE.tar.zst" /etc
find "$BACKUP_DIR" -name "*.tar.zst" -mtime +30 -delete   # xoa backup cu hon 30 ngay
```

Câu hỏi tự kiểm: dòng `find ... -mtime +30 -delete` có vai trò gì trong chiến lược backup? Liên hệ trước tới Module 23 — Backup & Restore Strategy.

## Lab 6 (Enterprise)

> [!note] Ghi chú phạm vi
> Đây là kỹ năng nền tảng (nén/đóng gói) được dùng lại trong hầu hết mọi module sau (backup, log rotation, chuyển file). Lab 5 ở trên đã mô phỏng đúng một script backup xoay vòng thực tế mà một sysadmin Junior thường triển khai bằng cron; một kịch bản Enterprise đầy đủ (backup nhiều server, retention policy phức tạp, kiểm tra tính toàn vẹn, gửi sang storage ngoài) sẽ được xây dựng chi tiết ở Module 23 — Backup & Restore Strategy khi đã có đủ ngữ cảnh.

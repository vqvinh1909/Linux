---
title: "06 - Troubleshooting"
module: 11
tags: [linux, sysadmin, module-11, troubleshooting]
---

# 06 — Troubleshooting

## Sự cố 1: Quá nhiều zombie process tích lũy

**Chẩn đoán:**
```bash
ps aux | awk '$8=="Z" {print}'      # liet ke tien trinh state Z
ps -o ppid= -p <PID_zombie>          # tim PPID cua zombie de xac dinh tien trinh cha "co loi"
```

**Nguyên nhân gốc:** tiến trình cha có lỗi lập trình, không gọi `wait()`/`waitpid()` để nhận exit code của con.

**Khắc phục:** zombie tự thân không tốn tài nguyên đáng kể (chỉ một entry trong bảng tiến trình) nên không nguy hiểm ngay, nhưng số lượng lớn có thể chạm giới hạn PID tối đa của hệ thống. Giải pháp thật sự là sửa lỗi trong chương trình cha; nếu không sửa được, restart tiến trình cha sẽ khiến zombie được `init`/PID 1 nhận nuôi và dọn dẹp.

## Sự cố 2: `kill -9` không giết được tiến trình

**Chẩn đoán:**
```bash
ps -o pid,stat,comm -p <PID>     # kiem tra STAT: neu la 'D', day la nguyen nhan
cat /proc/<PID>/status | grep State
```

**Nguyên nhân gốc:** tiến trình đang ở **D-state** (uninterruptible sleep, thường chờ I/O), không nhận bất kỳ signal nào kể cả `SIGKILL`.

**Khắc phục:** không có cách "buộc" kernel giết tiến trình D-state — phải chờ I/O hoàn tất (hoặc timeout). Nếu tình trạng D-state kéo dài bất thường, thường là dấu hiệu vấn đề phần cứng (đĩa lỗi, NFS server không phản hồi) cần điều tra riêng (`dmesg`, log kernel — liên hệ Module 25).

## Sự cố 3: Cron job không chạy dù crontab đúng cú pháp

**Chẩn đoán theo thứ tự:**
```bash
systemctl status cron          # (Debian/Ubuntu) hoac crond (RHEL) - dich vu co dang chay khong
grep CRON /var/log/syslog        # xem cron co thu chay job va bao loi gi khong
crontab -l                         # xac nhan dong crontab dung nhu mong doi
```

**Nguyên nhân thường gặp:**
- Dùng đường dẫn tương đối trong script/lệnh — `cron` chạy với `PATH` tối giản, không có các đường dẫn bổ sung mà shell tương tác có.
- Script không có quyền thực thi (`chmod +x`).
- Script cần biến môi trường chỉ có trong `.bashrc` — `cron` **không** nạp file này.

**Khắc phục:** luôn dùng đường dẫn tuyệt đối, khai báo tường minh biến môi trường cần thiết ngay trong script hoặc đầu crontab, luôn redirect output vào log để biết chính xác lỗi gì.

## Common Mistakes

- Dùng `kill -9` như bước đầu tiên thay vì thử `SIGTERM` trước.
- Quên `nohup`/`disown` khi chạy tác vụ dài hơi qua SSH rồi ngạc nhiên khi nó dừng lúc đóng terminal.
- Viết cron job không redirect output — khi lỗi xảy ra, không có log nào để tra.
- Nhầm lẫn `TIME` (tổng thời gian CPU đã dùng) với thời gian tiến trình đã chạy thực tế (`ELAPSED`) trong output của `ps`.

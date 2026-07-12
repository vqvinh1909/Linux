---
title: "06 - Troubleshooting"
module: 23
tags: [linux, sysadmin, module-23, troubleshooting]
---

# 06 — Troubleshooting

## Sự cố 1: Backup chạy "thành công" nhiều tháng nhưng restore lại lỗi

**Nguyên nhân gốc:** chưa từng kiểm thử restore — lỗi có thể nằm ở quyền file, thiếu metadata, file bị corrupt âm thầm, hoặc script backup có bug không phát hiện được qua log "thành công" bề ngoài.

**Khắc phục:** thiết lập lịch kiểm thử restore định kỳ (tối thiểu hàng quý) vào môi trường tách biệt, xác minh bằng checksum — coi đây là bước bắt buộc của quy trình backup, không phải việc làm thêm.

## Sự cố 2: Dung lượng backup tăng nhanh bất thường dù dữ liệu gốc không đổi nhiều

**Chẩn đoán:**
```bash
du -sh /backup/*                    # xem tung ban backup
du -sh --apparent-size /backup/*      # so sanh voi kich thuoc "that" neu khong co hard link
```

**Nguyên nhân gốc:** script `rsync` quên flag `--link-dest`, khiến mỗi lần backup tạo bản Full hoàn toàn mới thay vì tái sử dụng hard link cho file không đổi.

**Khắc phục:** kiểm tra lại script, đảm bảo `--link-dest` trỏ đúng tới thư mục backup gần nhất.

## Sự cố 3: `dd` chạy nhầm chiều, ghi đè mất dữ liệu

**Nguyên nhân gốc:** đảo ngược `if`/`of`, hoặc gõ nhầm tên device (ví dụ `/dev/sda` thay vì `/dev/sdb`).

**Khắc phục:** không có cách khôi phục nếu chưa có backup khác — đây là lý do luôn `lsblk` xác nhận kỹ trước khi chạy `dd`, và cân nhắc dùng `rsync`/`tar` (an toàn hơn, có thể dry-run) thay vì `dd` khi không thực sự cần clone ở mức block.

## Sự cố 4: Chuỗi Incremental backup bị gián đoạn, không restore được đến ngày cần

**Nguyên nhân gốc:** một bản incremental giữa chuỗi bị hỏng hoặc thiếu (ví dụ job cron thất bại một đêm mà không ai để ý).

**Khắc phục:** giám sát log job backup mỗi lần chạy (không chỉ tin tưởng "chắc nó chạy"); cân nhắc chuyển sang Differential hoặc `rsync --link-dest` (không có tính phụ thuộc chuỗi tuyến tính) cho các hệ thống quan trọng.

## Common Mistakes

- Chỉ backup, không bao giờ restore-test.
- Lưu mọi bản backup trên cùng 1 server/ổ đĩa với dữ liệu gốc — vi phạm nguyên tắc "2 loại phương tiện" và "1 bản off-site".
- Tin tưởng `chattr +i` là giải pháp immutable "thật sự" chống lại kẻ tấn công có quyền root.
- Không giám sát dung lượng backup tăng bất thường — dấu hiệu sớm của lỗi cấu hình (thiếu `--link-dest`, backup trùng lặp).

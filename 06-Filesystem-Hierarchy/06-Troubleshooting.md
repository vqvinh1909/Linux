---
title: "06 - Troubleshooting"
module: 06
tags: [linux, sysadmin, module-06, troubleshooting]
---

# 06 — Troubleshooting

## Sự cố 1: Lỡ tay `rm -rf` xóa nhầm

**Triệu chứng:** dữ liệu biến mất ngay lập tức, không có xác nhận thêm.

**Nguyên nhân gốc:** biến môi trường rỗng hoặc dấu cách sai trong lệnh, ví dụ:
```bash
rm -rf "$BACKUP_DIR"/*   # neu $BACKUP_DIR rong -> thanh rm -rf /*
```

**Cách xử lý:**
1. Ngừng ghi thêm vào ổ đĩa ngay lập tức (giảm nguy cơ data block bị ghi đè).
2. Nếu là filesystem hỗ trợ (ext4/XFS), có thể thử công cụ phục hồi chuyên dụng (`extundelete`, `photorec`) — tỉ lệ thành công không đảm bảo, không phải quy trình chính thức.
3. Biện pháp thật sự đáng tin cậy: **khôi phục từ backup** (xem Module 23).

**Phòng ngừa:** luôn `echo` thử biến trước khi dùng trong lệnh xóa, dùng `set -u` trong script để bash báo lỗi khi biến chưa khai báo thay vì âm thầm coi là rỗng, cân nhắc alias `rm` thành `rm -i` cho tài khoản cá nhân (không nên áp dụng cho script tự động).

## Sự cố 2: Symlink gãy (broken/dangling symlink)

**Triệu chứng:** `ls -l` hiện symlink màu đỏ nhấp nháy (terminal có màu) hoặc lệnh `cat` báo "No such file or directory" dù thấy file trong `ls`.

**Chẩn đoán:**
```bash
find /duong/dan -xtype l    # tim moi symlink gay trong cay thu muc
readlink -f ten_symlink     # xem duong dan symlink dang tro toi dau
```

**Nguyên nhân thường gặp:** file đích bị xóa/di chuyển, hoặc symlink dùng đường dẫn tương đối bị gọi từ thư mục làm việc khác (xem Best Practice ở [[04-Commands]]).

**Khắc phục:** xóa và tạo lại symlink trỏ đúng đích, hoặc sửa lại đường dẫn đích nếu file đã bị di chuyển.

## Sự cố 3: Hết dung lượng ghi được dù `df -h` báo còn trống ("No space left on device" nhưng còn dung lượng)

**Nguyên nhân gốc:** hết **inode**, không phải hết **byte**. Mỗi filesystem có số lượng inode cố định được cấp phát lúc format; nếu có quá nhiều file nhỏ (ví dụ hàng triệu session file, cache file), inode có thể cạn trước khi dung lượng byte cạn.

**Chẩn đoán:**
```bash
df -h /duong/dan      # con trong ve dung luong (byte)
df -i /duong/dan      # kiem tra rieng so luong inode con trong
```

Nếu `df -i` báo `IUse% = 100%` trong khi `df -h` vẫn còn trống → chính là hết inode.

**Khắc phục:** xóa bớt file nhỏ không cần thiết (thường là cache/session cũ), hoặc với hệ thống mới cân nhắc format lại với số inode lớn hơn (`mkfs.ext4 -N <so_inode>`) — không thể tăng số inode của filesystem ext4 đang chạy mà không format lại.

## Sự cố 4: `cp`/`mv` báo "Permission denied"

**Chẩn đoán theo thứ tự:**
1. Kiểm tra quyền ghi trên **thư mục đích** (không phải file nguồn) — vì tạo file mới cần quyền write trên thư mục chứa nó: `ls -ld /duong/dan/dich`.
2. Nếu là `mv` khác filesystem, cũng cần quyền write trên thư mục nguồn (vì phải xóa entry ở nguồn sau khi copy xong).
3. Kiểm tra ACL bổ sung nếu quyền cơ bản (rwx) trông hợp lệ nhưng vẫn bị từ chối: `getfacl /duong/dan` (học sâu ở Module 10).

## Common Mistakes

- Nhầm lẫn `mv` là luôn "copy rồi xóa" — thực ra chỉ đúng khi khác filesystem; cùng filesystem chỉ là đổi entry, cực nhanh.
- Tưởng `rm -rf` có thể hoàn tác như Thùng rác trên Windows/macOS GUI.
- Dùng `cp` thường (không `-a`) để backup thư mục có hard link, làm mất đặc tính chia sẻ inode.
- Tạo symlink bằng đường dẫn tương đối rồi thắc mắc vì sao nó gãy khi gọi từ cron (cron chạy với working directory khác).

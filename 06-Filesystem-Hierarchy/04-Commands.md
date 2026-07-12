---
title: "04 - Commands"
module: 06
tags: [linux, sysadmin, module-06, commands]
---

# 04 — Lệnh: ls, cp, mv, rm, find, stat, ln

## `ls` — liệt kê nội dung thư mục

**Nguyên lý:** đọc bảng ánh xạ tên→inode của thư mục; với `-l` phải mở thêm từng inode để lấy metadata hiển thị.

| Tham số | Ý nghĩa |
|---|---|
| `-l` | Định dạng dài: quyền, chủ sở hữu, nhóm, kích thước, timestamp |
| `-a` | Hiện cả file ẩn (bắt đầu bằng `.`) |
| `-h` | Kích thước dễ đọc (K/M/G) — dùng cùng `-l` |
| `-i` | Hiện số inode |
| `-t` | Sắp xếp theo thời gian sửa đổi |
| `-R` | Đệ quy vào thư mục con |

```bash
ls -lahi /etc
```

**Best Practice:** dùng `ls -li` để so sánh số inode khi nghi ngờ hai tên file có phải cùng một hard link hay không.

## `cp` — sao chép file/thư mục

**Nguyên lý:** tạo **inode mới** và data block mới (bản sao độc lập) — khác hard link (chia sẻ inode) hoàn toàn.

| Tham số | Ý nghĩa |
|---|---|
| `-r`, `-R` | Sao chép đệ quy (bắt buộc khi copy thư mục) |
| `-p` | Giữ nguyên permission, owner, timestamp |
| `-a` | Archive mode: tương đương `-rp` + giữ symlink dạng symlink |
| `-v` | Verbose, in ra từng file đang copy |
| `-i` | Hỏi xác nhận trước khi ghi đè |

```bash
cp -av /etc/nginx /root/nginx-backup
```

**Troubleshooting:** `cp` không giữ hard link (biến hard link thành 2 file độc lập với 2 inode riêng) trừ khi dùng `-a` hoặc `--preserve=links` — cần lưu ý khi backup cấu trúc có hard link.

## `mv` — di chuyển / đổi tên

**Nguyên lý:** nếu đích **cùng filesystem**, `mv` chỉ đổi entry trong bảng thư mục (đổi tên/di chuyển con trỏ), **không** đọc/ghi lại data block → gần như tức thời bất kể file lớn cỡ nào. Nếu đích **khác filesystem** (khác partition/mount point), kernel phải copy toàn bộ data rồi xóa bản gốc — chậm hơn nhiều với file lớn.

```bash
mv old-name.txt new-name.txt        # cùng filesystem: gần như tức thời
mv /data/bigfile.iso /mnt/usb/      # khác filesystem: copy + xóa
```

## `rm` — xóa file

**Nguyên lý:** giảm link count của inode đi 1; data block chỉ giải phóng khi link count = 0 và không còn tiến trình nào mở file (xem FAQ ở [[02-Theory]]).

| Tham số | Ý nghĩa |
|---|---|
| `-r` | Đệ quy (bắt buộc khi xóa thư mục) |
| `-f` | Force, không hỏi xác nhận, bỏ qua lỗi file không tồn tại |
| `-i` | Hỏi xác nhận từng file |
| `-v` | Verbose |

> [!danger] Cảnh báo an toàn
> `rm -rf /duong/dan` **không có Thùng rác (Trash)** — xóa xong không thể phục hồi qua giao diện thông thường. Luôn kiểm tra lại đường dẫn (đặc biệt biến môi trường có thể rỗng, ví dụ `rm -rf "$VAR"/*` khi `$VAR` rỗng sẽ thành `rm -rf /*`) trước khi Enter. Xem thêm [[06-Troubleshooting]].

## `find` — tìm file theo điều kiện

**Nguyên lý:** duyệt cây thư mục (traversal), với mỗi entry gọi `stat()` để lấy metadata rồi so khớp điều kiện — khác `locate` (tra cứu index đã lập sẵn, nhanh hơn nhưng có thể không cập nhật realtime).

| Tham số | Ý nghĩa |
|---|---|
| `-name "pattern"` | Khớp tên file (glob, phân biệt hoa/thường) |
| `-iname "pattern"` | Như `-name` nhưng không phân biệt hoa/thường |
| `-type f\|d\|l` | Lọc theo loại: file thường / thư mục / symlink |
| `-mtime -7` | Sửa đổi trong vòng 7 ngày qua |
| `-size +100M` | Kích thước lớn hơn 100MB |
| `-inum N` | Tìm theo số inode (hữu ích để tìm mọi hard link cùng trỏ 1 inode) |
| `-exec cmd {} \;` | Thực thi lệnh trên từng kết quả tìm được |

```bash
find /var/log -type f -name "*.log" -mtime -7
find / -inum 123456 2>/dev/null   # tìm tất cả hard link cùng trỏ inode 123456
find /tmp -type f -mtime +30 -exec rm {} \;
```

## `stat` — xem chi tiết metadata (inode)

**Nguyên lý:** gọi trực tiếp syscall `stat()`, in ra toàn bộ nội dung inode — đây là công cụ trực quan nhất để "nhìn thấy" khái niệm inode đã học ở [[02-Theory]].

```bash
stat file_a.txt
```

Output mẫu gồm: `Inode`, `Links` (link count), `Access/Modify/Change` timestamp (lưu ý `Change` = thời điểm metadata thay đổi, khác `Modify` = thời điểm nội dung thay đổi).

## `ln` — tạo link

| Tham số | Ý nghĩa |
|---|---|
| (không tham số) | Tạo hard link: `ln target linkname` |
| `-s` | Tạo soft link: `ln -s target linkname` |
| `-f` | Ghi đè nếu linkname đã tồn tại |

```bash
ln file_a.txt file_a_hardlink.txt      # hard link
ln -s /var/log/nginx/access.log ~/access.log   # soft link
```

**Best Practice:** ưu tiên **đường dẫn tuyệt đối** khi tạo symlink dùng lâu dài (ví dụ script cron), vì symlink dùng đường dẫn tương đối sẽ gãy nếu bị gọi từ thư mục làm việc khác.

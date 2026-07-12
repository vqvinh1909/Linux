---
title: "02 - Theory"
module: 06
tags: [linux, sysadmin, module-06, theory, fhs, inode]
---

# 02 — Lý thuyết: FHS, Inode, Link

## Filesystem Hierarchy Standard (FHS)

FHS là đặc tả (hiện do Linux Foundation duy trì) quy định thư mục nào chứa loại dữ liệu gì, giúp mọi distro tuân thủ có cấu trúc dự đoán được — một sysadmin quen RHEL có thể làm việc ngay trên Ubuntu vì FHS gần như giống nhau.

| Thư mục | Vai trò |
|---|---|
| `/bin`, `/sbin` | Lệnh cơ bản (nay thường là symlink trỏ vào `/usr/bin`, `/usr/sbin` trên distro hiện đại — hợp nhất "usrmerge") |
| `/boot` | Kernel, initramfs, cấu hình GRUB (đã học Module 04) |
| `/dev` | File thiết bị (đã liên hệ Module 01 — "everything is a file") |
| `/etc` | File cấu hình hệ thống — hầu như mọi module sau đều chỉnh sửa gì đó trong đây |
| `/home` | Thư mục cá nhân từng user thường |
| `/opt` | Phần mềm bổ sung cài riêng lẻ, không qua package manager |
| `/proc`, `/sys` | Virtual filesystem (đã học chi tiết Module 01) |
| `/root` | Thư mục home riêng của user root (không nằm trong `/home`) |
| `/run` | Dữ liệu runtime tạm thời (tmpfs, mất khi reboot) — chứa PID file, socket |
| `/srv` | Dữ liệu phục vụ bởi dịch vụ chạy trên máy (web, ftp...) |
| `/tmp` | File tạm, có thể bị dọn định kỳ (một số distro mount `/tmp` là tmpfs) |
| `/usr` | Phần lớn phần mềm và dữ liệu chỉ đọc của hệ thống |
| `/var` | Dữ liệu thay đổi theo thời gian: log (`/var/log`), cache, spool |

## Inode — điều thực sự định danh một file

Đây là khái niệm hay bị hiểu nhầm nhất: **tên file không phải là file**. Mỗi file có một **inode** — cấu trúc dữ liệu chứa toàn bộ metadata (quyền, chủ sở hữu, kích thước, timestamp, con trỏ tới data block chứa nội dung thật) và một **số inode** duy nhất trong filesystem. Thư mục chỉ là một bảng ánh xạ **tên file → số inode** — bản thân tên file không lưu ở đâu khác ngoài bảng này.

## Hard Link vs Soft Link (Symlink)

| Tiêu chí | Hard Link | Soft Link (Symlink) |
|---|---|---|
| Cơ chế | Thêm một tên khác trỏ tới **cùng inode** | Tạo file **mới, inode riêng**, nội dung là một chuỗi đường dẫn tới file gốc |
| Xóa file gốc | Hard link vẫn còn dùng được (dữ liệu chỉ mất khi **mọi** hard link trỏ tới inode đó bị xóa) | Symlink trở thành "gãy" (dangling/broken link) — trỏ tới đường dẫn không còn tồn tại |
| Qua ranh giới filesystem/partition khác | Không thể (inode chỉ có ý nghĩa trong cùng filesystem) | Có thể (chỉ là một chuỗi đường dẫn) |
| Link tới thư mục | Không được phép (tránh vòng lặp) | Được phép |
| Câu lệnh tạo | `ln target linkname` | `ln -s target linkname` |

## Wildcard (Glob Pattern)

Shell (không phải lệnh) tự mở rộng wildcard thành danh sách file khớp **trước khi** truyền cho lệnh — đây là ứng dụng thực tế khác của kiến thức "shell xử lý trước khi exec" đã học ở Module 05.

| Wildcard | Ý nghĩa |
|---|---|
| `*` | Khớp bất kỳ chuỗi ký tự nào (kể cả rỗng), không khớp file ẩn (bắt đầu bằng `.`) trừ khi gõ tường minh |
| `?` | Khớp đúng một ký tự bất kỳ |
| `[abc]` | Khớp một trong các ký tự trong ngoặc |
| `[0-9]` | Khớp một chữ số |

## Ưu điểm và Nhược điểm: Hard Link vs Soft Link

| Tiêu chí | Hard Link | Soft Link |
|---|---|---|
| An toàn khi xóa file gốc | Cao (dữ liệu còn tới khi mọi hard link bị xóa) | Thấp (dễ gãy) |
| Linh hoạt (trỏ qua filesystem khác, tới thư mục) | Thấp | Cao |
| Dễ nhận biết là link khi `ls -l` | Không (trông y hệt file thường) | Có (hiển thị `-> target`) |
| Use case phổ biến | Backup nhanh không tốn thêm dung lượng (trong cùng filesystem) | Trỏ nhanh tới file/thư mục ở nơi khác, quản lý version (ví dụ `/usr/bin/python3 -> python3.12`) |

## FAQ

**Hỏi: Vì sao `rm` một file có nhiều hard link không xóa được dữ liệu ngay?**
Trả lời: `rm` chỉ xóa **một entry tên trong thư mục** (giảm link count của inode đi 1), không trực tiếp xóa data block. Kernel chỉ thực sự giải phóng data block khi link count về 0 **và** không còn tiến trình nào đang mở file đó.

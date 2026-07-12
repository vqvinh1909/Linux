---
title: "02 - Theory"
module: 10
tags: [linux, sysadmin, module-10, theory, permission, acl]
---

# 02 — Lý thuyết: rwx, SUID/SGID/Sticky, umask, ACL

## Mô hình quyền rwx cơ bản

Mỗi file/thư mục có 3 nhóm quyền, mỗi nhóm gồm 3 bit read/write/execute:

```
-rwxr-xr--
 owner grp other
```

| Vị trí | Đối tượng |
|---|---|
| Ký tự 1 | Loại file (`-` file thường, `d` thư mục, `l` symlink) |
| Ký tự 2-4 | Quyền của **owner** (chủ sở hữu) |
| Ký tự 5-7 | Quyền của **group** (nhóm sở hữu) |
| Ký tự 8-10 | Quyền của **other** (mọi user khác) |

Trên **thư mục**, `r`/`w`/`x` mang ý nghĩa khác file thường:

| Bit | Trên file thường | Trên thư mục |
|---|---|---|
| `r` | Đọc nội dung file | Liệt kê tên file trong thư mục (`ls`) |
| `w` | Ghi/sửa nội dung file | Tạo/xóa/đổi tên file **bên trong** thư mục |
| `x` | Thực thi file (nếu là chương trình/script) | "Đi vào" thư mục (`cd`), truy cập file bên trong theo đường dẫn |

**Nguyên lý quan trọng:** xóa được một file phụ thuộc vào quyền `w` trên **thư mục chứa nó**, không phải quyền trên chính file đó — vì xóa file thực chất là xóa entry trong bảng ánh xạ của thư mục (đã học ở [[../06-Filesystem-Hierarchy/README|Module 06]]).

## Ký hiệu Octal (số)

Mỗi bit rwx tương ứng một giá trị nhị phân: `r=4, w=2, x=1`. Cộng lại cho từng nhóm:

| Octal | rwx | Ý nghĩa |
|---|---|---|
| 7 | rwx | Đọc + Ghi + Thực thi |
| 6 | rw- | Đọc + Ghi |
| 5 | r-x | Đọc + Thực thi |
| 4 | r-- | Chỉ đọc |
| 0 | --- | Không quyền gì |

Ví dụ `chmod 754` = owner `rwx` (7), group `r-x` (5), other `r--` (4).

## SUID, SGID, Sticky Bit — ba bit đặc biệt

| Bit | Trên file thực thi | Trên thư mục | Ký hiệu octal | Ký hiệu chữ |
|---|---|---|---|---|
| SUID (Set UID) | Tiến trình chạy với quyền của **owner file**, không phải quyền người thực thi | Không có ý nghĩa | `4000` | `s` thay vị trí `x` của owner |
| SGID (Set GID) | Tiến trình chạy với quyền của **group file** | File mới tạo trong thư mục kế thừa **group của thư mục** thay vì primary group của user tạo | `2000` | `s` thay vị trí `x` của group |
| Sticky Bit | Không có ý nghĩa (lịch sử cũ khác, nay bỏ) | Chỉ **owner của file** (hoặc root) mới được xóa/đổi tên file trong thư mục, dù user khác có quyền `w` trên thư mục | `1000` | `t` thay vị trí `x` của other |

Ví dụ kinh điển của SUID: lệnh `passwd` cần ghi vào `/etc/shadow` (chỉ root ghi được), nhưng user thường phải chạy được lệnh này để đổi mật khẩu của chính mình — `passwd` có SUID, sở hữu bởi root, nên khi user thường chạy, tiến trình tạm thời có quyền root đủ để ghi `/etc/shadow`.

Ví dụ kinh điển của Sticky Bit: thư mục `/tmp` có quyền `1777` (mọi user đều ghi được) nhưng nhờ sticky bit, user A không thể xóa file của user B trong `/tmp` dù cả hai đều có quyền `w` trên thư mục.

## `umask` — quyền mặc định khi tạo file/thư mục mới

`umask` là một mặt nạ (bitmask) **trừ bớt** quyền khỏi giá trị mặc định của hệ thống khi tạo file/thư mục mới — không cộng thêm, chỉ trừ đi.

| Loại | Giá trị mặc định tối đa | Công thức |
|---|---|---|
| File mới | `666` (không bao giờ tự động có `x`, phải `chmod` thủ công) | `666 - umask` |
| Thư mục mới | `777` | `777 - umask` |

Với `umask` mặc định `022`: file mới = `666-022=644` (rw-r--r--), thư mục mới = `777-022=755` (rwxr-xr-x).

## Access Control List (ACL) — khi rwx không đủ linh hoạt

Mô hình owner/group/other chỉ cho phép **một** owner và **một** group có quyền riêng biệt — nếu cần cấp quyền khác nhau cho 3-4 user/nhóm cụ thể trên cùng một file, rwx không làm được. ACL (POSIX ACL) mở rộng khả năng này, cho phép gán quyền cho **nhiều user/group cụ thể** trên cùng một file, độc lập với owner/group chính.

> [!note] Trạng thái ACL hiện tại (07/2026)
> POSIX ACL vẫn là chuẩn ACL production duy nhất được dùng rộng rãi trên ext4/XFS/Btrfs — các filesystem này bật ACL mặc định khi mount. `richacl` (mô hình ACL kiểu NFSv4, được đề xuất thay thế từ 2015) **chưa từng được đưa vào mainline kernel**, chỉ tồn tại dưới dạng patch rời — không nên coi là lựa chọn khả dụng trên hệ thống production tiêu chuẩn.

## Ưu điểm và Nhược điểm: Quyền cơ bản (rwx) vs ACL

| Tiêu chí | rwx (owner/group/other) | ACL |
|---|---|---|
| Độ phức tạp | Đơn giản, dễ hiểu | Phức tạp hơn, cần lệnh riêng (`getfacl`/`setfacl`) |
| Linh hoạt | Chỉ 1 owner + 1 group | Nhiều user/group cụ thể, mỗi entry quyền riêng |
| Hỗ trợ công cụ | Mọi công cụ Unix đều hiểu | Một số công cụ cũ/script không nhận diện ACL, có thể vô tình bỏ qua khi copy/backup |
| Khi nào dùng | Đa số trường hợp thông thường | Thư mục chia sẻ nhiều team, cần quyền chi tiết hơn owner/group cho phép |

## FAQ

**Hỏi: Vì sao `chmod` trên một file có ACL đôi khi làm thay đổi luôn cả các ACL entry đã thiết lập?**
Trả lời: `chmod` khi sửa quyền group của file sẽ ghi đè lên "ACL mask" (giá trị giới hạn quyền tối đa áp dụng cho các ACL entry) — đây là hành vi chuẩn của POSIX ACL, không phải lỗi. Cần kiểm tra lại bằng `getfacl` sau mỗi lần `chmod` trên file có ACL.

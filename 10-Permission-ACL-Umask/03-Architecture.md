---
title: "03 - Architecture"
module: 10
tags: [linux, sysadmin, module-10, architecture, diagram]
---

# 03 — Kiến trúc & Sơ đồ

## Sơ đồ 1: Quy trình kernel kiểm tra quyền truy cập

```
+----------------------------------------------------+
|      Buoc 1: EUID cua tien trinh == 0 (root)?      |
+----------------------------------------------------+
                          | (neu chua khop, kiem tra buoc ke tiep)
                          v
+----------------------------------------------------+
|    Buoc 2: EUID == UID chu so huu file (owner)?    |
+----------------------------------------------------+
                          | (neu chua khop, kiem tra buoc ke tiep)
                          v
+----------------------------------------------------+
|     Buoc 3: EGID / group phu == GID cua file?      |
+----------------------------------------------------+
                          | (neu chua khop, kiem tra buoc ke tiep)
                          v
+----------------------------------------------------+
| Buoc 4: Khong khop o tren -> ap dung quyen "other" |
+----------------------------------------------------+
```

Đọc sơ đồ: kernel kiểm tra **theo đúng thứ tự này và dừng lại ở bước đầu tiên khớp** — đây là nguồn gốc của một hiểu lầm phổ biến: nếu owner của file trùng với user đang thao tác nhưng quyền owner lại **hạn chế hơn** quyền group, user đó vẫn chỉ được áp dụng quyền owner (dừng ở Bước 2), không "rơi xuống" dùng quyền group rộng hơn. root (EUID 0) bỏ qua toàn bộ kiểm tra rwx (trừ một số trường hợp đặc biệt liên quan tới bit thực thi và các cơ chế bảo vệ bổ sung như SELinux/AppArmor sẽ học ở Module 26).

## Sơ đồ 2: Cấu trúc chuỗi permission bit

```
-rwxr-xr--
^ ^  ^  ^ 
+-- Loai file (- = file thuong, d = thu muc, l = symlink)
  +-- Owner - chu so huu (rwx = 7): doc + ghi + thuc thi
     +-- Group - nhom so huu (r-x = 5): doc + thuc thi
        +-- Other - moi user khac (r-- = 4): chi doc
```

Đọc sơ đồ: chuỗi 10 ký tự `ls -l` hiển thị chia thành 4 nhóm — ký tự đầu là loại file/entry, ba nhóm còn lại (mỗi nhóm 3 ký tự) tương ứng owner/group/other theo đúng thứ tự cố định. Đây chính là cách biểu diễn trực quan của bảng octal ở [[02-Theory]] — mỗi nhóm 3 ký tự rwx đổi trực tiếp sang một chữ số octal (0-7).

## Vì sao SUID/SGID/Sticky "ẩn" vào vị trí `x`

Bit đặc biệt không chiếm thêm ký tự riêng trong chuỗi 10 ký tự — chúng **thay thế** ký tự `x` ở đúng vị trí liên quan: `s` (chữ thường) nếu vị trí gốc có quyền thực thi, `S` (chữ hoa) nếu vị trí gốc không có quyền thực thi (báo hiệu cấu hình bất thường — bit đặc biệt vô nghĩa nếu không đi kèm quyền thực thi). Ví dụ `rwsr-xr-x` = SUID bật, owner có quyền thực thi (`s` thường); `rwSr--r--` = SUID bật nhưng owner không có quyền thực thi (`S` hoa, cấu hình vô nghĩa/đáng nghi).

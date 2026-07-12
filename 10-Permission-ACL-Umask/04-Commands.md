---
title: "04 - Commands"
module: 10
tags: [linux, sysadmin, module-10, commands]
---

# 04 — Lệnh: chmod, chown, chgrp, umask, getfacl, setfacl

## `chmod` — đổi quyền

```bash
chmod 755 script.sh              # rwxr-xr-x (dang octal)
chmod u+x script.sh                # them quyen thuc thi cho owner (dang ky hieu)
chmod g-w file.txt                  # bo quyen ghi cua group
chmod o=r file.txt                   # dat quyen other = chi doc (ghi de, khong cong don)
chmod -R 755 /opt/myapp               # de quy vao thu muc con
chmod u+s /usr/bin/mytool               # bat SUID
chmod g+s /shared/team                    # bat SGID tren thu muc
chmod +t /shared/public                     # bat Sticky bit
chmod 4755 /usr/bin/mytool                    # cach khac: dat SUID bang octal (so dau 4)
```

| Ký hiệu | Ý nghĩa |
|---|---|
| `u`/`g`/`o`/`a` | user(owner)/group/other/all |
| `+`/`-`/`=` | thêm / bớt / gán chính xác (ghi đè) |
| Octal có 4 chữ số (vd `4755`) | Chữ số đầu là bit đặc biệt: 4=SUID, 2=SGID, 1=Sticky |

## `chown` / `chgrp` — đổi owner/group

```bash
chown vinh file.txt                # doi owner
chown vinh:developers file.txt        # doi ca owner va group
chown -R vinh:developers /opt/myapp     # de quy
chgrp developers file.txt                # chi doi group
```

> [!note] Ai được phép chown?
> Chỉ **root** mới được đổi owner của file sang user khác (`chown`) — user thường dù là owner cũng không tự "cho" file của mình cho người khác được, để tránh lách quota đĩa (gán file cho user khác nhằm trốn giới hạn dung lượng của chính mình).

## `umask` — xem/đặt mặc định

```bash
umask                    # xem gia tri hien tai (vd 0022)
umask 027                 # dat umask moi cho phien shell hien tai
umask -S                   # xem duoi dang ky hieu (rwx) thay vi octal
```

**Best Practice:** đặt `umask` cố định trong `/etc/profile` (toàn hệ thống) hoặc `~/.bashrc` (riêng user) thay vì dựa vào giá trị mặc định của distro — đảm bảo nhất quán khi làm việc trên nhiều máy khác nhau.

## `getfacl` / `setfacl` — Access Control List

```bash
getfacl file.txt                                    # xem ACL hien tai cua file
setfacl -m u:vinh:rwx file.txt                        # cap quyen rwx cho user cu the "vinh"
setfacl -m g:developers:rx file.txt                     # cap quyen cho group cu the
setfacl -x u:vinh file.txt                               # xoa mot ACL entry
setfacl -b file.txt                                        # xoa toan bo ACL, ve lai rwx thuong
setfacl -Rm d:u:vinh:rwx /shared/team                        # ACL "default" - tu dong ap dung cho file MOI tao trong thu muc
```

**Nguyên lý default ACL (`d:`):** khi đặt default ACL trên một thư mục, mọi file/thư mục con tạo **sau đó** bên trong sẽ tự động thừa hưởng ACL entry này — tương tự SGID nhưng linh hoạt hơn (áp dụng cho user/group cụ thể, không chỉ group của thư mục).

```bash
ls -l file.txt        # neu co ACL, se thay dau '+' o cuoi chuoi quyen: -rw-rwx---+
```

---
title: "04 - Commands"
module: 09
tags: [linux, sysadmin, module-09, commands]
---

# 04 — Lệnh: useradd, usermod, passwd, chage, sudo, su

## `useradd` — tạo user mới

| Tham số | Ý nghĩa |
|---|---|
| `-m` | Tạo thư mục home nếu chưa có |
| `-d dir` | Chỉ định thư mục home tùy chỉnh |
| `-s shell` | Chỉ định shell đăng nhập (ví dụ `/usr/sbin/nologin` cho tài khoản dịch vụ) |
| `-G group1,group2` | Thêm vào các supplementary group |
| `-u UID` | Chỉ định UID tường minh (thay vì tự động cấp) |
| `-c "comment"` | Ghi chú GECOS (thường là tên đầy đủ) |

```bash
useradd -m -s /bin/bash -c "Nguyen Van Vinh" -G sudo vinh
passwd vinh                                    # dat mat khau ban dau
useradd -r -s /usr/sbin/nologin appsvc          # tai khoan dich vu, khong dang nhap duoc
```

**Best Practice:** với tài khoản chạy dịch vụ (web server, database), luôn dùng `-s /usr/sbin/nologin` (hoặc `/bin/false`) để ngăn đăng nhập tương tác — nguyên tắc least privilege.

## `usermod` — sửa thông tin user đã tồn tại

```bash
usermod -aG docker vinh          # THEM vao nhom docker (giu nguyen nhom cu)
usermod -s /bin/zsh vinh          # doi shell dang nhap
usermod -L vinh                    # khoa tai khoan (lock, khong the dang nhap)
usermod -U vinh                    # mo khoa (unlock)
```

> [!warning] Luôn dùng `-aG`, không dùng `-G` riêng lẻ
> `usermod -G docker vinh` (không có `-a`) sẽ **thay thế toàn bộ** danh sách supplementary group hiện tại bằng chỉ `docker` — làm mất mọi nhóm khác user đang thuộc. `-a` (append) mới đúng là thêm vào, giữ nguyên nhóm cũ.

## `userdel` — xóa user

```bash
userdel vinh              # xoa user, GIU LAI thu muc home
userdel -r vinh             # xoa user VA thu muc home
```

## `passwd` / `chage` — quản lý mật khẩu

```bash
passwd vinh                       # dat/doi mat khau cho user
passwd -l vinh                     # khoa mat khau (khac usermod -L o cach thuc hien)
chage -l vinh                       # xem chinh sach het han mat khau hien tai
chage -M 90 vinh                     # mat khau toi da dung 90 ngay
chage -d 0 vinh                       # bat buoc doi mat khau ngay lan dang nhap ke tiep
```

## `groupadd` / `groupdel` / `gpasswd`

```bash
groupadd developers
gpasswd -a vinh developers          # them user vao group (tuong duong usermod -aG)
gpasswd -d vinh developers           # xoa user khoi group
groupdel developers
```

## `sudo` — cấu hình qua `/etc/sudoers`

**Nguyên tắc:** không bao giờ sửa trực tiếp `/etc/sudoers` bằng editor thường — luôn dùng `visudo` (khóa file, kiểm tra cú pháp trước khi lưu, tránh làm hỏng quyền sudo của toàn hệ thống).

```bash
visudo                                  # mo file sudoers an toan
visudo -f /etc/sudoers.d/vinh            # tao file rieng trong sudoers.d (khuyen nghi)
```

Ví dụ nội dung một file trong `/etc/sudoers.d/` giới hạn quyền:
```
# Cho phep vinh chi khoi dong lai dich vu nginx, khong can mat khau
vinh ALL=(root) NOPASSWD: /usr/bin/systemctl restart nginx
```

**Best Practice:** ưu tiên tạo file riêng trong `/etc/sudoers.d/` thay vì sửa trực tiếp `/etc/sudoers` — dễ quản lý theo từng user/team, dễ rollback (chỉ cần xóa một file) mà không ảnh hưởng cấu hình chung.

```bash
su - vinh          # chuyen han sang user vinh (dau '-' = nap moi trung shell nhu dang nhap that)
sudo -l              # xem cac lenh user hien tai duoc phep sudo
sudo -u postgres psql   # chay lenh voi quyen user khac (khong nhat thiet root)
```

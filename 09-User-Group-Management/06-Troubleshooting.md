---
title: "06 - Troubleshooting"
module: 09
tags: [linux, sysadmin, module-09, troubleshooting]
---

# 06 — Troubleshooting

## Sự cố 1: User không đăng nhập được dù mật khẩu đúng

**Chẩn đoán theo thứ tự:**
```bash
getent passwd username           # user co ton tai khong, shell la gi
sudo passwd -S username           # trang thai mat khau: L (locked)? P (usable)? NP (no password)?
sudo chage -l username             # mat khau da het han (expire) chua?
cat /etc/nologin 2>/dev/null       # neu file nay ton tai, CHAN moi dang nhap thuong (tru root)
```

**Nguyên nhân thường gặp:** shell bị đặt thành `/usr/sbin/nologin` (dùng cho tài khoản dịch vụ, không cho đăng nhập tương tác), tài khoản bị `usermod -L` khóa, hoặc mật khẩu đã hết hạn (`chage` expire).

## Sự cố 2: `sudo: user is not in the sudoers file`

**Nguyên nhân gốc:** user chưa được thêm vào nhóm `sudo` (Debian/Ubuntu) hoặc `wheel` (RHEL/Fedora), hoặc chưa có entry riêng trong `sudoers.d`.

**Khắc phục:**
```bash
sudo usermod -aG sudo username        # Debian/Ubuntu
sudo usermod -aG wheel username        # RHEL/Fedora
```

> [!warning] Cần đăng xuất và đăng nhập lại
> Thay đổi group chỉ có hiệu lực cho **phiên đăng nhập mới** — group membership được nạp vào lúc đăng nhập, không tự động cập nhật cho các phiên/tiến trình shell đang chạy sẵn. Đây là lỗi gây nhầm lẫn phổ biến nhất khi mới thêm user vào nhóm `sudo`/`docker`.

## Sự cố 3: Sửa nhầm `/etc/sudoers` làm mất quyền sudo toàn hệ thống

**Nguyên nhân gốc:** sửa trực tiếp bằng `vi /etc/sudoers` (không qua `visudo`), lưu file với cú pháp sai — mọi lệnh `sudo` sau đó đều báo lỗi cú pháp và từ chối chạy, kể cả cho root.

**Phòng ngừa:** luôn dùng `visudo` — nó kiểm tra cú pháp **trước khi ghi đè** file, từ chối lưu nếu phát hiện lỗi, tránh tình huống khóa quyền sudo của chính mình.

**Khắc phục khi đã xảy ra:** cần quyền truy cập trực tiếp vào máy (console vật lý hoặc console của hypervisor — xem lại [[../02-Virtualization-Lab-Setup/README|Module 02]]) để đăng nhập bằng root hoặc dùng single-user mode (liên hệ [[../04-Boot-Process/README|Module 04]]) sửa lại file.

## Sự cố 4: `usermod -G` xóa mất các nhóm cũ của user

**Triệu chứng:** sau khi thêm user vào một nhóm mới, user bị mất quyền truy cập tài nguyên thuộc các nhóm trước đó.

**Nguyên nhân gốc:** dùng `usermod -G newgroup user` (thiếu `-a`) — lệnh này **ghi đè toàn bộ** danh sách supplementary group.

**Khắc phục:** kiểm tra lại nhóm hiện tại bằng `id user` hoặc `groups user`, thêm lại đầy đủ bằng `usermod -aG group1,group2,group3 user` hoặc luôn dùng `-aG` ngay từ đầu.

## Common Mistakes

- Quên `-a` khi dùng `usermod -G`, làm mất nhóm cũ.
- Sửa `/etc/sudoers` bằng editor thường thay vì `visudo`.
- Dùng `userdel` (không `-r`) rồi tưởng đã dọn sạch hoàn toàn, để lại thư mục home rác.
- Tạo tài khoản dịch vụ mà quên đặt shell thành `nologin`, để lại rủi ro đăng nhập tương tác không cần thiết.

---
title: "06 - Troubleshooting"
module: 26
tags: [linux, sysadmin, module-26, troubleshooting]
---

# 06 — Troubleshooting

## Sự cố 1: Ứng dụng lỗi 403/Permission denied dù quyền `rwx` đã đúng

**Chẩn đoán:**
```bash
sudo ausearch -m avc -ts recent               # RHEL-based
sudo cat /var/log/apparmor/denials.log         # Ubuntu/Debian
```

**Nguyên nhân gốc:** DAC (`rwx`) đã cho phép nhưng MAC (SELinux/AppArmor) chặn — đây là lỗi rất dễ bị bỏ sót nếu chỉ kiểm tra `ls -l`.

**Khắc phục:** dùng `audit2allow`/`aa-logprof` tạo policy exception có mục tiêu, **không** set `Permissive`/tắt AppArmor để "cho qua".

## Sự cố 2: Tự khóa mình ngoài server sau khi sửa `sshd_config`

**Nguyên nhân gốc:** cấu hình sai (ví dụ tắt `PasswordAuthentication` nhưng chưa có khóa được cấu hình đúng) rồi restart `sshd` ngay mà không kiểm tra kỹ.

**Khắc phục:** luôn chạy `sudo sshd -t` kiểm tra cú pháp trước, và giữ một phiên SSH khác đang mở song song khi restart — nếu bị khóa ngoài, dùng console truy cập trực tiếp (qua hypervisor/cloud console) để sửa lại.

## Sự cố 3: `fail2ban` không ban IP dù rõ ràng có nhiều lần đăng nhập thất bại

**Chẩn đoán:**
```bash
sudo fail2ban-client status sshd
sudo tail -f /var/log/fail2ban.log
```

**Nguyên nhân gốc:** đường dẫn log trong cấu hình jail không khớp với vị trí log thực tế của distro (ví dụ jail cấu hình đọc `/var/log/auth.log` nhưng distro dùng `journalctl` thay vì file log truyền thống).

**Khắc phục:** kiểm tra `backend` trong jail (`systemd` nếu dùng journald — Module 14) và đường dẫn log tương ứng với distro đang dùng.

## Sự cố 4: IP quản trị hợp lệ bị `fail2ban` ban nhầm

**Nguyên nhân gốc:** đăng nhập sai nhiều lần liên tiếp (gõ nhầm mật khẩu, script tự động thử kết nối lỗi) từ chính IP quản trị.

**Khắc phục:**
```bash
sudo fail2ban-client unban <IP>                   # go ban ngay
```
Thêm IP quản trị vào `ignoreip` trong `jail.local` để tránh bị ban nhầm trong tương lai.

## Common Mistakes

- Set SELinux `Permissive`/tắt AppArmor vĩnh viễn để "cho ứng dụng chạy được" thay vì tạo policy exception đúng mục tiêu.
- Sửa `jail.conf` trực tiếp thay vì `jail.local` (file gốc có thể bị ghi đè khi update gói).
- Restart `sshd` mà không kiểm tra `sshd -t` trước, không giữ session dự phòng.
- Coi đổi cổng SSH là biện pháp bảo mật chính thay vì chỉ là giảm nhiễu log.

---
title: "06 - Troubleshooting"
module: 16
tags: [linux, sysadmin, module-16, troubleshooting]
---

# 06 — Troubleshooting

## Sự cố 1: "Permission denied (publickey)"

**Chẩn đoán theo thứ tự:**
```bash
ssh -v vinh@server        # -v (hoac -vvv) xem chi tiet qua trinh thu cac phuong thuc auth
ls -la ~/.ssh/                # kiem tra file .pub/private co ton tai dung ten khong
```

Trên server, kiểm tra:
```bash
ls -la ~/.ssh/authorized_keys       # public key da duoc them vao chua
stat ~/.ssh                            # quyen thu muc PHAI la 700
stat ~/.ssh/authorized_keys              # quyen file PHAI la 600
```

**Nguyên nhân thường gặp:** quyền thư mục `~/.ssh` hoặc file `authorized_keys` quá lỏng lẻo (SSH daemon **từ chối** dùng key nếu quyền không đúng chuẩn — đây là hành vi bảo mật có chủ đích, không phải bug), hoặc public key chưa thực sự được thêm đúng vào server.

## Sự cố 2: "REMOTE HOST IDENTIFICATION HAS CHANGED"

**Nguyên nhân:** host key server đã đổi — có thể do cài lại server (hợp lệ) hoặc bị tấn công man-in-the-middle (nguy hiểm). Xem giải thích chi tiết ở [[02-Theory]].

**Khắc phục (chỉ sau khi đã xác minh qua kênh khác rằng đây là thay đổi hợp lệ):**
```bash
ssh-keygen -R server_ip_hoac_hostname     # xoa dong host key cu khoi known_hosts
ssh vinh@server                             # ket noi lai, xac nhan host key MOI
```

## Sự cố 3: Kết nối SSH bị treo/timeout giữa chừng

**Chẩn đoán:**
```bash
ssh -v vinh@server 2>&1 | tail -20
```

**Nguyên nhân thường gặp:** firewall chặn port 22 (kiểm tra ở Module 18), NAT/proxy timeout kết nối idle quá lâu, hoặc `sshd` trên server bị treo/quá tải.

**Khắc phục cho vấn đề timeout do idle:** thêm vào `~/.ssh/config` (client) hoặc `sshd_config` (server):
```
ServerAliveInterval 60
ServerAliveCountMax 3
```
Giúp client tự động gửi gói "keep-alive" định kỳ, tránh bị thiết bị trung gian (NAT, firewall) coi kết nối là "chết" và cắt ngang.

## Sự cố 4: `rsync` báo lỗi "Permission denied" trên đích dù đã đăng nhập được bằng SSH

**Nguyên nhân:** `rsync` chạy qua SSH nhưng vẫn cần user đích có quyền `w` trên thư mục đích (nguyên lý permission đã học ở Module 10) — SSH auth thành công không đồng nghĩa có quyền ghi file.

**Khắc phục:** kiểm tra `ls -ld` thư mục đích, cấp quyền phù hợp hoặc dùng `sudo` nếu cần (`rsync -e "ssh" --rsync-path="sudo rsync" ...`).

## Common Mistakes

- Đặt quyền `authorized_keys`/`~/.ssh` quá lỏng (ví dụ `chmod 777`), khiến SSH từ chối dùng key vì lý do bảo mật.
- Restart `sshd` mà không `sshd -t` kiểm tra cú pháp trước, tự khóa mình ra khỏi server chỉ truy cập qua SSH.
- Xóa dòng host key trong `known_hosts` ngay khi thấy cảnh báo mà không xác minh nguyên nhân trước.
- Copy private key (`id_ed25519` không đuôi `.pub`) thay vì public key khi triển khai lên server.

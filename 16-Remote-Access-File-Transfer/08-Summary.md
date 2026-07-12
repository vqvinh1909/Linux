---
title: "08 - Summary"
module: 16
tags: [linux, sysadmin, module-16, summary]
---

# 08 — Tóm tắt

Module này giải thích SSH — công cụ dùng nhiều nhất của sysadmin: mã hóa bất đối xứng thiết lập kênh an toàn (host key xác minh server, trao đổi khóa tạo session key đối xứng), sau đó xác thực người dùng bằng public key (private key không bao giờ rời máy client). Ed25519 là loại khóa khuyến nghị hiện nay thay RSA. SCP protocol gốc đã bị deprecate từ OpenSSH 9.0, `scp` hiện dùng SFTP bên dưới; `rsync` vượt trội cho đồng bộ lặp lại nhờ chỉ truyền phần thay đổi. Port forwarding tận dụng kênh SSH đã mã hóa để truy cập gián tiếp dịch vụ nội bộ.

**Điểm cần nhớ:**
- Không bao giờ bỏ qua cảnh báo host key thay đổi mà không xác minh qua kênh khác.
- `~/.ssh` phải 700, `authorized_keys` phải 600 — SSH từ chối key nếu quyền lỏng lẻo.
- `rsync` chỉ truyền phần thay đổi — nhanh hơn nhiều `scp` khi đồng bộ lặp lại.
- Luôn `sshd -t` trước khi restart `sshd`.

**Tiếp theo:** [[../17-DNS-Name-Resolution/README|Module 17 — DNS & Name Resolution]] giải thích cách `ssh web01` (dùng tên thay vì IP) thực sự được phân giải thành địa chỉ IP.

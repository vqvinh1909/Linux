---
title: "01 - Introduction"
module: 16
tags: [linux, sysadmin, module-16, introduction]
---

# 01 — Giới thiệu

## Giới thiệu

SSH là công cụ sysadmin dùng nhiều nhất trong công việc hàng ngày — mọi lệnh, mọi lab trong giáo trình này đều giả định bạn đã SSH vào một VM. Module này giải thích cơ chế bên dưới lớp vỏ quen thuộc đó: vì sao SSH an toàn hơn Telnet, vì sao đăng nhập bằng key an toàn hơn mật khẩu, và cách truyền file/tạo đường hầm (tunnel) qua kết nối SSH đã có sẵn.

## Mục tiêu học tập

Xem [[README]]. Tóm tắt: SSH protocol, SSH key, SCP/SFTP/rsync, port forwarding.

## Kiến thức nền cần có trước

- Đã hoàn thành [[../15-Networking-Fundamentals/README|Module 15]]: hiểu TCP, port.
- Đã dùng SSH cơ bản để truy cập VM từ [[../02-Virtualization-Lab-Setup/README|Module 02]] trở đi (`vagrant ssh`).

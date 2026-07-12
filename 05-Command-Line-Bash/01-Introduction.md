---
title: "01 - Introduction"
module: 05
tags: [linux, sysadmin, module-05, introduction]
---

# 01 — Giới thiệu

## Giới thiệu

Xuyên suốt 4 module trước, bạn đã gõ hàng chục lệnh (`uname`, `cat`, `lsmod`, `sysctl`, `vagrant`, `dd`, `systemctl`...) mà chưa từng dừng lại hỏi: điều gì thực sự xảy ra khi bạn gõ một lệnh và nhấn Enter? Vì sao gõ `ls` chạy ngay được, nhưng gõ tên một script tự viết đôi khi báo "command not found"? Vì sao `>` và `>>` cho kết quả hoàn toàn khác nhau chỉ vì thêm một ký tự?

Module này lấp đầy nền tảng đó — đây là kiến thức bạn sẽ dùng lại **trong mọi module tiếp theo**, đặc biệt khi viết script tự động hóa ở Module 22.

## Mục tiêu học tập

Xem danh sách đầy đủ ở [[README]]. Tóm tắt: hiểu shell là gì, biến môi trường/PATH, builtin vs external, redirection, pipe, và tùy chỉnh được `.bashrc`.

## Kiến thức nền cần có trước

- Đã hoàn thành [[../04-Boot-Process/README|Module 04]]: hiểu init/PID 1 là tiến trình gốc, giúp liên hệ shell là một tiến trình con được tạo ra như thế nào.
- Đã có VM Linux hoạt động để thực hành (từ Module 02–03).

> [!tip] Đây là module "công cụ nền" quan trọng nhất Part I
> Không giống Module 00–04 (kiến thức nền lý thuyết), Module 05 là kỹ năng **dùng hàng ngày, mọi lúc**. Dành thời gian luyện tay thực sự ở Lab, không chỉ đọc lý thuyết.

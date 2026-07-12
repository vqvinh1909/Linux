---
title: "08 - Summary"
module: 25
tags: [linux, sysadmin, module-25, summary]
---

# 08 — Tổng kết

## Điểm chính

- `strace` theo dõi system call qua cơ chế `ptrace`, cho biết chính xác một tiến trình đang "cố" làm gì và kết quả từ kernel là gì — không sửa đổi hành vi chương trình.
- `-T` đo thời gian mỗi syscall (phát hiện điểm treo), `-e trace=network` lọc riêng syscall mạng.
- `tcpdump` cho góc nhìn khách quan trên dây mạng, độc lập với những gì ứng dụng "nghĩ" nó đã làm.
- `ECONNREFUSED` (gói tin đến, bị từ chối) và `ETIMEDOUT` (gói tin không có phản hồi) đòi hỏi hướng điều tra khác nhau hoàn toàn — liên hệ trực tiếp với `REJECT`/`DROP` trong firewall (Module 18).
- Bộ ba `ss` + `strace` + `tcpdump` loại bỏ hoàn toàn việc đoán mò khi chẩn đoán lỗi kết nối mạng.
- Root Cause Analysis đòi hỏi đi đến nguyên nhân gốc, không dừng lại ở "restart để hết lỗi".

## Liên hệ tiếp theo

Module 26 khép lại Part III với **Security Hardening** — SELinux/AppArmor, Fail2ban, và SSH hardening. Nhiều kỹ thuật chẩn đoán vừa học (`strace`, `tcpdump`) cũng chính là công cụ điều tra khi nghi ngờ hệ thống bị xâm nhập.

> [!info] Điều hướng
> Xem tiếp: [[../26-Security-Hardening/README|Module 26 — Security Hardening]]

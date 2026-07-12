---
title: "01 - Introduction"
module: 26
tags: [linux, sysadmin, module-26, introduction]
---

# 01 — Giới thiệu

Từ Module 09-10, hệ thống quyền Unix truyền thống (owner/group/other, rwx) đã được học kỹ — đây là **DAC** (Discretionary Access Control): chủ sở hữu file toàn quyền quyết định ai được truy cập. Vấn đề của DAC: nếu một tiến trình (ví dụ web server) bị khai thác lỗ hổng, kẻ tấn công có được **toàn bộ quyền của tiến trình đó** — nếu tiến trình chạy với quyền root hoặc quyền ghi rộng, thiệt hại có thể lan ra toàn hệ thống.

## Vì sao cần thêm một lớp phòng thủ nữa

Security Hardening không phải là một tính năng đơn lẻ mà là **tư duy phòng thủ nhiều lớp** (defense-in-depth): mỗi lớp (MAC, firewall, SSH hardening, chống brute-force, vá lỗi định kỳ) độc lập giảm thiểu rủi ro, không lớp nào là "đủ" một mình. Module này tổng hợp các kỹ thuật hardening quan trọng nhất cho server Linux production, khép lại Part III trước khi bước vào các mô hình triển khai doanh nghiệp ở Part IV.

## Mục tiêu học tập

- Hiểu MAC (Mandatory Access Control) và vì sao nó bổ sung cho DAC truyền thống.
- Cấu hình SELinux/AppArmor, `fail2ban`, và SSH hardening đúng cách.
- Áp dụng tư duy defense-in-depth khi thiết kế bảo mật hệ thống.

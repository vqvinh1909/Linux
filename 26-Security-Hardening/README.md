---
title: "Module 26 - Security Hardening"
tags: [linux, sysadmin, module-26, security, selinux, apparmor, fail2ban, ssh]
module: 26
part: "III - Advanced"
difficulty: Advanced
status: draft
created: 2026-07-12
prerequisites: ["[[../25-Advanced-Troubleshooting-Diagnostics/README|Module 25]]"]
next: "[[../27-Enterprise-Deployment-Patterns/README|Module 27]]"
---

# Module 26 — Security Hardening

> [!info] Vị trí trong giáo trình
> Part III — Advanced, **module cuối cùng** của Part III. Tổng hợp mọi kiến thức đã học (user/permission — Module 09-10, firewall — Module 18, SSH — Module 16, troubleshooting — Module 25) thành một chiến lược phòng thủ nhiều lớp (defense-in-depth) cho server production.

## Mục lục

- [[01-Introduction|01 - Giới thiệu]]
- [[02-Theory|02 - Lý thuyết]]
- [[03-Architecture|03 - Kiến trúc & Sơ đồ]]
- [[04-Commands|04 - Lệnh]]
- [[05-Labs|05 - Labs]]
- [[06-Troubleshooting|06 - Troubleshooting]]
- [[07-Interview|07 - Câu hỏi phỏng vấn]]
- [[08-Summary|08 - Tổng kết]]

## Học xong module này, bạn có thể

- Giải thích Mandatory Access Control (MAC) và phân biệt với DAC (Discretionary Access Control) truyền thống của Unix.
- So sánh SELinux và AppArmor, biết khi nào dùng công cụ nào.
- Cấu hình `fail2ban` để chống brute-force, hiểu vai trò của jail `recidive`.
- Áp dụng SSH hardening: khóa Ed25519, tắt password auth, tắt root login, giới hạn theo IP.
- Áp dụng tư duy defense-in-depth: không có lớp phòng thủ nào là "đủ" một mình.

> [!note] Self-Review — Kiểm tra độ chính xác (2026-07-12)
> Đã WebSearch xác nhận: cả SELinux và AppArmor đều là MAC, giới hạn hành vi của tiến trình ngay cả khi bị chiếm quyền — SELinux chi tiết hơn nhưng phức tạp hơn, AppArmor đơn giản hơn nhưng kém chi tiết hơn; nên dùng công cụ mặc định của distro (RHEL/Rocky/Alma dùng SELinux, Ubuntu/Debian dùng AppArmor) thay vì chuyển đổi tùy tiện. Ed25519 là loại khóa SSH mặc định khuyến nghị năm 2026 (RSA-4096 chỉ là phương án tương thích ngược). Thứ tự ưu tiên hardening: khóa truy cập (SSH key-only, tắt root login) → giảm bề mặt tấn công (firewall default-deny) → vá lỗi (automatic security updates) → các lớp bổ sung (fail2ban, MAC, audit log).

## Điều hướng

- Quay lại: [[../25-Advanced-Troubleshooting-Diagnostics/README|Module 25 — Advanced Troubleshooting & Diagnostics]]
- Tiếp theo: [[../27-Enterprise-Deployment-Patterns/README|Module 27 — Enterprise Deployment Patterns]]

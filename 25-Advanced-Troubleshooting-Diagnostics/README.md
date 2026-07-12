---
title: "Module 25 - Advanced Troubleshooting & Diagnostics"
tags: [linux, sysadmin, module-25, troubleshooting, strace, tcpdump, rca]
module: 25
part: "III - Advanced"
difficulty: Advanced
status: draft
created: 2026-07-12
prerequisites: ["[[../24-Performance-Monitoring-Tuning/README|Module 24]]"]
next: "[[../26-Security-Hardening/README|Module 26]]"
---

# Module 25 — Advanced Troubleshooting & Diagnostics

> [!info] Vị trí trong giáo trình
> Part III — Advanced, module cuối cùng trước Security Hardening. Module 24 trả lời "tài nguyên nào đang nghẽn"; module này đi sâu hơn — "vì sao một tiến trình cụ thể treo/lỗi/từ chối khởi động", ở cấp độ system call và network packet.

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

- Dùng `strace` để theo dõi system call của một tiến trình, xác định nó đang "kẹt" ở đâu.
- Dùng `tcpdump` để bắt và phân tích gói tin mạng, xác nhận traffic thực sự đi ra/vào đúng như mong đợi.
- Kết hợp `strace`/`tcpdump`/`ss` để chẩn đoán lỗi kết nối mạng ở tầng ứng dụng lẫn tầng hệ điều hành.
- Áp dụng phương pháp Root Cause Analysis (RCA) có hệ thống thay vì chỉ xử lý triệu chứng bề mặt.

> [!note] Self-Review — Kiểm tra độ chính xác (2026-07-12)
> Đã WebSearch xác nhận: `strace` theo dõi system call, `ltrace` theo dõi library call — cả hai vẫn là công cụ chẩn đoán tiêu chuẩn năm 2026. Best practice hiện tại: dùng `strace -e trace=network` để lọc riêng system call liên quan mạng (giảm nhiễu), dùng `-T` để đo thời gian mỗi system call (phát hiện `connect()`/`accept4()` bị treo lâu = dấu hiệu timeout/routing lỗi). Kết hợp `strace` + `ss -tlnp` (xem đang bind gì) + `tcpdump` (xem thực tế đi trên dây) là bộ ba chẩn đoán mạng đầy đủ.

## Điều hướng

- Quay lại: [[../24-Performance-Monitoring-Tuning/README|Module 24 — Performance Monitoring & Tuning]]
- Tiếp theo: [[../26-Security-Hardening/README|Module 26 — Security Hardening]]

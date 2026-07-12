---
title: "08 - Summary"
module: 26
tags: [linux, sysadmin, module-26, summary]
---

# 08 — Tổng kết

## Điểm chính

- MAC (SELinux/AppArmor) bổ sung một lớp kiểm tra sau DAC, giới hạn hành vi tiến trình theo policy cố định — ngăn được thiệt hại lan rộng ngay cả khi tiến trình bị chiếm quyền hoặc chạy bằng root.
- Không bao giờ tắt/set Permissive MAC vĩnh viễn để "cho qua" lỗi — dùng `audit2allow`/`aa-logprof` tạo exception có mục tiêu.
- `fail2ban` giám sát log và tự động ra lệnh firewall chặn IP brute-force; jail `recidive` leo thang ban dài hạn cho kẻ tái phạm.
- Thứ tự ưu tiên SSH hardening: xác thực khóa (Ed25519) + tắt root login trước, firewall giới hạn IP tiếp theo, vá lỗi tự động, rồi mới đến các lớp bổ sung (fail2ban, đổi cổng).
- Defense-in-depth: không lớp phòng thủ nào là đủ một mình, kết hợp nhiều lớp độc lập để giảm xác suất bị xâm nhập hoàn toàn.

## Liên hệ tiếp theo

Module 26 khép lại **Part III — Advanced**. Module 27 mở đầu **Part IV — Enterprise** với **Enterprise Deployment Patterns** — golden image, runbook, phân tách vai trò (role separation), áp dụng mọi kiến thức từ Module 00 đến 26 vào quy trình triển khai hạ tầng chuẩn doanh nghiệp.

> [!info] Điều hướng
> Xem tiếp: [[../27-Enterprise-Deployment-Patterns/README|Module 27 — Enterprise Deployment Patterns]]

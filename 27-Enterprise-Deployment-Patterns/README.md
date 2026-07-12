---
title: "Module 27 - Enterprise Deployment Patterns"
tags: [linux, sysadmin, module-27, enterprise, golden-image, runbook, rbac]
module: 27
part: "IV - Enterprise"
difficulty: Enterprise
status: draft
created: 2026-07-12
prerequisites: ["[[../26-Security-Hardening/README|Module 26]]"]
next: "[[../28-Enterprise-Capstone-Project/README|Module 28]]"
---

# Module 27 — Enterprise Deployment Patterns

> [!info] Vị trí trong giáo trình
> Part IV — Enterprise. Module đầu tiên của Part IV, chuyển từ "kỹ năng vận hành từng server đơn lẻ" (Part I-III) sang "mô hình triển khai và quản lý hạ tầng ở quy mô doanh nghiệp" — golden image, runbook, phân tách vai trò (role separation).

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

- Giải thích khái niệm Golden Image và Immutable Infrastructure, so sánh với mô hình Mutable truyền thống.
- Hiểu quy trình xây dựng golden image bằng Packer + Ansible (mô hình phổ biến năm 2026).
- Viết runbook chuẩn cho một quy trình vận hành (ví dụ: xử lý sự cố, triển khai bản vá).
- Áp dụng nguyên tắc phân tách vai trò (role separation) và Least Privilege ở quy mô tổ chức.

> [!note] Self-Review — Kiểm tra độ chính xác (2026-07-12)
> Đã WebSearch xác nhận: mô hình xây dựng golden image phổ biến nhất năm 2026 là **Packer + Ansible** — Packer điều khiển việc dựng máy ảo tạm thời (builder instance), Ansible chạy playbook cấu hình lên đó qua SSH, Packer đóng gói thành image. Điểm mấu chốt: **cùng một Ansible role/playbook** được dùng để build golden image lẫn cấu hình các máy chủ mutable — một nguồn sự thật duy nhất (single source of truth), hai kênh triển khai. Các tổ chức trưởng thành năm 2026 thường dùng **mô hình hybrid**: immutable cho workload stateless (web server), mutable cho workload cần trạng thái phức tạp hơn.

## Điều hướng

- Quay lại: [[../26-Security-Hardening/README|Module 26 — Security Hardening]]
- Tiếp theo: [[../28-Enterprise-Capstone-Project/README|Module 28 — Enterprise Capstone Project]]

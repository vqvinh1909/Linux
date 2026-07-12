---
title: "08 - Summary"
module: 27
tags: [linux, sysadmin, module-27, summary]
---

# 08 — Tổng kết

## Điểm chính

- Golden Image loại bỏ configuration drift bằng cách đảm bảo mọi server khởi tạo từ cùng một "khuôn" đã kiểm thử sẵn.
- Quy trình phổ biến 2026: Packer dựng builder instance tạm thời, Ansible cấu hình qua playbook, Packer đóng gói thành image — dùng chung playbook với server mutable để tránh trôi dạt.
- Immutable Infrastructure phù hợp workload stateless (rollback đơn giản = deploy lại image cũ); Mutable phù hợp workload có trạng thái phức tạp — mô hình hybrid là xu hướng thực tế.
- Runbook chuẩn hóa quy trình vận hành, cần được kiểm thử định kỳ như backup restore-test (Module 23).
- Role Separation là Least Privilege (Module 26) áp dụng ở quy mô tổ chức — mỗi vai trò chỉ có quyền đúng phạm vi công việc.

## Liên hệ tiếp theo

Module 28 — module cuối cùng của giáo trình — là **Enterprise Capstone Project**: tích hợp toàn bộ kiến thức từ Module 00 đến 27 vào một kịch bản hoàn chỉnh, kết hợp 3 VM `web01`/`db01`/`backup01` thành một hệ thống Web-DB-Backup doanh nghiệp đầy đủ.

> [!info] Điều hướng
> Xem tiếp: [[../28-Enterprise-Capstone-Project/README|Module 28 — Enterprise Capstone Project]]

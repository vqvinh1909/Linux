---
title: "01 - Introduction"
module: 27
tags: [linux, sysadmin, module-27, introduction]
---

# 01 — Giới thiệu

Từ Module 02, các VM lab (`web01`, `db01`, `backup01`) được cài đặt và cấu hình **thủ công**, từng bước một. Cách làm này chấp nhận được cho môi trường học tập với 3 máy, nhưng hoàn toàn không khả thi ở quy mô doanh nghiệp — hàng chục, hàng trăm server cần được triển khai **nhất quán**, **có thể lặp lại**, và **có thể kiểm toán** (audit) được.

## Vấn đề của "cấu hình thủ công từng máy"

Khi mỗi server được cấu hình thủ công riêng lẻ, theo thời gian chúng "trôi dạt" (configuration drift) khỏi nhau — server A có gói phần mềm phiên bản khác server B dù lẽ ra phải giống hệt, không ai nhớ chính xác các bước đã làm trên từng máy. Đây là nguồn gốc của rất nhiều sự cố production khó chẩn đoán ("tại sao chỉ server này bị lỗi mà server kia thì không").

## Golden Image và Runbook giải quyết vấn đề gì

**Golden Image** đảm bảo mọi server khởi tạo từ cùng một "khuôn" đã được kiểm thử kỹ, loại bỏ configuration drift ngay từ đầu. **Runbook** chuẩn hóa quy trình vận hành (không chỉ triển khai, mà cả xử lý sự cố, bảo trì định kỳ) thành tài liệu có thể theo dõi từng bước, giảm phụ thuộc vào trí nhớ hay kinh nghiệm cá nhân của một người cụ thể trong đội.

## Mục tiêu học tập

- Hiểu Golden Image và Immutable Infrastructure, so sánh với Mutable Infrastructure.
- Nắm được quy trình Packer + Ansible xây dựng golden image.
- Viết được runbook chuẩn cho một quy trình vận hành cụ thể.
- Áp dụng phân tách vai trò (role separation) đúng nguyên tắc Least Privilege (Module 26).

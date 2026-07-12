---
title: "01 - Introduction"
module: 28
tags: [linux, sysadmin, module-28, introduction]
---

# 01 — Giới thiệu

27 module trước đã trang bị từng kỹ năng riêng lẻ: từ dòng lệnh cơ bản (Module 05) đến bảo mật nâng cao (Module 26) và mô hình triển khai doanh nghiệp (Module 27). Nhưng công việc sysadmin thực tế không bao giờ tách rời từng kỹ năng — một ngày làm việc bình thường đòi hỏi kết hợp đồng thời quản trị user, giám sát hiệu năng, đọc log, xử lý firewall, và ứng phó sự cố, tất cả trên **nhiều máy cùng lúc**.

## Capstone Project là gì và vì sao cần thiết

Capstone Project là bài tập tổng hợp cuối khóa, không dạy kiến thức mới mà kiểm tra khả năng **tích hợp** kiến thức đã học vào một hệ thống hoàn chỉnh. Đây là bước chuyển tiếp quan trọng nhất: khoảng cách giữa "biết từng lệnh riêng lẻ" và "vận hành được một hạ tầng thực tế" chỉ có thể lấp đầy bằng việc thực hành trên một hệ thống tích hợp, không phải học thêm lý thuyết.

## Kịch bản tổng thể

Ba VM đã dùng xuyên suốt giáo trình (`web01`, `db01`, `backup01` — thiết lập từ Module 02) giờ được kết hợp thành một hệ thống doanh nghiệp nhỏ hoàn chỉnh:

- **`web01`**: Nginx (web server), firewall giới hạn đúng cổng cần thiết, SSH hardening đầy đủ.
- **`db01`**: dữ liệu lưu trữ qua LVM (Module 20), backup định kỳ gửi sang `backup01`.
- **`backup01`**: nhận rsync từ 2 VM còn lại, đóng vai trò log tập trung (rsyslog server — Module 14).

## Mục tiêu học tập

- Tích hợp toàn bộ kiến thức Part I-III vào một hệ thống nhiều máy hoàn chỉnh.
- Thực hành đúng quy trình vận hành doanh nghiệp: từ triển khai đến giám sát, backup, và ứng phó sự cố.
- Tự đánh giá năng lực thực chiến qua bài troubleshooting không có hướng dẫn từng bước.

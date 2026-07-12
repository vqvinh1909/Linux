---
title: "Module 28 - Enterprise Capstone Project"
tags: [linux, sysadmin, module-28, capstone, enterprise]
module: 28
part: "IV - Enterprise"
difficulty: Enterprise
status: draft
created: 2026-07-12
prerequisites: ["[[../27-Enterprise-Deployment-Patterns/README|Module 27]]", "Toan bo Module 00-27"]
next: null
---

# Module 28 — Enterprise Capstone Project

> [!info] Vị trí trong giáo trình
> Part IV — Enterprise, **module cuối cùng** của toàn bộ giáo trình Linux System Administrator. Không giới thiệu kiến thức mới — tích hợp **toàn bộ** Module 00-27 vào một hệ thống 3 máy hoàn chỉnh, mô phỏng đúng một hạ tầng doanh nghiệp nhỏ thực tế.

## Mục lục

- [[01-Introduction|01 - Giới thiệu]]
- [[02-Theory|02 - Kiến trúc tổng thể hệ thống]]
- [[03-Architecture|03 - Sơ đồ hệ thống]]
- [[04-Commands|04 - Tổng hợp lệnh triển khai]]
- [[05-Labs|05 - Dự án Capstone (nhiều giai đoạn)]]
- [[06-Troubleshooting|06 - Mô phỏng sự cố thực tế]]
- [[07-Interview|07 - Câu hỏi phỏng vấn tình huống]]
- [[08-Summary|08 - Tổng kết toàn khóa]]

## Học xong module này, bạn có thể

- Triển khai một hệ thống 3 tầng (Web/DB/Backup) hoàn chỉnh, tích hợp mọi kỹ năng đã học.
- Áp dụng quản trị user tập trung, giám sát hiệu năng, log tập trung trên nhiều máy cùng lúc.
- Thiết kế chính sách firewall giữa các VM theo nguyên tắc least privilege.
- Thực hiện kịch bản backup/restore có kiểm thử thực tế.
- Tự chẩn đoán và xử lý một sự cố mô phỏng mà không có hướng dẫn từng bước — bài kiểm tra năng lực thực chiến cuối cùng.

> [!note] Self-Review — Kiểm tra độ chính xác (2026-07-12)
> Module này tổng hợp lại nội dung đã được kiểm chứng qua WebSearch ở từng module riêng lẻ (Module 00-27) — không giới thiệu công nghệ/số liệu mới, chỉ tích hợp. Đã đối chiếu với Master TOC (`00-Master-TOC.md`, dòng 368-377) để đảm bảo đủ các thành phần bắt buộc: quản trị user tập trung, giám sát hiệu năng, log tập trung, chính sách firewall giữa các VM, kịch bản backup/restore có kiểm thử, checklist hardening bảo mật, và bài troubleshooting mô phỏng sự cố thực tế.

## Điều hướng

- Quay lại: [[../27-Enterprise-Deployment-Patterns/README|Module 27 — Enterprise Deployment Patterns]]
- Đây là module cuối cùng của giáo trình Linux System Administrator.

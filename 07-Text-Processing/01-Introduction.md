---
title: "01 - Introduction"
module: 07
tags: [linux, sysadmin, module-07, introduction]
---

# 01 — Giới thiệu

## Giới thiệu

Một sysadmin dành phần lớn thời gian không phải gõ lệnh cấu hình, mà **đọc log**: hàng chục nghìn dòng log Nginx để tìm request lỗi 500, log `auth.log` để tìm ai vừa SSH vào lúc 3 giờ sáng, hoặc output của `ps` để lọc ra tiến trình ngốn RAM. Làm việc này bằng mắt là bất khả thi ở quy mô thật. Module này trang bị bộ công cụ xử lý văn bản dòng lệnh — `grep`, `sed`, `awk` và các lệnh phụ trợ — biến hàng triệu dòng log thành vài dòng kết quả có ý nghĩa.

## Mục tiêu học tập

Xem [[README]]. Tóm tắt: regex, `grep/sed/awk/cut/sort/uniq/tr/xargs`, phân tích log thực tế.

## Kiến thức nền cần có trước

- Đã hoàn thành [[../06-Filesystem-Hierarchy/README|Module 06]]: biết thao tác file cơ bản.
- Đã hiểu pipe (`|`) và redirection từ [[../05-Command-Line-Bash/README|Module 05]] — nền tảng để nối các lệnh trong module này thành pipeline.

---
title: "01 - Introduction"
module: 25
tags: [linux, sysadmin, module-25, introduction]
---

# 01 — Giới thiệu

Module 24 giải quyết câu hỏi "tài nguyên nào đang nghẽn" (CPU/RAM/Disk/Network) ở mức hệ thống. Nhưng nhiều sự cố thực tế không nằm ở mức tài nguyên tổng thể mà ở mức **một tiến trình cụ thể** — ứng dụng treo mà không rõ lý do, service từ chối khởi động, kết nối mạng bị timeout dù mọi cấu hình firewall/DNS đều "đúng" trên giấy tờ. Đây là lúc cần công cụ đào sâu hơn: theo dõi từng system call, từng gói tin mạng thực tế đi qua dây.

## Vì sao đây là kỹ năng "advanced"

Đọc output `strace`/`tcpdump` đòi hỏi hiểu biết nền tảng về cách chương trình tương tác với kernel (system call), cách TCP/IP hoạt động (Module 15) — đây là lý do module này nằm cuối Part III, sau khi đã có đầy đủ kiến thức nền về networking, process, và performance.

## Mục tiêu học tập

- Dùng `strace` để xem chính xác một tiến trình đang gọi system call nào, bị treo ở đâu.
- Dùng `tcpdump` để xác nhận traffic mạng thực tế, phân biệt lỗi ứng dụng và lỗi mạng.
- Áp dụng quy trình Root Cause Analysis (RCA) có hệ thống.

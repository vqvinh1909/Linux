---
title: "01 - Introduction"
module: 23
tags: [linux, sysadmin, module-23, introduction]
---

# 01 — Giới thiệu

Module 21 đã nhấn mạnh: RAID không phải là backup — nó chỉ bảo vệ khỏi lỗi phần cứng, không bảo vệ khỏi lỗi con người, bug ứng dụng, hay ransomware (dữ liệu bị mã hóa/xóa sẽ được RAID nhân bản y hệt lên mọi ổ). Backup là lớp bảo vệ **độc lập**, được thiết kế để phục hồi dữ liệu về một thời điểm trong quá khứ, tách biệt hoàn toàn khỏi hệ thống đang chạy.

## "Có backup" khác với "có thể khôi phục"

Đây là sai lầm phổ biến nhất trong thực tế: nhiều tổ chức chạy backup hàng đêm trong nhiều năm, nhưng chưa từng thử restore — đến khi sự cố thật xảy ra mới phát hiện file backup bị hỏng, thiếu quyền, sai định dạng, hoặc không đủ thông tin để khôi phục đúng trạng thái. Một backup **chưa được kiểm thử restore** không nên được coi là backup đáng tin cậy.

## Mục tiêu học tập

- Hiểu và áp dụng đúng quy tắc 3-2-1 (và 3-2-1-1-0).
- Phân biệt được các chiến lược backup (Full/Incremental/Differential) và biết chọn chiến lược nào cho tình huống nào.
- Thực hành backup và **restore** bằng các công cụ chuẩn của Linux.
- Xây dựng thói quen kiểm thử restore định kỳ như một phần bắt buộc của quy trình backup.

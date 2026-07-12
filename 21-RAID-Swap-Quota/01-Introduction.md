---
title: "01 - Introduction"
module: 21
tags: [linux, sysadmin, module-21, introduction]
---

# 01 — Giới thiệu

Module 20 giải quyết bài toán "làm sao mở rộng dung lượng linh hoạt" bằng LVM. Nhưng LVM **không** giải quyết một vấn đề khác: nếu một ổ đĩa vật lý trong VG bị hỏng, dữ liệu trên đó vẫn mất — LVM chỉ là lớp quản lý logic, không tự thân có khả năng chịu lỗi phần cứng. Đây chính là lý do RAID tồn tại: bảo vệ dữ liệu (và/hoặc tăng hiệu năng) bằng cách kết hợp nhiều ổ đĩa vật lý theo các mẫu hình (pattern) khác nhau.

Song song đó, hai chủ đề tưởng như không liên quan — **swap** (bộ nhớ ảo) và **quota** (giới hạn dung lượng) — cũng thuộc nhóm kiến thức quản trị lưu trữ/tài nguyên nâng cao mà mọi sysadmin production phải nắm: swap quyết định server có "sống sót" khi RAM cạn hay bị OOM Killer giết tiến trình, còn quota ngăn một user/group chiếm hết dung lượng chung trên hệ thống multi-user (ví dụ file server doanh nghiệp).

## Vì sao gộp 3 chủ đề này vào một module?

Cả ba đều là các cơ chế **quản lý tài nguyên ở tầng hệ điều hành** nằm ngay dưới hoặc song song với filesystem — khác với Module 19-20 vốn tập trung vào "làm sao lưu trữ dữ liệu", module này tập trung vào "làm sao bảo vệ và giới hạn việc sử dụng tài nguyên đó".

## Mục tiêu học tập

- Hiểu nguyên lý các cấp RAID phổ biến và biết chọn cấp nào cho tình huống nào.
- Thực hành tạo, giám sát, khôi phục RAID bằng `mdadm`.
- Hiểu cơ chế swap, cấu hình swap file/partition, điều chỉnh `swappiness`.
- Thiết lập quota theo user/group trên cả ext4 và XFS.

---
title: "01 - Introduction"
module: 24
tags: [linux, sysadmin, module-24, introduction]
---

# 01 — Giới thiệu

"Server chậm" là một trong những báo cáo sự cố mơ hồ nhất mà sysadmin nhận được — nó có thể do CPU quá tải, RAM cạn kiệt dẫn đến swap (Module 21), đĩa I/O nghẽn, mạng chậm, hoặc đơn giản là một tiến trình cụ thể có bug. Nếu không có phương pháp chẩn đoán có hệ thống, sysadmin dễ rơi vào tình trạng "đoán mò" — thử restart dịch vụ, thử tăng RAM, mà không thực sự biết nguyên nhân gốc.

## Vì sao cần một quy trình chẩn đoán chuẩn

Mỗi công cụ (`top`, `vmstat`, `iostat`, `sar`, `lsof`) cho một góc nhìn khác nhau vào hệ thống. Kỹ năng thực sự không nằm ở việc nhớ cú pháp từng lệnh, mà ở việc biết **đọc đúng chỉ số nào trước, trong tình huống nào** — đây là tư duy phân biệt sysadmin có kinh nghiệm với người mới chỉ biết gõ lệnh.

## Mục tiêu học tập

- Nắm vững ý nghĩa các chỉ số hiệu năng cốt lõi: load average, CPU %us/%sy/%id/%wa, memory buffer/cache, disk %util.
- Áp dụng quy trình chẩn đoán từ tổng quan (`vmstat`) đến chi tiết (`iostat`, `lsof`).
- Biết công cụ nào phù hợp cho sự cố đang xảy ra (real-time) và sự cố đã xảy ra qua đêm (`sar` lịch sử).

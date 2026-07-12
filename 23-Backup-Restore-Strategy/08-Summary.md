---
title: "08 - Summary"
module: 23
tags: [linux, sysadmin, module-23, summary]
---

# 08 — Tổng kết

## Điểm chính

- Quy tắc 3-2-1-1-0: 3 bản sao, 2 loại phương tiện, 1 bản off-site, 1 bản immutable, 0 lỗi sau kiểm thử restore — mở rộng từ 3-2-1 truyền thống để chống lại ransomware hiện đại.
- Full/Incremental/Differential đánh đổi giữa dung lượng, thời gian backup, và độ phức tạp/rủi ro khi restore.
- `rsync --link-dest` kết hợp ưu điểm của Full (restore đơn giản) và Incremental (tiết kiệm dung lượng) qua cơ chế hard link.
- `dd` là công cụ mạnh nhưng nguy hiểm — luôn xác nhận device trước khi chạy.
- RAID không phải backup — chỉ backup độc lập, off-site, immutable mới bảo vệ được khỏi lỗi con người và ransomware.
- Kiểm thử restore định kỳ là bước quan trọng nhất và thường bị bỏ qua nhất trong quy trình backup.

## Liên hệ tiếp theo

Module 24 chuyển sang **Performance Monitoring & Tuning** — sau khi đã đảm bảo dữ liệu an toàn (backup), bước tiếp theo là đảm bảo hệ thống vận hành hiệu quả: dùng `top`, `vmstat`, `iostat`, `sar`, `lsof` để chẩn đoán và tối ưu hiệu năng CPU, RAM, I/O.

> [!info] Điều hướng
> Xem tiếp: [[../24-Performance-Monitoring-Tuning/README|Module 24 — Performance Monitoring & Tuning]]

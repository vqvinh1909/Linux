---
title: "Module 24 - Performance Monitoring & Tuning"
tags: [linux, sysadmin, module-24, performance, monitoring, tuning]
module: 24
part: "III - Advanced"
difficulty: Advanced
status: draft
created: 2026-07-12
prerequisites: ["[[../23-Backup-Restore-Strategy/README|Module 23]]"]
next: "[[../25-Advanced-Troubleshooting-Diagnostics/README|Module 25]]"
---

# Module 24 — Performance Monitoring & Tuning

> [!info] Vị trí trong giáo trình
> Part III — Advanced. Sau khi đảm bảo dữ liệu an toàn (Module 23), module này trang bị kỹ năng chẩn đoán và tối ưu hiệu năng hệ thống — trả lời câu hỏi "hệ thống đang chậm, nghẽn ở đâu: CPU, RAM, Disk I/O, hay Network?"

## Mục lục

- [[01-Introduction|01 - Giới thiệu]]
- [[02-Theory|02 - Lý thuyết]]
- [[03-Architecture|03 - Kiến trúc & Sơ đồ]]
- [[04-Commands|04 - Lệnh]]
- [[05-Labs|05 - Labs]]
- [[06-Troubleshooting|06 - Troubleshooting]]
- [[07-Interview|07 - Câu hỏi phỏng vấn]]
- [[08-Summary|08 - Tổng kết]]

## Học xong module này, bạn có thể

- Đọc hiểu output của `top`/`htop`, `vmstat`, `iostat`, `sar`, `lsof` để xác định tài nguyên nào đang là điểm nghẽn.
- Phân biệt load average cao do CPU-bound và do I/O-bound.
- Giải thích ý nghĩa `%iowait`, `%steal`, buffer/cache trong `free -h`.
- Áp dụng quy trình chẩn đoán hiệu năng có hệ thống thay vì đoán mò.
- Cài đặt và dùng `sar` (gói `sysstat`) để thu thập dữ liệu lịch sử, phục vụ điều tra sự cố đã xảy ra qua đêm.

> [!note] Self-Review — Kiểm tra độ chính xác (2026-07-12)
> Đã WebSearch xác nhận: `vmstat`, `iostat`, `sar`, `lsof` vẫn là bộ công cụ chẩn đoán chuẩn năm 2026; quy trình khuyến nghị phổ biến là kiểm tra `%iowait` qua `vmstat` trước, đào sâu bằng `iostat` nếu nghi ngờ disk, dùng `iotop` để tìm tiến trình cụ thể, kiểm tra CPU qua `htop`/`top` nếu disk/memory bình thường. `htop` vẫn là công cụ tương tác phổ biến nhất cho kiểm tra nhanh hàng ngày; `btop` là lựa chọn hiện đại hơn với giao diện trực quan hơn.

## Điều hướng

- Quay lại: [[../23-Backup-Restore-Strategy/README|Module 23 — Backup & Restore Strategy]]
- Tiếp theo: [[../25-Advanced-Troubleshooting-Diagnostics/README|Module 25 — Advanced Troubleshooting & Diagnostics]]

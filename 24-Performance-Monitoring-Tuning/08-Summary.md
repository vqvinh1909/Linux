---
title: "08 - Summary"
module: 24
tags: [linux, sysadmin, module-24, summary]
---

# 08 — Tổng kết

## Điểm chính

- Load average đo số tiến trình chạy + chờ I/O, không phải % CPU — phải kết hợp `wa` (iowait) để phân biệt CPU-bound và I/O-bound.
- `buff/cache` trong `free -h` không phải RAM lãng phí; luôn nhìn cột `available` để đánh giá RAM còn trống thực sự.
- Quy trình chẩn đoán chuẩn: tổng quan (`vmstat`) → đào sâu theo chỉ số bất thường (`iostat`/`free`/`top`) → xác định tiến trình cụ thể (`iotop`/`ps`/`lsof`).
- `sar` (gói `sysstat`) là công cụ duy nhất cho phép điều tra sự cố hiệu năng đã xảy ra trong quá khứ — phải được bật từ trước, không thể "bật sau khi sự cố xảy ra".
- `lsof` giúp xác định chính xác tiến trình đang giữ file/port, tránh phải dùng các biện pháp thô bạo như `umount -f`.

## Liên hệ tiếp theo

Module 25 mở rộng sang **Advanced Troubleshooting & Diagnostics** — khi vấn đề không chỉ là "hiệu năng chậm" mà là lỗi phức tạp cần công cụ sâu hơn (`strace`, `tcpdump`) và phương pháp phân tích nguyên nhân gốc (Root Cause Analysis) có hệ thống.

> [!info] Điều hướng
> Xem tiếp: [[../25-Advanced-Troubleshooting-Diagnostics/README|Module 25 — Advanced Troubleshooting & Diagnostics]]

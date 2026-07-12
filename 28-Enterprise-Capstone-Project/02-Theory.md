---
title: "02 - Theory"
module: 28
tags: [linux, sysadmin, module-28, theory]
---

# 02 — Kiến trúc tổng thể hệ thống

## Bảng phân vai trò 3 VM

| VM | Vai trò chính | Module liên quan trực tiếp |
|---|---|---|
| `web01` | Web server (Nginx), điểm tiếp xúc trực tiếp với traffic bên ngoài | 12 (package), 18 (firewall), 16 (SSH), 26 (hardening) |
| `db01` | Lưu trữ dữ liệu, có yêu cầu toàn vẹn dữ liệu cao nhất | 19-21 (storage/LVM/RAID), 23 (backup nguồn) |
| `backup01` | Đích lưu trữ backup + log tập trung | 14 (rsyslog server), 23 (backup đích), 21 (RAID cho độ tin cậy lưu trữ) |

## Các thành phần bắt buộc tích hợp (theo Master TOC)

1. **Quản trị user tập trung** — nhất quán UID/GID và chính sách mật khẩu giữa 3 VM (Module 09), tránh tình trạng mỗi máy có user riêng biệt không đồng bộ.
2. **Giám sát hiệu năng** — `sar`/`vmstat`/`iostat` (Module 24) chạy trên cả 3 VM, dữ liệu lịch sử sẵn sàng cho điều tra sự cố.
3. **Log tập trung** — mọi VM gửi log về `backup01` qua rsyslog (Module 14), giúp điều tra sự cố không cần SSH vào từng máy riêng lẻ.
4. **Chính sách firewall giữa các VM** — không phải "mở hết cho tiện", mà đúng nguyên tắc least privilege: `web01` chỉ mở 22/80/443 ra ngoài, kết nối tới `db01` chỉ từ đúng cổng database và chỉ từ IP của `web01`.
5. **Kịch bản backup/restore có kiểm thử** — không chỉ chạy backup, mà định kỳ restore-test (Module 23) xác nhận dữ liệu dùng được.
6. **Checklist hardening bảo mật** — SSH key-only, MAC enforcing, `fail2ban` (Module 26) áp dụng nhất quán trên cả 3 VM.
7. **Bài troubleshooting mô phỏng** — một dịch vụ ngừng hoạt động, người học tự chẩn đoán bằng quy trình đã học ở Module 24-25, không có đáp án dẫn dắt sẵn.

## Nguyên tắc thiết kế firewall giữa các VM (least privilege ở mức network)

| Từ | Đến | Cổng | Lý do |
|---|---|---|---|
| Internet | `web01` | 80, 443 | Traffic web công khai |
| Quản trị viên | `web01`, `db01`, `backup01` | 22 (giới hạn IP quản trị) | SSH quản trị |
| `web01` | `db01` | 5432 (hoặc port DB tương ứng) | Ứng dụng web truy vấn database |
| `web01`, `db01` | `backup01` | 22 (rsync qua SSH), 514/6514 (rsyslog) | Đồng bộ backup, gửi log |
| `db01` | `web01` | KHÔNG mở | Database không cần chủ động kết nối ngược lại web server |

> [!warning] Sai lầm phổ biến: mở toàn bộ traffic nội bộ giữa các VM "cho dễ"
> Nhiều người mới thiết lập rule `ACCEPT ALL` giữa các VM trong cùng mạng nội bộ vì "dù sao cũng là mạng của mình". Đây là vi phạm trực tiếp nguyên tắc Least Privilege (Module 26) — nếu `web01` bị xâm nhập (điểm tiếp xúc rủi ro cao nhất vì đối mặt Internet), traffic không giới hạn sẽ cho phép kẻ tấn công di chuyển ngang (lateral movement) tự do sang `db01` và `backup01`.

## Vòng đời điều tra sự cố tích hợp (áp dụng Module 24-25)

Khi một dịch vụ trong hệ thống 3 VM gặp sự cố, quy trình điều tra không còn giới hạn trong 1 máy — cần xác định **VM nào**, **tầng nào** (network/OS/application) là nguồn gốc, trước khi áp dụng công cụ chẩn đoán chi tiết (Module 24-25) đúng chỗ.

## FAQ

**Vì sao "log tập trung" lại quan trọng đến mức được liệt kê là thành phần bắt buộc của capstone?**
Vì trong hệ thống nhiều máy, sự cố ở `web01` có thể có nguyên nhân gốc nằm ở `db01` (ví dụ database chậm khiến web timeout) — nếu log của mỗi máy chỉ nằm riêng trên máy đó, việc đối chiếu thời gian giữa các log để tìm mối liên hệ nhân quả rất khó khăn. Log tập trung (Module 14) cho phép xem toàn bộ dòng thời gian sự kiện của cả hệ thống ở một nơi duy nhất.

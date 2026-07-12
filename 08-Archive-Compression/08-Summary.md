---
title: "08 - Summary"
module: 08
tags: [linux, sysadmin, module-08, summary]
---

# 08 — Tóm tắt

Module này tách bạch hai khái niệm hay bị gộp chung: **archiving** (đóng gói nhiều file thành một, giữ nguyên cấu trúc/metadata — việc `tar` tự làm) và **compression** (giảm dung lượng — do gzip/bzip2/xz/zstd đảm nhiệm). Bốn thuật toán nén có đánh đổi khác nhau giữa tốc độ và tỉ lệ nén: gzip nhanh và tương thích rộng, xz nén tốt nhất nhưng chậm nhất, zstd là lựa chọn cân bằng hiện đại được khuyến nghị cho phần lớn workload. `.zip` khác biệt ở chỗ nén từng file riêng lẻ thay vì cả archive như một khối, đánh đổi lấy khả năng trích xuất một file mà không cần giải nén toàn bộ.

**Điểm cần nhớ:**
- `tar -cf` chỉ đóng gói, không nén — cần thêm `-z`/`-J`/`--zstd` mới thực sự giảm dung lượng.
- Chọn thuật toán: gzip (tương thích, nhanh), xz (nén tối đa), zstd (cân bằng, khuyến nghị mặc định 2026), zip (khi cần tương thích Windows).
- Luôn `tar -tvf` kiểm tra nội dung archive trước khi giải nén vào production.
- Kiểm tra dung lượng cần thiết trước khi giải nén archive lớn.

**Tiếp theo:** [[../09-User-Group-Management/README|Module 09 — User & Group Management]] chuyển sang quản lý người dùng — nền tảng cho việc phân quyền truy cập vào chính các file/backup vừa học cách đóng gói ở module này.

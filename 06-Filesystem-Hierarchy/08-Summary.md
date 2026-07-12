---
title: "08 - Summary"
module: 06
tags: [linux, sysadmin, module-06, summary]
---

# 08 — Tóm tắt

Module này xây nền tảng để hiểu **file thực sự là gì** trên Linux: tên file chỉ là một entry trong bảng ánh xạ của thư mục, còn danh tính thật của file nằm ở **inode** — nơi lưu toàn bộ metadata và con trỏ tới data block chứa dữ liệu. Từ nền tảng đó, hard link (nhiều tên cùng một inode) và soft link (file riêng chứa đường dẫn) không còn là hai lệnh cần học thuộc, mà là hệ quả tự nhiên của cơ chế inode. FHS quy định vị trí chuẩn cho từng loại dữ liệu (`/etc` cho config, `/var` cho dữ liệu biến đổi, `/opt` cho ứng dụng bổ sung...), giúp mọi distro tuân thủ có cấu trúc dự đoán được. Bộ lệnh `ls/cp/mv/rm/find/stat/ln` là công cụ thao tác hàng ngày dựa trên đúng các nguyên lý này.

**Điểm cần nhớ:**
- Tên file ≠ file. Inode mới là định danh thật.
- Hard link chia sẻ inode; soft link là file riêng chứa đường dẫn.
- `mv` cùng filesystem chỉ đổi entry (tức thời); khác filesystem phải copy+xóa.
- "Hết chỗ ghi dù còn dung lượng" thường là hết inode, kiểm tra bằng `df -i`.
- `rm -rf` không có Thùng rác — luôn kiểm tra kỹ trước khi chạy.

**Tiếp theo:** [[../07-Text-Processing/README|Module 07 — Text Processing Tools]] sẽ dùng chính các file này làm đầu vào cho `grep`, `sed`, `awk` để xử lý log và dữ liệu văn bản — kỹ năng cốt lõi của một sysadmin khi debug sự cố thực tế.

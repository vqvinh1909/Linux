---
title: "08 - Summary"
module: 07
tags: [linux, sysadmin, module-07, summary]
---

# 08 — Tóm tắt

Module này biến hàng triệu dòng log thành thông tin có ích thông qua ba công cụ cốt lõi: **regex** (ngôn ngữ mô tả mẫu dùng chung cho cả ba lệnh), **`grep`** (lọc dòng khớp pattern), **`sed`** (thay thế theo chu trình pattern space, xử lý từng dòng nên tốn ít RAM dù file lớn), và **`awk`** (xử lý dữ liệu theo field, có biến/điều kiện/tính toán). Ghép các lệnh này cùng `cut/sort/uniq/tr/xargs` qua pipe tạo thành pipeline xử lý văn bản mạnh mẽ — kỹ năng dùng hàng ngày khi phân tích log, debug sự cố, hoặc chuẩn bị dữ liệu cho script tự động hóa.

**Điểm cần nhớ:**
- BRE (mặc định `grep`/`sed`) và ERE (`-E`) khác nhau ở việc `+ ? | ( ) {}` có cần escape hay không.
- `sed` xử lý từng dòng qua pattern space, không nạp cả file vào RAM.
- `awk` tách field tự động (`FS`), phù hợp dữ liệu dạng bảng; `grep`/`sed` phù hợp lọc/thay thế theo mẫu tự do.
- Luôn `sort` trước `uniq -c`.
- Luôn backup (`sed -i.bak` hoặc `cp` thủ công) trước khi sửa file cấu hình production.

**Tiếp theo:** [[../08-Archive-Compression/README|Module 08 — Archive & Compression]] sẽ học cách đóng gói và nén dữ liệu (`tar`, `gzip`, `xz`) — thường dùng để lưu trữ chính các log file đã lọc/xử lý ở module này.

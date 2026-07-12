---
title: "08 - Summary"
module: 22
tags: [linux, sysadmin, module-22, summary]
---

# 08 — Tổng kết

## Điểm chính

- `set -euo pipefail` là baseline an toàn bắt buộc cho mọi script production: dừng khi lỗi, báo lỗi biến chưa khai báo, phát hiện lỗi trong pipeline.
- `trap` đảm bảo cleanup luôn chạy dù script kết thúc bình thường, lỗi, hay bị ngắt — điều `set -e` không tự làm được.
- Luôn quote biến (`"$var"`) để tránh word-splitting/glob-expansion — nguồn lỗi phổ biến nhất trong Bash.
- `[[ ]]` an toàn hơn `[ ]`; `getopts` là chuẩn để parse tham số dòng lệnh.
- Script automation phải **idempotent** — chạy lại nhiều lần không gây lỗi hay tác dụng phụ tích lũy.
- `shellcheck` là công cụ bắt buộc để phát hiện lỗi quoting/word-splitting/biến chưa khai báo trước khi đưa script vào production.
- Bash phù hợp cho glue script và thao tác hệ thống trực tiếp; Python phù hợp hơn cho logic phức tạp và xử lý dữ liệu có cấu trúc.

## Liên hệ tiếp theo

Module 23 áp dụng trực tiếp kỹ năng scripting vừa học vào **Backup & Restore Strategy** — viết script backup tự động theo chiến lược 3-2-1, kiểm thử restore định kỳ, một trong những trách nhiệm quan trọng nhất của sysadmin.

> [!info] Điều hướng
> Xem tiếp: [[../23-Backup-Restore-Strategy/README|Module 23 — Backup & Restore Strategy]]

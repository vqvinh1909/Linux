---
title: "Module 22 - Shell Scripting & Bash Automation"
tags: [linux, sysadmin, module-22, bash, scripting, automation]
module: 22
part: "III - Advanced"
difficulty: Advanced
status: draft
created: 2026-07-12
prerequisites: ["[[../21-RAID-Swap-Quota/README|Module 21]]"]
next: "[[../23-Backup-Restore-Strategy/README|Module 23]]"
---

# Module 22 — Shell Scripting & Bash Automation

> [!info] Vị trí trong giáo trình
> Part III — Advanced. Đây là module bản lề: mọi kiến thức từ Module 06 đến 21 (text processing, user management, permission, process, package, systemd, networking, storage, RAID/LVM...) giờ được **tự động hóa** thành script — kỹ năng phân biệt rõ ràng giữa "biết dùng lệnh Linux" và "làm sysadmin/DevOps thực sự".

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

- Viết script Bash có cấu trúc rõ ràng: shebang, biến, điều kiện, vòng lặp, hàm.
- Áp dụng các thực hành an toàn bắt buộc: `set -euo pipefail`, quoting biến, kiểm tra input.
- Xử lý tham số dòng lệnh (`$1`, `$@`, `getopts`), exit code, và `trap` để dọn dẹp khi script kết thúc (kể cả khi lỗi).
- Viết script tự động hóa các tác vụ sysadmin thực tế: backup, kiểm tra dịch vụ, dọn log, báo cáo dung lượng.
- Dùng `shellcheck` để kiểm tra chất lượng script trước khi đưa vào production.

> [!note] Self-Review — Kiểm tra độ chính xác (2026-07-12)
> Đã WebSearch xác nhận: `shellcheck` vẫn là công cụ lint tiêu chuẩn cho Bash năm 2026, khuyến nghị dùng cùng `shfmt` (định dạng) và `bats` (test) cho script quan trọng. `set -euo pipefail` là baseline an toàn phổ biến: `-e` dừng khi lệnh lỗi, `-u` báo lỗi biến chưa khai báo, `-o pipefail` khiến pipeline thất bại nếu bất kỳ lệnh nào trong đó thất bại (mặc định Bash chỉ lấy exit code của lệnh cuối). `trap` dùng để chạy cleanup code dù script thoát bình thường hay do lỗi — `set -e` không tự làm việc này.

## Điều hướng

- Quay lại: [[../21-RAID-Swap-Quota/README|Module 21 — RAID, Swap, Quota]]
- Tiếp theo: [[../23-Backup-Restore-Strategy/README|Module 23 — Backup & Restore Strategy]]

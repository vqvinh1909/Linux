---
title: "Module 23 - Backup & Restore Strategy"
tags: [linux, sysadmin, module-23, backup, restore, disaster-recovery]
module: 23
part: "III - Advanced"
difficulty: Advanced
status: draft
created: 2026-07-12
prerequisites: ["[[../22-Shell-Scripting-Automation/README|Module 22]]"]
next: "[[../24-Performance-Monitoring-Tuning/README|Module 24]]"
---

# Module 23 — Backup & Restore Strategy

> [!info] Vị trí trong giáo trình
> Part III — Advanced. Áp dụng kỹ năng scripting (Module 22) vào một trong những trách nhiệm quan trọng nhất của sysadmin: đảm bảo dữ liệu có thể **khôi phục được** khi sự cố xảy ra — dù là lỗi phần cứng, lỗi con người, hay ransomware.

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

- Giải thích quy tắc 3-2-1 và phiên bản mở rộng 3-2-1-1-0, áp dụng đúng ngữ cảnh doanh nghiệp.
- Phân biệt Full, Incremental, Differential backup — đánh đổi giữa dung lượng lưu trữ và thời gian restore.
- Thực hiện backup bằng `rsync`, `tar`, `dd`, hiểu khi nào dùng công cụ nào.
- Viết script backup tự động, idempotent, có kiểm tra lỗi (áp dụng Module 22).
- Hiểu vì sao **kiểm thử restore định kỳ** quan trọng hơn cả việc tạo backup.

> [!note] Self-Review — Kiểm tra độ chính xác (2026-07-12)
> Đã WebSearch xác nhận: quy tắc 3-2-1 (3 bản sao, 2 loại phương tiện lưu trữ khác nhau, 1 bản off-site) vẫn là nền tảng năm 2026, nhưng bối cảnh ransomware khiến nhiều tổ chức mở rộng thành **3-2-1-1-0**: thêm 1 bản **immutable/air-gapped** (không thể sửa/xóa kể cả bởi attacker có quyền admin) và **0 lỗi** sau khi kiểm thử restore xác nhận. `rsync` vẫn là công cụ backup phổ biến nhất trên Linux từ 1996 đến nay; `restic`/`borgbackup` là lựa chọn hiện đại có mã hóa và dedup tích hợp sẵn.

## Điều hướng

- Quay lại: [[../22-Shell-Scripting-Automation/README|Module 22 — Shell Scripting & Bash Automation]]
- Tiếp theo: [[../24-Performance-Monitoring-Tuning/README|Module 24 — Performance Monitoring & Tuning]]

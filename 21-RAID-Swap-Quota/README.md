---
title: "Module 21 - RAID, Swap, Quota"
tags: [linux, sysadmin, module-21, raid, swap, quota]
module: 21
part: "III - Advanced"
difficulty: Advanced
status: draft
created: 2026-07-12
prerequisites: ["[[../20-LVM/README|Module 20]]"]
next: "[[../22-Shell-Scripting-Automation/README|Module 22]]"
---

# Module 21 — RAID, Swap, Quota

> [!info] Vị trí trong giáo trình
> Part III — Advanced. Tiếp nối Module 20 (LVM), module này bổ sung 3 mảnh ghép còn thiếu trong quản lý lưu trữ nâng cao: **RAID** (dự phòng/hiệu năng ở tầng vật lý), **Swap** (quản lý bộ nhớ ảo khi RAM cạn), và **Quota** (giới hạn dung lượng theo user/group). Cả ba đều là kiến thức bắt buộc trong môi trường production doanh nghiệp.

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

- Giải thích nguyên lý hoạt động của RAID 0/1/5/6/10 và đánh đổi giữa hiệu năng, dung lượng khả dụng, khả năng chịu lỗi.
- Tạo, giám sát, và khôi phục software RAID bằng `mdadm`.
- Giải thích vai trò của swap trong quản lý bộ nhớ ảo Linux, phân biệt swap partition và swap file.
- Cấu hình và điều chỉnh `swappiness` phù hợp với loại workload (database server vs desktop).
- Thiết lập disk quota theo user/group trên ext4 và XFS, hiểu vì sao cơ chế 2 filesystem này khác nhau.

> [!note] Self-Review — Kiểm tra độ chính xác (2026-07-12)
> Đã WebSearch xác nhận: `mdadm` hỗ trợ RAID 0/1/4/5/6/10; resize online chỉ hỗ trợ RAID 1/4/5/6 (RAID 0 và 10 không resize được vì không có cơ chế tái phân bổ stripe). `vm.swappiness` mặc định là 60 trên hầu hết distro hiện tại. XFS dùng `pquota`/`gquota`/`uquota` qua `xfs_quota` (không dùng `quotacheck`/`edquota` truyền thống); ext4 dùng cơ chế quota cổ điển qua gói `quota` (`quotacheck`, `edquota`, `repquota`).

## Điều hướng

- Quay lại: [[../20-LVM/README|Module 20 — LVM]]
- Tiếp theo: [[../22-Shell-Scripting-Automation/README|Module 22 — Shell Scripting & Bash Automation]]

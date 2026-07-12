---
title: "08 - Summary"
module: 21
tags: [linux, sysadmin, module-21, summary]
---

# 08 — Tổng kết

## Điểm chính

- RAID bảo vệ dữ liệu khỏi lỗi **phần cứng** (ổ đĩa hỏng) bằng cách kết hợp nhiều ổ theo các mẫu striping/mirroring/parity khác nhau — RAID 1 và RAID 10 ưu tiên hiệu năng và rebuild nhanh, RAID 5/6 ưu tiên tiết kiệm dung lượng nhưng rebuild chậm và rủi ro hơn với ổ dung lượng lớn.
- RAID **không phải backup** — không bảo vệ khỏi lỗi con người hay lỗi logic ứng dụng.
- Swap là van an toàn cho bộ nhớ ảo, tránh OOM Killer khi RAM cạn; `vm.swappiness` (mặc định 60) điều chỉnh mức độ tích cực dùng swap, nên giảm cho database server.
- Swap file linh hoạt hơn swap partition trên hạ tầng hiện đại (VM/cloud).
- Quota giới hạn dung lượng theo user/group (và theo thư mục với XFS project quota) — ext4 và XFS dùng cơ chế và công cụ hoàn toàn khác nhau (`quotacheck`/`edquota` vs `xfs_quota`).
- Kiến trúc lưu trữ doanh nghiệp phổ biến: RAID (chịu lỗi vật lý) → LVM (linh hoạt logic) → filesystem + quota (giới hạn sử dụng).

## Liên hệ tiếp theo

Module 22 chuyển hướng sang **Shell Scripting & Bash Automation** — công cụ để tự động hóa mọi thao tác đã học từ Module 06 đến 21 (từ quản lý user, permission, đến RAID/LVM/quota), biến các quy trình thủ công thành script lặp lại được, nền tảng thiết yếu cho công việc sysadmin thực tế và DevOps.

> [!info] Điều hướng
> Xem tiếp: [[../22-Shell-Scripting-Automation/README|Module 22 — Shell Scripting & Bash Automation]]

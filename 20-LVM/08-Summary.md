---
title: "08 - Summary"
module: 20
tags: [linux, sysadmin, module-20, summary]
---

# 08 — Tổng kết

## Điểm chính

- LVM thêm một lớp trừu tượng giữa ổ đĩa vật lý và filesystem: **PV → VG → LV**, giải quyết đúng giới hạn "kích thước cố định" của partitioning truyền thống (Module 19).
- VG gộp nhiều PV (có thể từ nhiều ổ đĩa vật lý khác nhau) thành một pool dung lượng logic duy nhất; LV cắt ra từ pool đó không quan tâm dữ liệu vật lý nằm ở đâu.
- Mở rộng LV **online, không downtime** là tính năng giá trị nhất trong môi trường doanh nghiệp — nhưng luôn cần 2 bước: `lvextend` (mở rộng LV) rồi `resize2fs`/`xfs_growfs` (báo filesystem).
- Thu nhỏ LV rủi ro cao hơn hẳn, đòi hỏi đúng thứ tự ngược lại (thu nhỏ filesystem trước, `lvreduce` sau), và XFS **không hỗ trợ shrink**.
- Snapshot dùng cơ chế copy-on-write: tạo gần như tức thời, nhưng chi phí thực sự phát sinh dần theo mỗi lần ghi đè trên LV gốc; vùng CoW đầy sẽ làm snapshot "invalid".
- Thin provisioning cho phép over-provisioning dung lượng nhưng tiềm ẩn rủi ro cạn dung lượng vật lý thật nếu không giám sát chặt.
- So với ZFS/Btrfs, LVM classic đơn giản và ổn định hơn nhưng thiếu các tính năng tích hợp sâu như checksum tự động và tự phục hồi dữ liệu lỗi.

## Liên hệ tiếp theo

Module 21 sẽ mở rộng sang **RAID, Swap, và Quota** — RAID giải quyết bài toán dự phòng/hiệu năng ở tầng vật lý (có thể kết hợp cùng LVM), swap quản lý bộ nhớ ảo, và quota giới hạn dung lượng theo user/group — hoàn thiện bức tranh quản lý lưu trữ nâng cao trước khi bước vào Shell Scripting (Module 22).

> [!info] Điều hướng
> Xem tiếp: [[../21-RAID-Swap-Quota/README|Module 21 — RAID, Swap, Quota]]

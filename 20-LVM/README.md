---
title: "Module 20 — LVM (Logical Volume Management)"
tags: [linux, sysadmin, module-20, advanced, lvm, pv, vg, lv]
module: 20
part: "III - Advanced"
difficulty: Advanced
status: draft
created: 2026-07-12
prerequisites: ["[[../19-Storage-Fundamentals/README|Module 19]]"]
next: "[[../21-RAID-Swap-Quota/README|Module 21]]"
---

# Module 20 — LVM (Logical Volume Management)

> [!info] Vị trí trong giáo trình
> Part III — Advanced · Module 20/28 · Tiên quyết: [[../19-Storage-Fundamentals/README|Module 19 — Storage Fundamentals]]

## Mục lục module

| File | Nội dung |
|---|---|
| [[01-Introduction]] | Giới thiệu, mục tiêu học tập |
| [[02-Theory]] | PV/VG/LV, extent, resize online, snapshot, thin provisioning |
| [[03-Architecture]] | Sơ đồ phân lớp PV→VG→LV, cơ chế snapshot copy-on-write |
| [[04-Commands]] | `pvcreate`/`vgcreate`/`lvcreate`, `lvextend`+`resize2fs`/`xfs_growfs`, snapshot |
| [[05-Labs]] | Tạo VG từ nhiều PV, mở rộng LV đang dùng, tạo và khôi phục từ snapshot |
| [[06-Troubleshooting]] | VG không đủ dung lượng mở rộng, snapshot đầy, LV không nhận resize |
| [[07-Interview]] | Câu hỏi phỏng vấn LVM |
| [[08-Summary]] | Tóm tắt, cầu nối sang Module 21 |

## Learning Objectives (tổng)

1. Giải thích 3 lớp trừu tượng của LVM: Physical Volume, Volume Group, Logical Volume.
2. Tạo VG từ nhiều PV (gộp dung lượng nhiều ổ đĩa vật lý thành một pool logic).
3. Mở rộng (extend) một Logical Volume đang sử dụng mà không cần unmount/downtime.
4. Tạo và khôi phục snapshot, hiểu cơ chế copy-on-write bên dưới.
5. So sánh LVM với các giải pháp thay thế hiện đại (ZFS, Btrfs) để biết khi nào LVM vẫn là lựa chọn phù hợp.

## Self-Review (quy tắc tự kiểm tra)

> [!note] Đánh giá nội bộ
> - **Accuracy:** đã WebSearch xác nhận LVM classic vẫn là mặc định phổ biến cho root filesystem trên RHEL-family installer, nhưng ZFS (đặc biệt từ OpenZFS 2.3, 2025) đang cạnh tranh mạnh cho các use case cần snapshot/thin-provisioning hiệu năng cao ở quy mô lớn — module trình bày LVM classic đúng vai trò của nó (đơn giản, ổn định, đủ dùng cho đa số server) thay vì coi là công nghệ duy nhất, có ghi chú so sánh với ZFS/Btrfs.
> - **Completeness:** đủ bảng so sánh Ưu/Nhược điểm LVM vs ZFS/Btrfs.
> - **Enterprise:** Lab mở rộng LV đang dùng (online, không downtime) mô phỏng đúng thao tác sysadmin thực hiện khi server production cần thêm dung lượng gấp.
> - **ASCII Diagram:** 2 sơ đồ (phân lớp PV→VG→LV, cơ chế snapshot copy-on-write) đã đo bằng script trước khi đưa vào [[03-Architecture]].

## Cấu trúc thư mục

```
20-LVM/
├── README.md ... 08-Summary.md
├── images/ labs/ scripts/
```

---
title: "06 - Troubleshooting"
module: 20
tags: [linux, sysadmin, module-20, troubleshooting]
---

# 06 — Troubleshooting

## Sự cố 1: `lvextend` báo "Insufficient free extents"

**Chẩn đoán:**
```bash
sudo vgs      # xem cot "VFree" - dung luong con trong cua VG
```

**Nguyên nhân gốc:** VG đã hết dung lượng trống — mọi PE đã được cấp phát cho các LV khác.

**Khắc phục:** thêm PV mới vào VG (`vgextend`) trước khi `lvextend`, hoặc thu hẹp một LV khác đang thừa dung lượng (nếu filesystem đó hỗ trợ shrink).

## Sự cố 2: Mở rộng LV xong nhưng `df -h` không thấy tăng

**Nguyên nhân gốc:** quên bước 2 — `lvextend` chỉ mở rộng logical volume, chưa báo cho filesystem biết.

**Khắc phục:**
```bash
sudo resize2fs /dev/vg_data/lv_web       # ext4
sudo xfs_growfs /mnt/mountpoint             # XFS - luu y dung MOUNT POINT
```

## Sự cố 3: Snapshot bị "invalid", không dùng để khôi phục được

**Triệu chứng:** `lvs` hiển thị snapshot với trạng thái bất thường, `lvconvert --merge` báo lỗi.

**Nguyên nhân gốc:** vùng CoW của snapshot đã **đầy** — LV gốc thay đổi quá nhiều dữ liệu (vượt quá dung lượng snapshot đã cấp phát) trong thời gian snapshot tồn tại.

**Phòng ngừa:** cấp phát snapshot đủ lớn dựa trên tốc độ thay đổi dữ liệu thực tế và thời gian dự kiến giữ snapshot; giám sát `% Snap Used` thường xuyên; xóa snapshot ngay khi không còn cần thiết (không giữ "phòng khi cần" quá lâu).

## Sự cố 4: `lvreduce` làm mất dữ liệu

**Nguyên nhân gốc:** chạy `lvreduce` **trước** khi thu nhỏ filesystem — phần dữ liệu nằm trong vùng vừa bị cắt bỏ khỏi LV bị mất vĩnh viễn, không có cách khôi phục (trừ khi có backup).

**Phòng ngừa:** luôn theo đúng thứ tự `umount` → `fsck` → `resize2fs` (thu nhỏ filesystem) → `lvreduce` (thu nhỏ LV); luôn có backup trước khi thực hiện thao tác thu nhỏ trên dữ liệu quan trọng, bất kể đã làm đúng thứ tự hay chưa.

## Common Mistakes

- Quên bước `resize2fs`/`xfs_growfs` sau `lvextend`.
- Thử `lvreduce` trên XFS (không hỗ trợ shrink) rồi thắc mắc vì sao báo lỗi.
- Giữ snapshot quá lâu trên một LV thay đổi nhiều dữ liệu, không giám sát dung lượng CoW.
- Không kiểm tra `vgs`/`vgdisplay` trước khi giả định VG luôn còn đủ chỗ để mở rộng.

---
title: "02 - Theory"
module: 20
tags: [linux, sysadmin, module-20, theory, lvm]
---

# 02 — Lý thuyết: PV, VG, LV, Extent, Snapshot

## Ba lớp trừu tượng của LVM

| Lớp | Tên đầy đủ | Vai trò |
|---|---|---|
| PV | Physical Volume | Một partition hoặc ổ đĩa nguyên được "đăng ký" vào LVM |
| VG | Volume Group | Gộp nhiều PV thành một **pool dung lượng logic duy nhất** |
| LV | Logical Volume | "Cắt" ra từ VG một vùng dung lượng cụ thể — đây mới là thứ được format filesystem và mount |

**Nguyên lý cốt lõi:** một VG có thể gồm nhiều PV từ **nhiều ổ đĩa vật lý khác nhau** — LV cắt ra từ VG đó có thể trải rộng dữ liệu qua nhiều ổ đĩa vật lý mà ứng dụng/filesystem hoàn toàn không biết (và không cần biết) ranh giới vật lý ở đâu.

## Physical Extent (PE) — đơn vị cấp phát nhỏ nhất

VG chia dung lượng thành các khối cố định gọi là **Physical Extent** (mặc định thường 4MB). Khi tạo/mở rộng LV, LVM cấp phát theo số lượng nguyên PE — đây là lý do dung lượng LV thực tế có thể làm tròn nhẹ so với số bạn yêu cầu.

## Resize Online — mở rộng không cần downtime

Vì LV chỉ là một "con trỏ" logic trỏ tới các PE trong VG, **mở rộng LV** (`lvextend`) chỉ là gán thêm PE còn trống trong VG cho LV đó — thao tác này có thể thực hiện **trong khi filesystem đang mount và ứng dụng đang ghi dữ liệu** (với filesystem hỗ trợ online resize như ext4/XFS). Sau khi mở rộng LV, cần thêm bước riêng để filesystem **nhận biết** không gian mới (`resize2fs` cho ext4, `xfs_growfs` cho XFS) — hai bước tách biệt, dễ bị quên bước thứ hai.

> [!warning] Thu nhỏ (shrink) LV rủi ro hơn nhiều so với mở rộng
> Mở rộng LV an toàn và thường thực hiện online. **Thu nhỏ** (`lvreduce`) đòi hỏi thu nhỏ filesystem **trước** (và filesystem phải hỗ trợ — XFS **không hỗ trợ** shrink, chỉ ext4 mới có `resize2fs` để giảm), rồi mới `lvreduce` — làm sai thứ tự gây mất dữ liệu vĩnh viễn. Trên XFS, nếu cần dung lượng nhỏ hơn, cách an toàn duy nhất là backup dữ liệu, tạo LV mới nhỏ hơn, rồi restore.

## Snapshot — chụp trạng thái tại một thời điểm

LVM snapshot dùng cơ chế **copy-on-write (CoW)**: tại thời điểm tạo snapshot, không có dữ liệu nào được copy ngay. Chỉ khi LV gốc có thay đổi (ghi mới), **block cũ** (trước khi bị ghi đè) mới được copy sang vùng lưu trữ riêng của snapshot — snapshot "nhìn thấy" đúng trạng thái tại thời điểm chụp bằng cách kết hợp dữ liệu chưa đổi (đọc chung với LV gốc) và dữ liệu đã đổi (đọc từ vùng CoW riêng).

**Hệ quả quan trọng:** snapshot cần cấp phát trước một dung lượng riêng (không tự động lớn theo nhu cầu trừ khi dùng thin provisioning) — nếu LV gốc thay đổi **nhiều** trong khi snapshot còn tồn tại, vùng CoW có thể **đầy**, khiến snapshot bị vô hiệu hóa (invalid) và không dùng được để khôi phục nữa.

## Thin Provisioning — cấp phát theo nhu cầu thực tế

LVM-thin cho phép tạo nhiều LV với tổng dung lượng **khai báo** vượt quá dung lượng vật lý thật có trong VG (over-provisioning) — không gian chỉ thực sự cấp phát khi dữ liệu **thật sự được ghi**. Hữu ích cho môi trường ảo hóa (nhiều VM disk, phần lớn không dùng hết dung lượng khai báo), nhưng đòi hỏi giám sát chặt để tránh cạn dung lượng vật lý thật đột ngột khi nhiều LV cùng ghi dữ liệu.

## Ưu điểm và Nhược điểm: LVM classic vs ZFS/Btrfs

| Tiêu chí | LVM classic | ZFS / Btrfs |
|---|---|---|
| Độ phức tạp | Thấp, ổn định lâu năm | Cao hơn, nhiều tính năng hơn cần học thêm |
| Snapshot | Có, nhưng cần cấp phát trước dung lượng CoW | Có, tích hợp sâu hơn, thường hiệu quả hơn ở quy mô lớn |
| Checksum/tự phục hồi dữ liệu lỗi | Không có sẵn | Có (ZFS: checksum toàn bộ dữ liệu/metadata, tự phát hiện bit rot) |
| Mức độ phổ biến/ổn định trên distro chính thống | Rất cao — mặc định của nhiều installer RHEL-family | Btrfs: chính thức nhưng một số tính năng vẫn "technology preview"; ZFS: không nằm trong mainline kernel (giấy phép CDDL không tương thích GPL), cần cài thêm |
| Khi nào dùng | Server thông thường, cần đơn giản/ổn định, đã quen thuộc trong tổ chức | Cần snapshot/checksum/dedup nâng cao ở quy mô lớn (ví dụ storage cho nhiều VM) |

## FAQ

**Hỏi: Vì sao LVM có thể "resize online" nhưng thu nhỏ trên XFS lại không được?**
Trả lời: Mở rộng chỉ cần cấp thêm không gian trống — không đụng tới dữ liệu hiện có, an toàn để làm online. Thu nhỏ đòi hỏi **di chuyển dữ liệu đang nằm ở vùng sắp bị cắt bỏ** ra chỗ khác trước — XFS được thiết kế ưu tiên hiệu năng và độ ổn định, chưa từng triển khai tính năng shrink (đây là quyết định thiết kế có chủ đích của nhóm phát triển XFS, không phải thiếu sót tạm thời).

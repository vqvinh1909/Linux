---
title: "07 - Interview Questions"
module: 20
tags: [linux, sysadmin, module-20, interview]
---

# 07 — Câu hỏi phỏng vấn

1. Giải thích 3 lớp trừu tượng của LVM: PV, VG, LV.
2. Vì sao một LV có thể chứa dữ liệu trải trên nhiều ổ đĩa vật lý khác nhau?
3. Giải thích 2 bước bắt buộc khi mở rộng một LV đang mount. Điều gì xảy ra nếu chỉ làm bước đầu?
4. Vì sao thu nhỏ (shrink) LV rủi ro hơn nhiều so với mở rộng?
5. Giải thích cơ chế copy-on-write của LVM snapshot. Chi phí thực sự nằm ở đâu?
6. Vì sao snapshot có thể trở thành "invalid"? Cách phòng ngừa?
7. XFS có hỗ trợ shrink filesystem không? Nếu cần dung lượng nhỏ hơn trên XFS, cách nào an toàn?
8. Thin provisioning trong LVM là gì? Rủi ro chính của nó là gì?
9. So sánh LVM classic với ZFS/Btrfs về mặt tính năng.
10. Trong tình huống database production cần thêm dung lượng gấp mà không được downtime, quy trình LVM nào giải quyết đúng bài toán này?

## Đáp án gợi ý (tự chấm)

1. PV (Physical Volume): một partition/ổ đĩa đăng ký vào LVM. VG (Volume Group): gộp nhiều PV thành một pool dung lượng logic. LV (Logical Volume): cắt ra từ VG một vùng dung lượng cụ thể, được format filesystem và mount.
2. Vì VG gộp nhiều PV từ nhiều ổ đĩa vật lý thành một pool duy nhất; LV chỉ là tập hợp các Physical Extent được cấp phát từ pool đó, không quan tâm PE nằm trên ổ đĩa vật lý nào.
3. Bước 1: `lvextend` mở rộng logical volume (cấp thêm PE). Bước 2: `resize2fs`/`xfs_growfs` báo cho filesystem biết không gian mới. Nếu chỉ làm bước 1, filesystem vẫn "tưởng" mình có kích thước cũ, `df -h` không thấy tăng dù LV đã lớn hơn.
4. Vì mở rộng chỉ cần cấp thêm không gian trống, không đụng dữ liệu hiện có. Thu nhỏ đòi hỏi di chuyển dữ liệu đang nằm ở vùng sắp bị cắt ra chỗ khác trước — làm sai thứ tự (cắt LV trước khi filesystem kịp co lại) gây mất dữ liệu vĩnh viễn.
5. Lúc tạo snapshot không copy gì, chỉ ghi metadata. Mỗi lần LV gốc ghi đè một block, block cũ (chưa từng đổi kể từ lúc tạo snapshot) được copy sang vùng CoW trước khi ghi đè. Chi phí thực sự nằm ở mỗi lần ghi đè sau đó, không phải lúc tạo.
6. Vì vùng CoW được cấp phát trước với dung lượng cố định; nếu LV gốc thay đổi quá nhiều dữ liệu vượt quá dung lượng đó, vùng CoW đầy khiến snapshot bị vô hiệu hóa. Phòng ngừa bằng cấp phát đủ lớn và giám sát % Snap Used thường xuyên.
7. Không — đây là quyết định thiết kế có chủ đích của XFS, chưa từng triển khai shrink. Cách an toàn duy nhất: backup dữ liệu, tạo LV mới nhỏ hơn, restore dữ liệu vào đó.
8. Thin provisioning cho phép khai báo tổng dung lượng LV vượt quá dung lượng vật lý thật có (over-provisioning), chỉ cấp phát khi dữ liệu thật sự được ghi. Rủi ro chính: nếu nhiều LV cùng ghi dữ liệu đồng thời, có thể cạn dung lượng vật lý thật đột ngột dù mỗi LV riêng lẻ chưa đầy theo khai báo.
9. LVM classic: đơn giản, ổn định lâu năm, snapshot cần cấp phát trước dung lượng CoW, không có checksum/tự phục hồi dữ liệu lỗi. ZFS/Btrfs: nhiều tính năng hơn (checksum, dedup, snapshot tích hợp sâu hơn), phức tạp hơn, ZFS không nằm trong mainline kernel do xung đột giấy phép CDDL/GPL.
10. `vgextend` (nếu cần thêm PV mới vào VG) → `lvextend` (mở rộng LV) → `resize2fs`/`xfs_growfs` (mở rộng filesystem) — toàn bộ quy trình thực hiện được trong khi filesystem đang mount và ứng dụng đang ghi dữ liệu, không cần downtime.

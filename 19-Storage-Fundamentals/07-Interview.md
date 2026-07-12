---
title: "07 - Interview Questions"
module: 19
tags: [linux, sysadmin, module-19, interview]
---

# 07 — Câu hỏi phỏng vấn

1. Giải thích chuỗi block device → partition → filesystem → mount point.
2. Vì sao nên dùng UUID thay vì tên thiết bị (`/dev/sdb1`) trong `/etc/fstab`?
3. Giải thích cơ chế journaling của ext4. Vì sao nó giúp phục hồi nhanh hơn sau mất điện đột ngột?
4. So sánh `fdisk`, `parted`, `gdisk`. Khi nào chọn công cụ nào?
5. Vì sao phải `umount` trước khi `fsck` một filesystem?
6. Bước nào bắt buộc phải làm sau khi sửa `/etc/fstab`, trước khi reboot? Vì sao?
7. Extent-based allocation của XFS khác gì so với block-based allocation truyền thống?
8. Hệ thống rơi vào `emergency.target` sau khi sửa `fstab` — quy trình khắc phục là gì?
9. `df -h` và `df -i` khác nhau gì? Khi nào cần dùng `df -i`?
10. Cột thứ 6 trong `/etc/fstab` (fsck order) có ý nghĩa gì?

## Đáp án gợi ý (tự chấm)

1. Block device (ổ đĩa thô, `/dev/sdb`) → partition table chia thành các partition (`/dev/sdb1`...) → `mkfs` tạo filesystem trên partition → `mount` gắn filesystem vào một thư mục (mount point) trong cây thư mục hệ thống để ứng dụng truy cập được.
2. Vì tên thiết bị có thể đổi thứ tự giữa các lần boot (khi thêm/bớt ổ đĩa), trong khi UUID sinh ra lúc format và không đổi — đảm bảo `fstab` luôn mount đúng filesystem dù thứ tự thiết bị vật lý thay đổi.
3. ext4 ghi thay đổi metadata vào vùng journal riêng trước, đánh dấu "commit" khi ghi đủ, rồi mới áp dụng thay đổi thật. Nếu mất điện, hệ thống chỉ cần đọc journal để replay hoặc hủy thay đổi dang dở, thay vì quét toàn bộ ổ đĩa như filesystem không journal.
4. `fdisk`: quen thuộc, có sẵn, nay hỗ trợ cả MBR/GPT nhưng giao diện tương tác từng bước. `parted`: khuyến nghị cho GPT, hỗ trợ căn chỉnh chính xác, dùng được trong script. `gdisk`: chuyên biệt GPT, có tính năng chuyển đổi MBR↔GPT.
5. Vì `fsck` sửa cấu trúc filesystem trực tiếp; nếu filesystem đang mount và có tiến trình đang ghi dữ liệu, `fsck` có thể xung đột với các thay đổi đang diễn ra, gây hỏng dữ liệu nghiêm trọng hơn.
6. `sudo mount -a` — kiểm tra cú pháp và khả năng mount thành công của mọi entry trong `fstab`. Nếu có lỗi, `mount -a` sẽ báo ngay trong lúc hệ thống vẫn đang chạy bình thường, thay vì phát hiện lúc boot (có thể khiến hệ thống không boot được).
7. Block-based allocation cấp phát từng block riêng lẻ, dễ phân mảnh theo thời gian. Extent-based (XFS) cấp phát một vùng địa chỉ liên tục lớn cho một file trong một lần, hiệu quả hơn nhiều với file lớn và giảm phân mảnh.
8. Mount lại root ở chế độ read-write (`mount -o remount,rw /`), sửa lại dòng sai trong `/etc/fstab` (hoặc comment tạm), rồi reboot lại.
9. `df -h` xem dung lượng byte còn trống/đã dùng. `df -i` xem số lượng inode còn trống/đã dùng. Cần `df -i` khi filesystem báo "No space left on device" dù `df -h` vẫn còn dung lượng — dấu hiệu hết inode chứ không phải hết byte.
10. Quy định thứ tự `fsck` kiểm tra filesystem đó khi boot: `0` = bỏ qua không kiểm tra, `1` = ưu tiên cao nhất (thường dành cho root filesystem), `2` = kiểm tra sau, dành cho các filesystem khác.

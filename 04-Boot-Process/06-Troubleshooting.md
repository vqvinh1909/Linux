---
title: "06 - Troubleshooting"
module: 04
tags: [linux, sysadmin, module-04, troubleshooting, common-mistakes]
---

# 06 — Troubleshooting & Common Mistakes

## Common Mistakes

### Nhầm lẫn 1: Sửa trực tiếp `grub.cfg`

- **Triệu chứng:** Thay đổi cấu hình GRUB "biến mất" sau khi cập nhật kernel hoặc chạy lại lệnh sinh cấu hình.
- **Nguyên nhân:** `grub.cfg` là file sinh tự động, bị ghi đè hoàn toàn mỗi lần chạy `update-grub`/`grub2-mkconfig` — đã giải thích ở [[03-Architecture]].
- **Khắc phục:** Chuyển thay đổi sang `/etc/default/grub`, chạy lại lệnh sinh cấu hình.
- **Phòng tránh:** Không bao giờ coi `grub.cfg` là nơi để chỉnh sửa lâu dài.

### Nhầm lẫn 2: Hoảng loạn khi thấy `grub rescue>`

- **Triệu chứng:** Thấy dấu nhắc `grub rescue>` màu đen, nghĩ hệ thống đã hỏng hoàn toàn, cài lại từ đầu.
- **Nguyên nhân:** Đây thường chỉ là GRUB không tìm thấy đúng vị trí `core.img`/`grub.cfg` (ví dụ do phân vùng `/boot` bị đổi số, hoặc cài hệ điều hành khác đè lên MBR) — dữ liệu hệ thống trong các phân vùng khác thường vẫn nguyên vẹn.
- **Khắc phục:** Từ `grub rescue>` có thể dùng lệnh `ls`, `set root=`, `insmod normal`, `normal` để tạm boot thủ công, sau đó cài lại GRUB đúng vị trí bằng `grub-install`/`grub2-install` từ live environment.
- **Phòng tránh:** Hiểu rằng lỗi GRUB là lỗi ở tầng bootloader, tách biệt hoàn toàn khỏi dữ liệu trong filesystem — không vội kết luận "mất hết dữ liệu".

### Nhầm lẫn 3: Không biết vì sao hệ thống tự rơi vào `emergency.target`

- **Triệu chứng:** Sau khi sửa `/etc/fstab` rồi khởi động lại, hệ thống dừng ở một shell tối giản không có mạng, không rõ nguyên nhân.
- **Nguyên nhân:** systemd cố mount mọi entry trong `/etc/fstab` lúc boot; nếu một entry bắt buộc thất bại (thiết bị không tồn tại, sai UUID), systemd coi đây là lỗi nghiêm trọng và tự chuyển sang `emergency.target` để tránh boot vào một hệ thống thiếu filesystem quan trọng — đã thực hành đúng tình huống này ở [[05-Labs|Lab 3]].
- **Khắc phục:** Từ shell emergency, sửa lại `/etc/fstab` (xóa/sửa dòng sai), hoặc thêm tùy chọn `nofail` cho các mount không bắt buộc phải có ngay lúc boot.
- **Phòng tránh:** Luôn thêm tùy chọn `nofail` cho mount không quan trọng (ví dụ ổ đĩa phụ, mạng NFS) trong `/etc/fstab`, chỉ để mount bắt buộc (thiếu là dừng boot) cho những gì thực sự cần thiết ngay từ đầu — chi tiết `/etc/fstab` đầy đủ ở Module 19.

## Tình huống chẩn đoán thực tế

**Triệu chứng:** Sau khi cập nhật kernel, hệ thống báo lỗi không tìm thấy root filesystem ngay khi boot (thường kèm dấu nhắc `(initramfs)` hoặc dropped to a shell).

**Kiểm tra:**

```bash
# Từ shell initramfs (nếu vào được), kiểm tra thiết bị block có nhận diện đúng không
ls /dev/sd* /dev/mapper/*

# Kiểm tra xem UUID trong /etc/fstab hoặc tham số kernel root= có khớp với UUID thật không
blkid
```

**Nguyên nhân khả dĩ:** initramfs mới sinh cho kernel vừa cập nhật thiếu module driver cần thiết (ví dụ driver RAID/LVM/storage đặc thù) — đã giải thích nghịch lý "con gà quả trứng" ở [[02-Theory]].

**Khắc phục:** Boot tạm bằng kernel cũ hơn (chọn từ menu GRUB) để vào được hệ thống, sau đó chạy lại `dracut --force` (hoặc `update-initramfs -u`) cho đúng kernel mới, khởi động lại.

**Phòng tránh:** Sau khi cập nhật kernel trên hệ thống có cấu hình storage đặc thù (LVM phức tạp, RAID, mã hóa), luôn kiểm tra initramfs mới được sinh đúng trước khi coi như hoàn tất — không giả định "cập nhật kernel luôn an toàn 100%".

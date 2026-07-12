---
title: "06 - Troubleshooting"
module: 19
tags: [linux, sysadmin, module-19, troubleshooting]
---

# 06 — Troubleshooting

## Sự cố 1: Hệ thống không boot được sau khi sửa `/etc/fstab`

**Triệu chứng:** boot dừng lại ở `emergency.target` (đã học ở Module 04), yêu cầu mật khẩu root để vào chế độ maintenance.

**Nguyên nhân gốc:** một dòng trong `fstab` có UUID sai, mount point không tồn tại, hoặc filesystem type sai — systemd không mount được và coi đây là lỗi nghiêm trọng khi boot.

**Khắc phục:**
```bash
# Trong che do emergency, filesystem root thuong mount read-only
mount -o remount,rw /
nano /etc/fstab           # sua lai dong sai hoac comment tam bang '#'
reboot
```

**Phòng ngừa:** luôn `cp /etc/fstab /etc/fstab.bak` trước khi sửa, và luôn `mount -a` để kiểm tra trước khi reboot (xem [[02-Theory]]).

## Sự cố 2: "No space left on device" dù `df` báo còn dung lượng

**Nguyên nhân:** hết inode, không phải hết byte — đã giải thích chi tiết ở [[../06-Filesystem-Hierarchy/README|Module 06]]. Kiểm tra bằng `df -i` thay vì chỉ `df -h`.

## Sự cố 3: `mount -a` báo lỗi "wrong fs type, bad option, bad superblock"

**Chẩn đoán:**
```bash
blkid /dev/sdb1              # xac nhan UUID/filesystem type thuc te tren dia
cat /etc/fstab | grep sdb1     # doi chieu voi dong da khai bao
```

**Nguyên nhân thường gặp:** khai báo sai loại filesystem trong `fstab` (ví dụ ghi `ext4` nhưng partition thực tế đã format `xfs`), hoặc UUID không khớp với UUID thật của partition (partition đã bị format lại, sinh UUID mới, nhưng `fstab` chưa cập nhật).

## Sự cố 4: `fsck` báo lỗi khi khởi động, yêu cầu can thiệp thủ công

**Chẩn đoán và khắc phục:**
```bash
sudo fsck -y /dev/sdb1        # tu dong sua moi de xuat (chi dung khi da hieu ro rui ro)
```

**Nguyên nhân thường gặp:** tắt máy đột ngột (mất điện, `kill -9` toàn hệ thống) khiến journal chưa kịp hoàn tất chu trình, hoặc lỗi phần cứng ổ đĩa thật sự (kiểm tra thêm bằng `smartctl` nếu nghi ngờ).

> [!warning] `fsck -y` có thể gây mất dữ liệu trong một số trường hợp
> Tự động chấp nhận mọi đề xuất sửa lỗi đôi khi bao gồm việc xóa các entry không thể khôi phục hoàn toàn — chỉ dùng `-y` khi hiểu rõ rủi ro, cân nhắc backup trước nếu dữ liệu quan trọng và ổ đĩa vẫn đọc được ở mức nào đó.

## Common Mistakes

- Sửa `/etc/fstab` mà không backup, không `mount -a` kiểm tra trước khi reboot.
- Dùng tên thiết bị (`/dev/sdb1`) thay vì UUID trong `fstab` — dễ gãy khi thêm/bớt ổ đĩa làm đổi thứ tự tên.
- Chạy `fsck` trên filesystem đang mount và ghi dữ liệu.
- Quên `df -i` khi chẩn đoán "hết dung lượng" — chỉ nhìn `df -h` không phát hiện được hết inode.

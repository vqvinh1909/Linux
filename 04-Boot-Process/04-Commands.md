---
title: "04 - Commands"
module: 04
tags: [linux, sysadmin, module-04, commands, grub, dracut, systemctl, journalctl]
---

# 04 — Command: Quản lý Boot

## Sinh lại cấu hình GRUB

### Nguyên lý

Như đã học ở [[03-Architecture]], `grub.cfg` là file sinh tự động — lệnh dưới đây chạy lại toàn bộ script trong `/etc/grub.d/` và gộp thành `grub.cfg` mới, đọc cấu hình tùy chỉnh từ `/etc/default/grub`.

### Examples

```bash
# RHEL-family (Rocky, AlmaLinux, RHEL) — chỉ định rõ đường dẫn output
sudo grub2-mkconfig -o /boot/grub2/grub.cfg

# Debian-family (Debian, Ubuntu) — script wrapper, tự biết đường dẫn output
sudo update-grub
```

> [!note] Vì sao hai distro family dùng tên lệnh khác nhau
> Về bản chất cả hai đều gọi cùng công cụ gốc `grub-mkconfig` của dự án GRUB — khác biệt chỉ là cách đóng gói: Debian-family cung cấp thêm script tiện `update-grub` (wrapper gọi `grub-mkconfig` với đường dẫn output cố định sẵn), còn RHEL-family yêu cầu gõ đầy đủ lệnh kèm `-o`.

### Best Practice

- Luôn chạy lại lệnh này sau khi sửa `/etc/default/grub` hoặc thêm entry tùy chỉnh vào `/etc/grub.d/` — thay đổi không tự động áp dụng.

## `lsinitrd` / `dracut` — Kiểm tra và sinh lại initramfs (RHEL-family)

### Nguyên lý

`lsinitrd` liệt kê nội dung bên trong file initramfs hiện tại (hữu ích để kiểm tra một module driver có được nhúng vào hay không). `dracut` sinh lại initramfs mới, tự động phát hiện driver cần thiết dựa trên cấu hình hệ thống hiện tại.

### Examples

```bash
# Xem nội dung initramfs hiện tại của kernel đang chạy
lsinitrd | head -30

# Kiểm tra một module cụ thể có được nhúng không (ví dụ driver LVM)
lsinitrd | grep lvm

# Sinh lại initramfs cho kernel đang chạy (backup file cũ tự động)
sudo dracut --force

# Sinh initramfs cho một kernel version cụ thể (không phải kernel đang chạy)
sudo dracut --force /boot/initramfs-<version>.img <version>
```

### Tương đương trên Debian-family

```bash
# Sinh lại initramfs cho kernel đang chạy
sudo update-initramfs -u

# Xem nội dung (cần giải nén thủ công vì không có lệnh tương đương lsinitrd sẵn)
lsinitramfs /boot/initrd.img-$(uname -r) | head -30
```

### Troubleshooting

- **Triệu chứng:** Sau khi thêm ổ đĩa mới vào LVM chứa root, hệ thống báo lỗi không tìm thấy root filesystem khi boot.
  - **Nguyên nhân:** initramfs cũ chưa được sinh lại, chưa "biết" cấu hình LVM mới.
  - **Khắc phục:** Boot vào rescue mode (xem [[05-Labs]]), chạy `dracut --force` (hoặc `update-initramfs -u`) rồi khởi động lại.

## `systemctl get-default` / `set-default` / `isolate` — Quản lý Target

### Nguyên lý

`systemctl` (công cụ chính của systemd, học đầy đủ ở Module 13) có thể xem/đổi target mặc định lúc boot, hoặc chuyển target ngay lập tức trên hệ thống đang chạy mà không cần khởi động lại.

### Examples

```bash
# Xem target mặc định hiện tại khi boot
systemctl get-default

# Đổi target mặc định (ví dụ luôn boot vào chế độ không giao diện đồ họa)
sudo systemctl set-default multi-user.target

# Chuyển ngay sang rescue target trên hệ thống đang chạy (không cần reboot)
sudo systemctl isolate rescue.target
```

> [!warning] `isolate` dừng mọi service không thuộc target đích
> Lệnh `isolate` không chỉ "thêm" target mới — nó dừng toàn bộ service không nằm trong target đích. Chạy `systemctl isolate rescue.target` trên một server production đang chạy dịch vụ thật sẽ dừng các dịch vụ đó ngay lập tức — chỉ dùng khi thực sự cần chẩn đoán sự cố, không dùng thử nghiệm tùy tiện.

## `journalctl -b` — Xem log của lần boot

### Nguyên lý

Liên hệ trực tiếp `journald` đã nhắc sơ ở Module 00 (học đầy đủ ở Module 14) — `journalctl -b` lọc log chỉ của lần boot hiện tại (hoặc một lần boot cụ thể trong quá khứ), rất hữu ích để xem chính xác điều gì đã xảy ra trong quá trình khởi động vừa rồi.

### Examples

```bash
# Xem toàn bộ log của lần boot hiện tại
journalctl -b

# Xem log của lần boot TRƯỚC đó (hữu ích khi hệ thống vừa crash/reboot bất ngờ)
journalctl -b -1

# Liệt kê danh sách mọi lần boot mà journald còn lưu log
journalctl --list-boots
```

### Enterprise Usage

Khi một server bị crash/reboot ngoài ý muốn ban đêm, `journalctl -b -1` thường là lệnh đầu tiên sysadmin chạy sau khi SSH lại vào máy — xem chính xác log ngay trước khi hệ thống reboot để tìm dấu hiệu nguyên nhân (kernel panic, OOM killer, lỗi phần cứng).

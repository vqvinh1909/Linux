---
title: "08 - Summary"
module: 04
tags: [linux, sysadmin, module-04, summary]
next: "[[../05-Command-Line-Bash/README|Module 05 - Command Line & Bash]]"
---

# 08 — Tổng kết Module 04

## Key Takeaways

- Trình tự boot đầy đủ: **Power On → POST → Firmware (BIOS/UEFI) → GRUB2 → Kernel + initramfs → switch_root → init/systemd (PID 1) → Target → Login prompt**.
- **BIOS** (16-bit, MBR, không Secure Boot) vs **UEFI** (32/64-bit, GPT khuyến nghị, có Secure Boot, khởi tạo nhanh hơn).
- **MBR** = 446 byte boot code + 64 byte partition table (tối đa 4 entry) + 2 byte signature `0x55AA`. **GPT** có Protective MBR, Primary/Backup GPT Header, Partition Entry Array — có bản sao dự phòng ở cuối đĩa.
- **initramfs** giải quyết nghịch lý "cần driver để đọc root nhưng driver nằm trong root" bằng cách nạp sẵn driver cần thiết vào RAM trước, sinh bởi `dracut` (RHEL-family) hoặc `update-initramfs` (Debian-family).
- **PID 1** là tiến trình đầu tiên trong user space; lịch sử **SysVinit → Upstart → systemd** phản ánh nhu cầu boot nhanh hơn qua song song hóa và dependency-based startup.
- Không bao giờ sửa `grub.cfg` trực tiếp — luôn sửa `/etc/default/grub` rồi sinh lại cấu hình.
- `rescue.target`/`emergency.target` là công cụ chẩn đoán khi hệ thống có vấn đề nghiêm trọng — không phải dấu hiệu "hỏng hoàn toàn".

## Liên kết kiến thức

- Kiến trúc unit/dependency đầy đủ của systemd (mới giới thiệu PID 1 và target ở đây) sẽ học chuyên sâu ở **Module 13 — systemd In-Depth**.
- `/etc/fstab` và tùy chọn `nofail` mới nhắc sơ ở Lab 3/Troubleshooting, học đầy đủ ở **Module 19 — Storage Fundamentals**.
- Kỹ năng rescue/emergency target và sửa GRUB ở module này là nền tảng trực tiếp cho việc chẩn đoán sự cố ở **Module 25 — Advanced Troubleshooting** và Enterprise Lab Module 27–28.

## Điều kiện hoàn thành module

- [ ] Hoàn thành Lab 1–3 ở [[05-Labs]], có tài liệu ghi chú boot sequence thực tế từ log.
- [ ] Tự trả lời được toàn bộ câu hỏi Junior ở [[07-Interview]] mà không cần xem lại tài liệu.
- [ ] Vẽ lại được (không nhìn tài liệu) cấu trúc byte của MBR và giải thích vì sao MBR giới hạn 4 phân vùng chính.

---

**Module tiếp theo:** [[../05-Command-Line-Bash/README|Module 05 — Command Line & Bash]]

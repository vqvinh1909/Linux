---
title: "08 - Summary"
module: 03
tags: [linux, sysadmin, module-03, summary]
next: "[[../04-Boot-Process/README|Module 04 - Boot Process]]"
---

# 08 — Tổng kết Module 03

## Key Takeaways

- **GPT** (dùng cùng UEFI) là chuẩn khuyến nghị hiện nay, thay thế **MBR** (giới hạn 2TB, 4 phân vùng chính, không có bản sao dự phòng).
- Filesystem mặc định khác nhau theo distro: **ext4** (Ubuntu/Debian-family), **XFS** (RHEL-family) — không phải ngẫu nhiên, phản ánh triết lý thiết kế và workload mục tiêu của từng distro.
- Mọi installer (Subiquity, Debian-installer, Anaconda, YaST) đều thực hiện chung một chuỗi bước cốt lõi: ngôn ngữ → nguồn cài → phân vùng → mạng → user → gói → bootloader → reboot.
- Ghi partition table là bước **không thể hoàn tác** — luôn xác nhận đúng đĩa đích trước khi tiến hành, đặc biệt với `dd` khi tạo USB boot.
- **Unattended install** (Kickstart/Autoinstall/Preseed/AutoYaST) là kỹ năng bắt buộc ở quy mô doanh nghiệp — áp dụng tinh thần Infrastructure as Code đã học ở Module 02 vào chính bước cài đặt hệ điều hành.

## Liên kết kiến thức

- Cơ chế GRUB2 và ESP (EFI System Partition) mới chỉ nhắc sơ ở đây, sẽ học chi tiết ở **Module 04 — Boot Process**.
- Filesystem ext4/XFS mới chỉ biết "mặc định của distro nào", so sánh kỹ thuật sâu (journaling, resize, use case) ở **Module 19 — Storage Fundamentals**.
- Kickstart/Autoinstall dùng ở Lab 5 sẽ được nhắc lại và mở rộng ở **Module 27 — Enterprise Deployment Patterns**.
- 3 VM (`web01`/`db01`/`backup01`) từ Module 02 nay đã có OS thật, sẵn sàng cho các module quản trị tiếp theo.

## Điều kiện hoàn thành module

- [ ] Hoàn thành Lab 1–5 ở [[05-Labs]], có ít nhất Ubuntu và Rocky/AlmaLinux cài đặt hoàn chỉnh.
- [ ] Tự trả lời được toàn bộ câu hỏi Junior ở [[07-Interview]] mà không cần xem lại tài liệu.
- [ ] Giải thích được (không nhìn tài liệu) vì sao bước ghi partition table nguy hiểm và không thể hoàn tác.

---

**Module tiếp theo:** [[../04-Boot-Process/README|Module 04 — Boot Process]]

---
title: "06 - Troubleshooting"
module: 03
tags: [linux, sysadmin, module-03, troubleshooting, common-mistakes]
---

# 06 — Troubleshooting & Common Mistakes

## Common Mistakes

### Nhầm lẫn 1: Chọn nhầm đĩa đích khi có nhiều ổ đĩa

- **Triệu chứng:** Sau khi cài xong, dữ liệu trên một ổ đĩa khác (không phải ổ định cài) bị mất.
- **Nguyên nhân:** Không xác nhận kỹ tên/kích thước đĩa trước khi xác nhận phân vùng trong installer, đặc biệt khi máy có nhiều ổ đĩa gắn sẵn.
- **Phòng tránh:** Luôn kiểm tra kích thước và (nếu có thể) rút bớt các ổ đĩa không liên quan trước khi cài, đặc biệt trên phần cứng thật; với VM, đặt tên VM và ổ đĩa ảo rõ ràng để tránh nhầm.

### Nhầm lẫn 2: Quên bật network trên Anaconda rồi thắc mắc sao không cài được gói online

- **Triệu chứng:** Cài Rocky/AlmaLinux xong nhưng không kết nối được mạng dù chọn DHCP.
- **Nguyên nhân:** Khác với Subiquity (Ubuntu) tự động bật network, Anaconda mặc định **không tự bật** network interface trong lúc cài — người dùng phải chủ động bật trong màn hình "Network & Hostname" (đã nhắc ở [[05-Labs|Lab 2]]).
- **Khắc phục:** Vào lại màn hình Network & Hostname trong Anaconda, bật switch interface, hoặc sau khi cài xong dùng `nmcli` (học ở Module 15) để bật thủ công.

### Nhầm lẫn 3: Dùng `dd` ghi nhầm vào phân vùng thay vì toàn bộ thiết bị

- **Triệu chứng:** USB tạo ra không boot được, hoặc báo lỗi filesystem lạ.
- **Nguyên nhân:** Ghi vào `/dev/sdb1` (một phân vùng) thay vì `/dev/sdb` (toàn bộ thiết bị) — ISO cần ghi vào toàn bộ thiết bị vì nó chứa cấu trúc boot ở đầu đĩa, không phải chỉ dữ liệu filesystem.
- **Phòng tránh:** Luôn `lsblk` xác nhận đang thao tác đúng cấp thiết bị (không có số ở cuối tên) trước khi chạy `dd` — đã nhấn mạnh ở [[04-Commands]].

## Tình huống chẩn đoán thực tế

**Triệu chứng:** VM khởi động từ ISO nhưng màn hình đen, không vào được trình cài đặt, hoặc báo lỗi "No bootable device".

**Kiểm tra:**

1. Xác nhận ISO đã gắn đúng vào VM (kiểm tra cấu hình CD/DVD của VM trong hypervisor).
2. Xác nhận chế độ firmware của VM (UEFI hay Legacy BIOS) khớp với loại ISO — hầu hết ISO hiện đại là hybrid (hỗ trợ cả hai), nhưng một số cấu hình VM cũ mặc định Legacy BIOS trong khi ISO chỉ tối ưu cho UEFI.
3. Xác nhận thứ tự boot của VM ưu tiên ổ CD/DVD ảo hoặc USB trước ổ cứng trống.

**Khắc phục:** Với VirtualBox/VMware, vào cấu hình VM, đảm bảo ISO được gắn vào đúng ổ quang ảo và thứ tự boot đặt ổ quang trước ổ cứng; đổi firmware VM sang UEFI nếu ISO yêu cầu.

**Phòng tránh:** Khi tạo VM mới cho mục đích cài đặt, luôn kiểm tra cấu hình boot **trước khi** khởi động lần đầu, không đợi tới lúc gặp lỗi mới xem lại.

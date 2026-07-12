---
title: "03 - Architecture"
module: 04
tags: [linux, sysadmin, module-04, architecture, mbr, gpt, boot-sequence]
---

# 03 — Khái niệm, Kiến trúc, Thành phần

## Khái niệm

Boot process là một chuỗi **bàn giao quyền điều khiển** (handoff) tuần tự: firmware bàn giao cho bootloader, bootloader bàn giao cho kernel, kernel (qua initramfs) bàn giao cho init. Mỗi giai đoạn chỉ biết vừa đủ để tìm và khởi động giai đoạn tiếp theo — không giai đoạn nào "biết trước" toàn bộ hệ thống.

## Workflow: Toàn bộ trình tự boot

```
+----------------------------------+
|             Power On             |
+----------------------------------+
                  |
                  v
+----------------------------------+
|    POST (Power-On Self Test)     |
+----------------------------------+
                  |
                  v
+----------------------------------+
|     Firmware: BIOS hoac UEFI     |
+----------------------------------+
                  |
                  v
+----------------------------------+
|        Bootloader: GRUB2         |
+----------------------------------+
                  |
                  v
+----------------------------------+
|  Kernel + initramfs nap vao RAM  |
+----------------------------------+
                  |
                  v
+----------------------------------+
| switch_root sang filesystem that |
+----------------------------------+
                  |
                  v
+----------------------------------+
|      init / systemd (PID 1)      |
+----------------------------------+
                  |
                  v
+----------------------------------+
| Target (multi-user / graphical)  |
+----------------------------------+
                  |
                  v
+----------------------------------+
|           Login prompt           |
+----------------------------------+
```

Đây chính là khung sườn cho Mini Project của module ([[05-Labs|Lab 1]]) — bạn sẽ tự quan sát và ghi chú thời điểm thật của từng bước trên VM của mình.

## Kiến trúc: Cấu trúc MBR ở mức byte

```
+-------------------------------------------------------------+
|                    MBR - 512 byte dau dia                   |
+-------------+---------------------------+-------------------+
|  Boot code  |      Partition Table      |     Signature     |
| (446 bytes) | (4 x 16 bytes = 64 bytes) | (2 bytes, 0x55AA) |
+-------------+---------------------------+-------------------+
```

- **Boot code (446 byte):** Chính là `boot.img` của GRUB đã nhắc ở [[02-Theory]] — quá nhỏ để làm gì phức tạp hơn ngoài việc tìm và nạp `core.img`.
- **Partition Table (64 byte):** Chia đều cho tối đa 4 entry, mỗi entry 16 byte — đây là lý do MBR giới hạn cứng 4 phân vùng chính (partition primary).
- **Signature (2 byte, giá trị cố định `0x55AA`):** Chữ ký nhận diện đây là một MBR hợp lệ — firmware kiểm tra đúng 2 byte này ở cuối sector 0 trước khi tin tưởng thực thi boot code.

## Kiến trúc: Bố cục GPT

```
+--------------------------------------------------+
|         So do GPT (tu dau den cuoi dia)          |
+--------------------------------------------------+
|LBA 0         | Protective MBR                    |
|LBA 1         | Primary GPT Header                |
|LBA 2-33      | Primary Partition Entry Array     |
|...           | Cac phan vung du lieu (Partitions)|
|cuoi dia - 33 | Backup Partition Entry Array      |
|cuoi dia      | Backup GPT Header                 |
+--------------------------------------------------+
```

- **Protective MBR (LBA 0):** Một MBR "giả" chiếm trọn đĩa, mục đích để các công cụ/hệ điều hành chỉ hiểu MBR không vô tình ghi đè GPT vì tưởng đĩa "trống".
- **Primary GPT Header (LBA 1):** Chứa metadata: số lượng partition entry, checksum CRC32 để phát hiện hỏng dữ liệu, con trỏ tới vị trí backup header.
- **Partition Entry Array:** Danh sách phân vùng thật, mỗi entry có GUID riêng (đây là nguồn gốc tên gọi GUID Partition Table).
- **Backup GPT Header + Entry Array (cuối đĩa):** Đây chính là điểm khác biệt cốt lõi so với MBR đã nhắc ở Module 03 — nếu phần đầu đĩa hỏng, hệ thống vẫn có thể khôi phục từ bản backup ở cuối đĩa.

## Thành phần: GRUB2

| Thành phần | Vai trò |
|---|---|
| `boot.img` | Giai đoạn 1, nằm trong 446 byte MBR (chế độ BIOS) |
| `core.img` | Giai đoạn 1.5, chứa driver filesystem tối thiểu |
| `/boot/grub2/grub.cfg` (RHEL-family) hoặc `/boot/grub/grub.cfg` (Debian-family) | File cấu hình được **sinh tự động**, không sửa tay trực tiếp |
| `/etc/default/grub` | File cấu hình nguồn, nơi sysadmin thực sự chỉnh sửa (timeout menu, tham số kernel mặc định...) |
| `/etc/grub.d/*` | Các script sinh từng phần của `grub.cfg` (danh sách kernel, hệ điều hành khác nếu dual-boot...) |

## Internal Working: Vì sao sửa `grub.cfg` trực tiếp là sai lầm

`grub.cfg` được sinh ra bằng cách chạy tuần tự các script trong `/etc/grub.d/` (mỗi script phát hiện kernel/OS tương ứng và in ra đoạn cấu hình GRUB tương ứng), rồi gộp lại thành file cuối cùng. Nếu bạn sửa tay `grub.cfg`, thay đổi đó **chỉ tồn tại tới lần tiếp theo** ai đó (hoặc một gói cập nhật kernel) chạy lại lệnh sinh cấu hình (xem [[04-Commands]]) — lúc đó file bị ghi đè hoàn toàn, mọi chỉnh sửa tay biến mất mà không có cảnh báo. Đây là lý do quy tắc bắt buộc: luôn sửa `/etc/default/grub` hoặc thêm script vào `/etc/grub.d/`, không bao giờ sửa thẳng `grub.cfg`.

## Best Practices

- Luôn giữ lại ít nhất một kernel cũ sau khi cập nhật kernel mới (đa số distro tự làm vậy mặc định) — nếu kernel mới có vấn đề, có thể boot lại kernel cũ ngay từ menu GRUB mà không cần rescue phức tạp.
- Trước khi chỉnh sửa cấu hình GRUB trên hệ thống production, luôn có phương án dự phòng (snapshot VM, hoặc quyền truy cập console vật lý/IPMI/iDRAC ngoài SSH) — vì nếu cấu hình sai khiến hệ thống không boot được, mất luôn cả đường SSH để sửa.
- Chạy lại lệnh sinh initramfs sau bất kỳ thay đổi nào ảnh hưởng tới cách mount root (thêm ổ vào LVM, đổi driver storage) — đã nhắc ở [[02-Theory]].

## Security Notes

- **Secure Boot** (chỉ có ở UEFI) ngăn chặn bootkit/rootkit chèn mã độc vào chuỗi boot bằng cách chỉ chấp nhận thực thi bootloader có chữ ký số hợp lệ — môi trường doanh nghiệp nhạy cảm bảo mật nên cân nhắc bật tính năng này thay vì tắt cho tiện.
- Ai có quyền chỉnh tham số boot tại menu GRUB (nếu không đặt mật khẩu GRUB) về lý thuyết có thể boot vào chế độ single-user/rescue và truy cập hệ thống mà không cần mật khẩu đăng nhập thông thường — trên hệ thống cần bảo mật cao, nên đặt mật khẩu bảo vệ menu GRUB (chi tiết hardening đầy đủ ở Module 26).

## Performance Notes

- UEFI khởi tạo phần cứng nhanh hơn BIOS Legacy do khả năng khởi tạo song song — trên phần cứng thật, đây là một phần lý do máy hiện đại boot nhanh hơn đáng kể so với máy cũ, không chỉ do SSD.
- initramfs càng lớn (nhiều module không cần thiết được nhúng vào) thì thời gian boot càng tăng do phải nạp toàn bộ vào RAM và giải nén trước khi tới bước switch_root — công cụ như `dracut` hỗ trợ tùy chỉnh chỉ nhúng module thực sự cần thiết.

---

> [!note] Ghi chú tự kiểm tra ASCII diagram
> Cả 3 sơ đồ trong file này (boot sequence, cấu trúc MBR, bố cục GPT) được dựng bằng script Python, đo `len()` từng dòng xác nhận căn chỉnh trước khi đưa vào — theo quy tắc tự kiểm tra.

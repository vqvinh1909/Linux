---
title: "04 - Commands"
module: 03
tags: [linux, sysadmin, module-03, commands, dd, lsblk, checksum]
---

# 04 — Command: Chuẩn bị và xác minh phương tiện cài đặt

> [!info] Chạy ở đâu
> Các lệnh dưới đây chạy trên **máy host** (hoặc một máy Linux có sẵn) để chuẩn bị ISO/USB boot — khác với lệnh trong lúc cài đặt (do installer tự gọi, không cần bạn gõ tay).

## `sha256sum` — Xác minh tính toàn vẹn file ISO

### Nguyên lý

Tính giá trị băm (hash) SHA-256 của file, so sánh với giá trị chính thức nhà phát hành công bố. Nếu file bị hỏng khi tải (mất mạng giữa chừng) hoặc bị thay đổi bởi bên thứ ba, giá trị hash sẽ khác — đây là cách duy nhất đáng tin cậy để xác nhận ISO còn nguyên vẹn trước khi dùng để cài đặt hệ thống.

### Examples

```bash
# Tính SHA256 của file ISO vừa tải
sha256sum ubuntu-26.04-live-server-amd64.iso

# So sánh với file checksum chính thức tải kèm (nếu nhà phát hành cung cấp)
sha256sum -c SHA256SUMS 2>&1 | grep ubuntu-26.04
```

### Best Practice

- Luôn lấy giá trị checksum chính thức **trực tiếp từ trang tải chính thức** (ubuntu.com, rockylinux.org...), không lấy từ nguồn thứ ba (torrent site, mirror không rõ nguồn gốc) — nếu cả file ISO lẫn checksum đều lấy từ cùng một nguồn không đáng tin, việc so sánh không còn ý nghĩa bảo vệ.

## `lsblk` — Liệt kê thiết bị block (đĩa/USB) trước khi ghi

### Nguyên lý

Liệt kê mọi thiết bị lưu trữ dạng block đang gắn vào hệ thống (đọc từ `/sys/block/`, liên hệ trực tiếp kiến thức sysfs đã học ở Module 01), kèm kích thước và điểm mount hiện tại — bước xác nhận bắt buộc trước khi dùng `dd` để tránh ghi nhầm đĩa.

### Examples

```bash
lsblk
```

```
NAME   MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
sda      8:0    0    20G  0 disk
├─sda1   8:1    0   512M  0 part /boot/efi
└─sda2   8:2    0  19.5G  0 part /
sdb      8:16   1     8G  0 disk
└─sdb1   8:17   1     8G  0 part /media/usb
```

Trong ví dụ trên, `sda` là ổ đĩa hệ thống (20GB, đã có phân vùng, đang mount `/`) — **tuyệt đối không phải** đích để ghi ISO. `sdb` (8GB, cột `RM`=1 nghĩa là removable) mới là USB cần ghi.

## `dd` — Ghi ISO ra USB boot

> [!warning] Lệnh nguy hiểm bậc nhất trong toàn giáo trình — đọc kỹ trước khi chạy
> `dd` ghi dữ liệu ở mức thô (raw), **không hỏi xác nhận, không có thùng rác, không thể hoàn tác**. Ghi nhầm vào đĩa hệ thống (`sda` thay vì `sdb`) sẽ xóa sạch toàn bộ dữ liệu trên đĩa đó ngay lập tức. Luôn chạy `lsblk` xác nhận đúng thiết bị đích trước khi chạy `dd`, và luôn ghi vào **toàn bộ thiết bị** (`/dev/sdb`) chứ không phải một phân vùng cụ thể (`/dev/sdb1`).

### Nguyên lý

`dd` (tên gọi từ "data definition", cú pháp tham số kiểu `if=`/`of=` kế thừa từ IBM JCL — một trong số ít lệnh Unix không theo cú pháp cờ `-x` thông thường) copy dữ liệu thô theo từng khối byte từ nguồn (`if` — input file) sang đích (`of` — output file), không quan tâm định dạng dữ liệu là gì. Ghi ISO ra USB bằng `dd` tạo ra một USB "boot được y hệt ISO gốc" vì toàn bộ cấu trúc byte được sao chép chính xác, không qua bất kỳ xử lý định dạng nào.

### Parameters

| Tham số | Ý nghĩa |
|---|---|
| `if=<file>` | Input file (nguồn) — file ISO |
| `of=<device>` | Output file (đích) — **toàn bộ thiết bị**, ví dụ `/dev/sdb` |
| `bs=4M` | Kích thước khối đọc/ghi mỗi lần (block size) — 4M là giá trị cân bằng tốc độ hợp lý phổ biến |
| `status=progress` | Hiển thị tiến độ ghi theo thời gian thực (mặc định `dd` chạy im lặng, dễ gây hiểu lầm "treo máy") |

### Examples

```bash
# Xác nhận đúng thiết bị đích TRƯỚC KHI chạy dd
lsblk

# Ghi ISO ra USB (thay /dev/sdX bằng đúng thiết bị xác nhận ở bước trên)
sudo dd if=ubuntu-26.04-live-server-amd64.iso of=/dev/sdX bs=4M status=progress

# Đảm bảo toàn bộ dữ liệu đã ghi xuống thiết bị vật lý trước khi rút USB
sync
```

### Troubleshooting

- **Triệu chứng:** USB tạo bằng `dd` không boot được trên một số máy.
  - **Kiểm tra:** Xác nhận máy đích dùng UEFI hay Legacy BIOS, và ISO có hỗ trợ đúng chế độ đó không (hầu hết ISO hiện đại hỗ trợ cả hai — hybrid ISO).
  - **Khắc phục:** Kiểm tra lại thứ tự boot (Boot Order) trong BIOS/UEFI của máy đích, đảm bảo USB được ưu tiên trước ổ cứng.

### Enterprise Usage

Trong triển khai số lượng lớn, `dd` thủ công từng USB không thực tế — doanh nghiệp thường chuyển sang **PXE boot** (khởi động qua mạng, không cần USB vật lý) kết hợp Kickstart/Autoinstall, cho phép cài đặt hàng loạt máy chủ vật lý cùng lúc không cần USB. PXE nằm ngoài phạm vi module này nhưng được nhắc tới để định hướng học tiếp khi làm việc với phần cứng thật quy mô lớn.

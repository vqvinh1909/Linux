---
title: "04 - Commands"
module: 01
tags: [linux, sysadmin, module-01, commands, lsmod, sysctl, dmesg]
---

# 04 — Command: Kernel Module và Tham số Kernel

## `lsmod` — Liệt kê kernel module đang nạp

### Nguyên lý

`lsmod` thực chất chỉ đọc và định dạng lại nội dung của `/proc/modules` (chính là ứng dụng thực tế của procfs vừa học ở [[03-Architecture]]) — bản thân `lsmod` không có logic phức tạp, nó là một wrapper trình bày dễ đọc hơn cho con người.

### Examples

```bash
lsmod
```

```
Module                  Size  Used by
nvidia_drm             77824  4
nvidia_modeset       1204224  10 nvidia_drm
xt_conntrack           16384  3
```

Cột `Used by` cho biết module khác đang phụ thuộc vào module này — **thông tin quan trọng khi cần gỡ module** (xem phần Troubleshooting).

### Best Practice

- Trước khi gỡ bất kỳ module nào, luôn `lsmod | grep <tên_module>` để kiểm tra cột `Used by` — gỡ một module đang được module khác phụ thuộc sẽ thất bại (đúng thiết kế an toàn), nhưng hiểu rõ phụ thuộc giúp bạn xử lý đúng thứ tự.

## `modprobe` — Nạp/gỡ module kèm xử lý phụ thuộc (khuyến nghị dùng thay vì insmod/rmmod trực tiếp)

### Nguyên lý

Khác với `insmod` (nạp thẳng một file `.ko` cụ thể, không tự xử lý phụ thuộc), `modprobe` đọc thông tin phụ thuộc giữa các module (từ `modules.dep`, được sinh bởi lệnh `depmod`) và **tự động nạp mọi module phụ thuộc theo đúng thứ tự** trước khi nạp module đích. Đây là công cụ chuẩn dùng trong thực tế; `insmod`/`rmmod` chủ yếu dùng khi debug module tự biên dịch, chưa có trong hệ thống quản lý phụ thuộc.

### Parameters

| Cờ | Ý nghĩa |
|---|---|
| (không cờ) `modprobe <module>` | Nạp module kèm mọi phụ thuộc |
| `-r` | Gỡ module (remove) kèm gỡ các phụ thuộc không còn dùng bởi module khác |
| `-n -v` | Chỉ hiển thị (dry-run) những gì sẽ xảy ra mà không thực sự nạp — an toàn để kiểm tra trước |

### Examples

```bash
# Nạp module loop (dùng để mount file .iso như một thiết bị block)
sudo modprobe loop

# Kiểm tra đã nạp thành công
lsmod | grep loop

# Gỡ module khi không còn cần
sudo modprobe -r loop
```

### Enterprise Usage

Trong triển khai server, `modprobe` thường xuất hiện trong script provisioning để đảm bảo các module cần thiết (ví dụ module liên quan RAID phần mềm, module filesystem đặc biệt) được nạp sẵn trước khi dịch vụ khởi động, đặc biệt trên các bản distro tối giản (minimal install) không tự động nạp mọi module.

### Troubleshooting

- **Triệu chứng:** `modprobe: FATAL: Module <tên> not found in directory /lib/modules/$(uname -r)`.
  - **Nguyên nhân:** Module này được build cho kernel version khác với kernel đang chạy (module kernel gắn chặt với version — đã học nguyên lý ở [[02-Theory]]: module chạy chung không gian địa chỉ kernel space nên phải khớp chính xác kernel đang chạy).
  - **Kiểm tra:** `uname -r` (đã học ở Module 00) so với thư mục module thực tế có trong `/lib/modules/`.
  - **Khắc phục:** Cài lại module đúng cho kernel hiện tại, hoặc build lại module từ source nếu là driver bên thứ ba (out-of-tree).
- **Triệu chứng:** `modprobe -r <module>` báo lỗi "Module is in use".
  - **Kiểm tra:** `lsmod | grep <module>`, xem cột `Used by` để biết module/tiến trình nào đang phụ thuộc.
  - **Khắc phục:** Dừng dịch vụ đang dùng module đó trước, hoặc gỡ các module phụ thuộc theo đúng thứ tự ngược lại với thứ tự nạp.

## `sysctl` — Đọc và ghi tham số kernel qua /proc/sys

### Nguyên lý

`sysctl` là giao diện dòng lệnh cho không gian tên `/proc/sys/` đã nhắc ở [[03-Architecture]]. Về bản chất, `sysctl -w <key>=<value>` chỉ đơn giản là ghi một giá trị text vào file tương ứng trong `/proc/sys/` (ví dụ `sysctl -w net.ipv4.ip_forward=1` tương đương `echo 1 > /proc/sys/net/ipv4/ip_forward`), nhưng `sysctl` an toàn hơn vì có kiểm tra cú pháp và hỗ trợ đọc cấu hình hàng loạt từ file.

### Parameters

| Cờ | Ý nghĩa |
|---|---|
| `sysctl <key>` | Đọc giá trị hiện tại |
| `sysctl -w <key>=<value>` | Ghi giá trị mới — **chỉ áp dụng tạm thời, mất khi reboot** |
| `sysctl -a` | Liệt kê toàn bộ tham số kernel hiện có |
| `sysctl -p [file]` | Áp dụng cấu hình từ file (mặc định `/etc/sysctl.conf`) |

### Examples

```bash
# Đọc giá trị hiện tại của một tham số
sysctl net.ipv4.ip_forward

# Thay đổi tạm thời (mất sau reboot)
sudo sysctl -w net.ipv4.ip_forward=1

# Thay đổi VĨNH VIỄN — thêm dòng vào file cấu hình rồi áp dụng
echo "net.ipv4.ip_forward=1" | sudo tee -a /etc/sysctl.d/99-custom.conf
sudo sysctl -p /etc/sysctl.d/99-custom.conf
```

> [!warning] Phân biệt thay đổi tạm thời và vĩnh viễn
> Đây là nhầm lẫn cực kỳ phổ biến ở người mới: `sysctl -w` chỉ thay đổi giá trị đang chạy trong RAM (runtime), **không** ghi lại vào file cấu hình. Nếu chỉ dùng `-w` rồi reboot server, mọi thay đổi sẽ mất — đây là nguyên nhân phổ biến của lỗi "tôi đã sửa rồi mà sao reboot xong lại mất".

### Enterprise Usage

Tinh chỉnh `sysctl` là công việc rất phổ biến khi chuẩn bị server production cho khối lượng tải lớn, ví dụ: tăng `net.core.somaxconn` (kích thước hàng đợi kết nối TCP đang chờ) cho web server nhận nhiều kết nối đồng thời, hoặc điều chỉnh `vm.swappiness` (mức độ kernel ưu tiên dùng swap) cho database server cần ưu tiên giữ dữ liệu trong RAM. Chi tiết thực hành tuning sâu hơn ở Module 24 (Performance).

### Security Notes

- `net.ipv4.ip_forward=1` biến máy chủ thành một router có khả năng chuyển tiếp gói tin giữa các network interface — bật nhầm tham số này trên một máy không có chủ đích làm router có thể tạo lỗ hổng định tuyến ngoài ý muốn trong mạng nội bộ doanh nghiệp.
- Không phải mọi tham số `/proc/sys/` đều ghi được bởi user thường — phần lớn yêu cầu quyền root, đúng theo nguyên tắc Least Privilege đã nhắc ở Module 00.

## `dmesg` — Đọc kernel ring buffer

### Nguyên lý

Kernel duy trì một vùng đệm bộ nhớ có kích thước cố định gọi là **kernel ring buffer**, nơi mọi thông điệp log cấp kernel (phát hiện phần cứng lúc boot, lỗi driver, cảnh báo bộ nhớ...) được ghi vào. `dmesg` đọc và hiển thị nội dung vùng đệm này. Vì đây là "ring" buffer (bộ đệm vòng), khi đầy, thông điệp cũ nhất sẽ bị ghi đè bởi thông điệp mới — đây là lý do trên hệ thống chạy lâu, sự kiện boot ban đầu có thể không còn thấy trong `dmesg` nữa (khi đó cần xem log đã được `journald`/`rsyslog` lưu lại lâu dài — học ở Module 14).

### Examples

```bash
# Xem toàn bộ ring buffer kèm timestamp dễ đọc
dmesg -T

# Chỉ xem thông điệp mức lỗi trở lên — hữu ích khi tìm nguyên nhân sự cố phần cứng
dmesg --level=err,crit,alert,emerg

# Theo dõi thông điệp mới theo thời gian thực (tương tự tail -f)
dmesg -w
```

### Troubleshooting

- **Triệu chứng:** Thiết bị USB/ổ đĩa mới cắm vào không được hệ thống nhận diện.
  - **Kiểm tra:** Chạy `dmesg -w` rồi cắm lại thiết bị, quan sát thông điệp kernel xuất hiện ngay lúc đó (kernel luôn ghi log khi phát hiện thiết bị mới ở tầng USB/PCI, dù driver có nạp thành công hay không).
  - **Khắc phục:** Nếu `dmesg` cho thấy kernel nhận diện thiết bị nhưng không tìm được driver phù hợp, cần cài đặt driver tương ứng; nếu `dmesg` không có gì xuất hiện, vấn đề nằm ở tầng phần cứng/kết nối vật lý, không phải phần mềm.

## Đọc `/proc` và `/sys` trực tiếp (không phải lệnh riêng — nhắc lại cách dùng đúng)

```bash
# Số lượng CPU core logic
grep -c ^processor /proc/cpuinfo

# Tổng RAM và RAM khả dụng
cat /proc/meminfo | head -3

# Danh sách network interface hiện có
ls /sys/class/net/

# Kiểm tra trạng thái link (up/down) của một interface cụ thể
cat /sys/class/net/eth0/operstate
```

> [!tip] Kỹ năng nền cho các module sau
> Nhóm lệnh đọc `/proc`/`/sys` trực tiếp ở trên sẽ được dùng lại liên tục: Module 11 (Process Management) dựa nhiều vào `/proc/[PID]/`, Module 15 (Networking) dùng `/sys/class/net/`, Module 24 (Performance) dựa gần như hoàn toàn vào `/proc/meminfo`, `/proc/stat`.

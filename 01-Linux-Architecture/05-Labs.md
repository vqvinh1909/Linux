---
title: "05 - Labs"
module: 01
tags: [linux, sysadmin, module-01, labs]
---

# 05 — Labs

> [!info] Yêu cầu môi trường
> Lab 1–3 chạy được trên bất kỳ máy Linux thật/WSL nào có sẵn. Nếu chưa có, hoàn thành [[../02-Virtualization-Lab-Setup/README|Module 02]] trước rồi quay lại. Lab Enterprise cần quyền `sudo`.

## Lab 1 — Beginner: Khảo sát /proc (Mini Project của module)

**Mục tiêu:** Áp dụng kiến thức procfs ở [[03-Architecture]] để tự lập một báo cáo phần cứng/hệ thống hoàn toàn từ `/proc`, không dùng bất kỳ công cụ giám sát chuyên biệt nào.

**Các bước:**

1. `cat /proc/cpuinfo` — ghi lại: số CPU core logic (`grep -c ^processor /proc/cpuinfo`), model name.
2. `cat /proc/meminfo` — ghi lại: `MemTotal`, `MemFree`, `MemAvailable`, `SwapTotal`.
3. `cat /proc/version` — ghi lại kernel version và trình biên dịch dùng để build kernel.
4. Chọn PID của chính shell bạn đang dùng (`echo $$`), sau đó khảo sát `/proc/$$/status` — ghi lại: tên tiến trình, PPID (tiến trình cha), trạng thái.

**Kết quả cần đạt:** Một báo cáo ánh xạ đầy đủ thông tin phần cứng/hệ thống của máy đang dùng, hoàn toàn lấy từ `/proc` — đây chính là Mini Project được định nghĩa trong Master TOC cho module này.

## Lab 2 — Intermediate: Khảo sát /sys và quản lý kernel module

**Mục tiêu:** Thực hành phân biệt `/proc` và `/sys`, và thao tác an toàn với kernel module.

**Các bước:**

1. `ls /sys/class/net/` — liệt kê mọi network interface, so sánh với kết quả sẽ học đầy đủ ở Module 15.
2. `lsmod | head -10` — quan sát cột `Used by` của ít nhất 3 module, giải thích ý nghĩa phụ thuộc.
3. Nạp thử module `loop` (an toàn, có sẵn trong hầu hết kernel): `sudo modprobe loop`, xác nhận bằng `lsmod | grep loop`, sau đó gỡ lại: `sudo modprobe -r loop`.
4. Dùng `modprobe -n -v loop` trước khi nạp thật ở bước 3, để quan sát chế độ dry-run báo trước điều gì sẽ xảy ra.

**Kết quả cần đạt:** Hiểu rõ và giải thích được sự khác biệt vai trò /proc vs /sys, và thực hiện thành công một chu trình nạp/kiểm tra/gỡ module an toàn.

## Lab 3 — Advanced: Quan sát system call bằng strace

**Mục tiêu:** Nhìn thấy trực tiếp cơ chế system call đã học ở [[02-Theory]] bằng công cụ thật (giới thiệu sớm — học sâu ở Module 25).

**Các bước:**

1. Cài `strace` nếu chưa có (`sudo apt install strace` trên Debian/Ubuntu, `sudo dnf install strace` trên RHEL-family).
2. Chạy: `strace -c ls /tmp` — quan sát bảng thống kê số lần gọi mỗi syscall.
3. Chạy: `strace cat /proc/version` — quan sát trực tiếp các syscall `openat()`, `read()`, `close()` xuất hiện đúng như trình tự đã học ở sơ đồ sequence diagram trong [[02-Theory]].
4. Ghi lại: syscall nào xuất hiện ngay sau khi chương trình mở file, syscall nào xuất hiện khi chương trình đọc nội dung.

**Kết quả cần đạt:** Đối chiếu được lý thuyết (sequence diagram syscall) với bằng chứng thực tế quan sát qua `strace`, không còn xem cơ chế syscall là khái niệm trừu tượng.

## Lab 4 — Enterprise: Kernel Tuning cho một Server Vai trò Cụ thể (single-host)

> [!note] Vì sao Enterprise Lab ở đây là single-host, không phải multi-VM
> Theo ghi chú tự kiểm tra (xem quy tắc), lab enterprise chỉ có giá trị thật khi phản ánh đúng công việc thực tế. Ở giai đoạn này người học chưa có kỹ năng networking/storage đa máy (sẽ học từ Module 15 trở đi), nhưng **kernel tuning bằng sysctl trên một server đơn** đã là công việc enterprise thật sự phổ biến — nên được đưa vào ở đây thay vì chờ tới Module 28.

**Tình huống:** Bạn được giao chuẩn bị một VM đóng vai trò web server dự kiến nhận số lượng kết nối đồng thời lớn.

**Yêu cầu:**

1. Đọc giá trị hiện tại của `net.core.somaxconn` bằng `sysctl`.
2. Tạo file cấu hình vĩnh viễn `/etc/sysctl.d/99-webserver-tuning.conf`, thêm tham số tăng `net.core.somaxconn` lên một giá trị hợp lý hơn mặc định (tra cứu tài liệu chính thức của web server dự kiến dùng — ví dụ Nginx — để biết giá trị khuyến nghị, không tự đặt số tùy tiện).
3. Áp dụng bằng `sudo sysctl -p /etc/sysctl.d/99-webserver-tuning.conf`.
4. Xác nhận thay đổi có hiệu lực bằng `sysctl net.core.somaxconn`, và xác nhận thay đổi **sẽ tồn tại sau reboot** (giải thích lý do dựa trên phần cảnh báo "tạm thời vs vĩnh viễn" ở [[04-Commands]]).

**Kết quả cần đạt:** Một file cấu hình sysctl production-ready, có chú thích rõ lý do từng tham số, lưu vào [[scripts/README|scripts/]] của module để tái sử dụng cho Module 24 (Performance Tuning).

---
title: "07 - Interview Questions"
module: 01
tags: [linux, sysadmin, module-01, interview]
---

# 07 — Câu hỏi phỏng vấn

## Câu hỏi Junior

1. **Kernel space và user space khác nhau như thế nào?**
   *Đáp án tham khảo:* Kernel space (Ring 0) là nơi kernel chạy với toàn quyền truy cập phần cứng. User space (Ring 3) là nơi mọi chương trình thông thường chạy, bị giới hạn quyền, phải gọi system call để yêu cầu kernel thực hiện thao tác cần quyền cao.

2. **System call là gì?**
   *Đáp án tham khảo:* Là cơ chế duy nhất để một chương trình user space yêu cầu kernel thực hiện một thao tác (mở file, đọc mạng, tạo tiến trình...), thực hiện qua một lệnh CPU đặc biệt chuyển từ Ring 3 sang Ring 0 một cách có kiểm soát.

3. **`/proc` là gì, nó có phải thư mục thật trên đĩa không?**
   *Đáp án tham khảo:* `/proc` là virtual filesystem (procfs), nội dung được kernel sinh ra động tại thời điểm đọc, không lưu trữ thật trên đĩa, phản ánh trạng thái sống của kernel/tiến trình.

4. **Nêu lệnh để xem danh sách kernel module đang được nạp.**
   *Đáp án tham khảo:* `lsmod` (thực chất đọc `/proc/modules`).

5. **Khác biệt giữa `modprobe` và `insmod` là gì?**
   *Đáp án tham khảo:* `insmod` nạp thẳng một file `.ko` cụ thể, không tự xử lý phụ thuộc. `modprobe` tự động xử lý và nạp mọi module phụ thuộc theo đúng thứ tự, là công cụ nên dùng trong hầu hết trường hợp thực tế.

## Câu hỏi Mid-level

6. **Linux thuộc kiến trúc kernel nào (monolithic/microkernel/hybrid)? Giải thích đánh đổi của kiến trúc đó.**
   *Đáp án tham khảo:* Linux là monolithic kernel — driver và dịch vụ hệ thống chạy chung không gian địa chỉ kernel space, cho hiệu năng cao (gọi hàm trực tiếp, không cần IPC) nhưng cô lập lỗi kém hơn microkernel (một driver lỗi có thể gây kernel panic toàn hệ thống).

7. **`sysctl -w net.ipv4.ip_forward=1` và việc thêm dòng tương ứng vào `/etc/sysctl.d/` khác nhau như thế nào?**
   *Đáp án tham khảo:* `sysctl -w` chỉ thay đổi giá trị runtime trong RAM, mất khi reboot. Ghi vào file trong `/etc/sysctl.d/` và áp dụng bằng `sysctl -p` mới là thay đổi vĩnh viễn, tồn tại qua các lần khởi động lại.

8. **Phân biệt `/proc` và `/sys` — vì sao Linux có cả hai thay vì chỉ một?**
   *Đáp án tham khảo:* `/proc` ra đời trước, ban đầu tập trung thông tin tiến trình, mở rộng thiếu nhất quán theo thời gian. `/sys` ra đời từ kernel 2.6, thiết kế có chủ đích để biểu diễn mô hình thiết bị (device model) một cách nhất quán, là nguồn dữ liệu chính cho udev.

## Câu hỏi thực chiến

9. **Bạn cần gỡ một kernel module nhưng `modprobe -r` báo lỗi "Module is in use" dù không thấy tiến trình nào rõ ràng đang dùng nó. Bạn xử lý thế nào?**
   *Đáp án tham khảo:* Chạy `lsmod | grep <module>` để xem cột `Used by` — thường sẽ thấy một module khác đang phụ thuộc vào nó (không nhất thiết là tiến trình user space). Gỡ các module phụ thuộc trước theo đúng thứ tự ngược lại với thứ tự nạp, rồi mới gỡ module gốc.

10. **Một web server production báo lỗi từ chối kết nối khi lượng truy cập tăng đột biến, dù CPU/RAM còn dư. Bạn nghi ngờ giới hạn kernel nào cần kiểm tra trước, và kiểm tra bằng lệnh gì?**
    *Đáp án tham khảo:* Nghi ngờ `net.core.somaxconn` (kích thước hàng đợi kết nối TCP đang chờ xử lý) quá thấp so với tải thực tế. Kiểm tra bằng `sysctl net.core.somaxconn`; nếu thấp, tăng giá trị này qua file `/etc/sysctl.d/` và áp dụng bằng `sysctl -p`, đồng thời đối chiếu với tài liệu khuyến nghị của phần mềm web server đang dùng trước khi đặt giá trị cụ thể.

11. **Giải thích vì sao không nên truyền mật khẩu qua tham số dòng lệnh khi khởi động một dịch vụ trên server dùng chung nhiều người.**
    *Đáp án tham khảo:* Bất kỳ user nào có quyền đọc `/proc/[PID]/cmdline` của tiến trình đó đều có thể nhìn thấy toàn bộ tham số dòng lệnh, bao gồm mật khẩu nếu truyền theo cách đó — đây là rủi ro bảo mật thực tế xuất phát trực tiếp từ cơ chế procfs đã học.

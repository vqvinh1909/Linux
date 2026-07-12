---
title: "07 - Interview Questions"
module: 00
tags: [linux, sysadmin, module-00, interview]
---

# 07 — Câu hỏi phỏng vấn

> [!note] Cách dùng file này
> Đây là ngân hàng câu hỏi tham khảo cho module này, tách riêng khỏi phần nội dung kỹ thuật thuần túy (02–06). Khi ôn tập, hãy tự trả lời trước khi xem đáp án tham khảo.

## Câu hỏi Junior

1. **Sự khác biệt giữa Linux kernel và một bản phân phối Linux (distro) là gì?**
   *Đáp án tham khảo:* Linux kernel là nhân hệ điều hành do Linus Torvalds khởi tạo năm 1991, chỉ quản lý phần cứng, tiến trình, bộ nhớ, filesystem ở mức thấp. Distro là một gói hoàn chỉnh gồm kernel + công cụ GNU userland + package manager + trình cài đặt, do một tổ chức đóng gói (ví dụ Ubuntu, RHEL).

2. **GNU là gì và nó liên quan gì đến Linux?**
   *Đáp án tham khảo:* GNU là dự án phần mềm tự do khởi xướng bởi Richard Stallman năm 1983, cung cấp phần lớn công cụ userland (bash, coreutils, glibc, gcc) mà một hệ thống Linux cần để trở thành hệ điều hành hoàn chỉnh. Vì vậy tên gọi kỹ thuật chính xác là GNU/Linux.

3. **Kể tên ít nhất 3 bản phân phối thuộc RHEL family và giải thích mối quan hệ giữa chúng.**
   *Đáp án tham khảo:* RHEL, Rocky Linux, AlmaLinux. Rocky Linux và AlmaLinux là các bản rebuild miễn phí, tương thích nhị phân với RHEL, ra đời sau khi CentOS chuyển sang mô hình CentOS Stream năm 2020.

4. **Package manager của Ubuntu và của RHEL/Rocky khác nhau như thế nào?**
   *Đáp án tham khảo:* Ubuntu (Debian family) dùng APT quản lý gói .deb (tầng thấp là DPKG). RHEL/Rocky (RHEL family) dùng DNF quản lý gói .rpm.

5. **Làm sao để biết một máy chủ Linux đang chạy distro gì và kernel version nào?**
   *Đáp án tham khảo:* Dùng `cat /etc/os-release` để biết distro/version, dùng `uname -a` hoặc `uname -r` để biết kernel release.

## Câu hỏi Mid-level

6. **Vì sao Linux không được gọi chính thức là "UNIX"?**
   *Đáp án tham khảo:* "UNIX®" là thương hiệu được The Open Group chứng nhận qua bộ kiểm thử tuân thủ Single UNIX Specification. Linux tương thích hành vi và phần lớn chuẩn POSIX nhưng chưa từng trải qua chứng nhận thương hiệu này, nên gọi chính xác là "Unix-like".

7. **Giải thích nguyên tắc "Everything is a file" và cho một ví dụ thực tế thể hiện nguyên tắc này.**
   *Đáp án tham khảo:* Trong Linux, thiết bị phần cứng, tiến trình, thông tin kernel đều được biểu diễn dưới dạng file có thể thao tác bằng công cụ thông thường. Ví dụ: `cat /proc/cpuinfo` đọc thông tin CPU giống hệt đọc một file văn bản, dù CPU là phần cứng chứ không phải "file" theo nghĩa thông thường.

8. **Vì sao một tổ chức có thể chọn RHEL (trả phí) thay vì Rocky Linux (miễn phí) dù cả hai tương thích nhị phân với nhau?**
   *Đáp án tham khảo:* Vì RHEL đi kèm hỗ trợ kỹ thuật chính thức từ Red Hat và SLA (Service Level Agreement) — quan trọng với hệ thống cần cam kết thời gian phản hồi khi có sự cố hoặc yêu cầu tuân thủ (compliance) đòi hỏi nhà cung cấp có hỗ trợ chính thức, không chỉ đơn thuần vì lý do kỹ thuật.

## Câu hỏi thực chiến

9. **Bạn được bàn giao SSH access vào một server production không có tài liệu. Nêu 3 lệnh đầu tiên bạn sẽ chạy và giải thích lý do.**
   *Đáp án tham khảo:* `cat /etc/os-release` (xác định distro/version để biết package manager và quy ước cấu hình), `uname -a` (xác định kernel release và kiến trúc CPU để tránh áp dụng nhầm hướng dẫn hoặc cài sai driver/binary), `hostnamectl` (xác nhận nhanh có phải máy ảo không và tổng quan hệ thống). Lý do chung: không thể an toàn thực hiện thay đổi trên một hệ thống mà mình chưa xác định rõ.

10. **Một đồng nghiệp copy nguyên hướng dẫn cài đặt viết cho Ubuntu và chạy trên một máy Rocky Linux, gặp lỗi "apt: command not found". Hãy giải thích nguyên nhân và hướng khắc phục đúng.**
    *Đáp án tham khảo:* Nguyên nhân: Rocky Linux thuộc RHEL family, không có APT — package manager tương ứng là DNF. Khắc phục: xác định lại package manager đúng theo distro family bằng `cat /etc/os-release` (kiểm tra `ID`/`ID_LIKE`), sau đó dùng lệnh DNF tương đương (ví dụ `dnf install <package>` thay vì `apt install <package>`; ánh xạ lệnh cụ thể sẽ học đầy đủ ở Module 12).

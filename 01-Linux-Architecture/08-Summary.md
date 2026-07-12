---
title: "08 - Summary"
module: 01
tags: [linux, sysadmin, module-01, summary]
next: "[[../02-Virtualization-Lab-Setup/README|Module 02 - Virtualization & Lab Setup]]"
---

# 08 — Tổng kết Module 01

## Key Takeaways

- Ranh giới **kernel space (Ring 0) / user space (Ring 3)** là cơ chế bảo vệ dựa trên phần cứng CPU (privilege ring), kết hợp với **MMU** để cô lập bộ nhớ giữa các tiến trình — nền tảng của mọi khái niệm bảo mật/ổn định hệ thống sẽ học sau này.
- Linux là **monolithic kernel**: driver và dịch vụ hệ thống chạy chung không gian địa chỉ kernel space — hiệu năng cao nhưng cô lập lỗi kém hơn microkernel. **Loadable Kernel Module (LKM)** cho phép nạp/gỡ driver động mà không cần biên dịch lại kernel, nhưng module vẫn chạy ở Ring 0 như lõi kernel.
- **System call** là cơ chế duy nhất để user space giao tiếp với kernel, thực hiện qua glibc wrapper → chuyển Ring → tra syscall table → thực thi → trả kết quả.
- **`/proc`** và **`/sys`** là virtual filesystem, nội dung sinh động tại thời điểm đọc, không tốn dung lượng đĩa thật — `/proc` thiên về thông tin tiến trình/kernel, `/sys` thiên về mô hình thiết bị (device model), phục vụ udev.
- Bộ lệnh cốt lõi: `lsmod`, `modprobe`/`modprobe -r`, `sysctl`/`sysctl -w`/`sysctl -p`, `dmesg`. Ghi nhớ: `sysctl -w` chỉ là thay đổi tạm thời.

## Liên kết kiến thức

- Cơ chế system call sẽ được quan sát trực tiếp bằng `strace` ở **Module 25 — Advanced Troubleshooting**.
- `/proc/[PID]/` sẽ là công cụ chính ở **Module 11 — Process Management**.
- `sysctl` và `/proc/sys/` sẽ được dùng sâu ở **Module 24 — Performance Monitoring & Tuning**.
- `/sys/class/net/` sẽ được dùng lại ở **Module 15 — Networking Fundamentals**.
- Kernel module liên quan trực tiếp tới **Module 06 — Package Management** (khi cài driver qua package) và **Module 19 — Storage** (module filesystem).

## Điều kiện hoàn thành module

- [ ] Hoàn thành Lab 1–3 (Beginner, Intermediate, Advanced) ở [[05-Labs]].
- [ ] Hoàn thành Lab 4 Enterprise (kernel tuning sysctl), lưu file cấu hình vào `scripts/`.
- [ ] Tự trả lời được toàn bộ câu hỏi Junior ở [[07-Interview]] mà không cần xem lại tài liệu.
- [ ] Vẽ lại được (không cần nhìn tài liệu) sơ đồ trình tự system call từ [[02-Theory]] bằng lời của chính mình.

---

**Module tiếp theo:** [[../02-Virtualization-Lab-Setup/README|Module 02 — Virtualization & Lab Setup]]

---
title: "08 - Summary"
module: 00
tags: [linux, sysadmin, module-00, summary]
next: "[[../01-Linux-Architecture/README|Module 01 - Linux Architecture]]"
---

# 08 — Tổng kết Module 00

## Key Takeaways

- **Unix (1969)** thiết lập triết lý và cấu trúc mà Linux kế thừa; **GNU (1983)** xây dựng gần như toàn bộ công cụ userland tự do; **Linux kernel (1991)** của Linus Torvalds lấp mảnh ghép còn thiếu. Tên gọi kỹ thuật chính xác là **GNU/Linux**.
- Bốn khái niệm phải phân biệt rõ: **Unix, GNU, Linux kernel, Distro** — nhầm lẫn giữa các khái niệm này dẫn tới sai lầm thực tế (áp dụng nhầm hướng dẫn, chọn sai package manager).
- Linux kernel dùng giấy phép **GPLv2** (copyleft) — ảnh hưởng trực tiếp tới mô hình kinh doanh của các distro thương mại và các bản rebuild miễn phí.
- Triết lý thiết kế cốt lõi: **everything is a file**, **công cụ nhỏ làm tốt một việc**, **plain text làm giao diện phổ quát**, **tin tưởng người dùng quyền cao** — những nguyên tắc này sẽ xuất hiện xuyên suốt toàn bộ giáo trình.
- Ba họ distro chính cần nhớ: **Debian family** (Debian, Ubuntu — APT/.deb), **RHEL family** (RHEL, Rocky Linux, AlmaLinux — DNF/.rpm), **SUSE family** (openSUSE, SLES — Zypper/.rpm).
- Bộ lệnh nhận diện hệ thống bắt buộc thuộc lòng: `uname -a`, `cat /etc/os-release`, `hostnamectl`.

## Liên kết kiến thức

- Kiến trúc phân lớp giới thiệu sơ ở [[03-Architecture]] sẽ được đào sâu ở **Module 01 — Linux Architecture** (kernel space/user space, system call, /proc, /sys).
- Khái niệm "init" và PID 1 được nhắc tới nhưng chưa giải thích chi tiết — sẽ học ở **Module 04 — Boot Process**, và đào sâu toàn diện ở **Module 13 — systemd In-Depth**.
- Triết lý "công cụ nhỏ kết hợp qua pipe" sẽ được thực hành trực tiếp ở **Module 07 — Text Processing Tools**.
- Phân loại distro family sẽ được dùng lại liên tục, đặc biệt ở **Module 03 — Linux Installation** và **Module 12 — Package Management**.

## Điều kiện hoàn thành module

Trước khi chuyển sang Module 01, người học cần:

- [ ] Hoàn thành Lab 1 và Lab 2 ở [[05-Labs]].
- [ ] Tự trả lời được toàn bộ câu hỏi Junior ở [[07-Interview]] mà không cần xem lại tài liệu.
- [ ] Giải thích được cho người khác (bằng lời của chính mình, không học thuộc) sự khác biệt giữa Unix, GNU, Linux kernel và distro.

---

**Module tiếp theo:** [[../01-Linux-Architecture/README|Module 01 — Linux Architecture]]

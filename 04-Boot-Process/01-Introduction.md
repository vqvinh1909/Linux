---
title: "01 - Introduction"
module: 04
tags: [linux, sysadmin, module-04, introduction]
---

# 01 — Giới thiệu

## Giới thiệu

Ở Module 00, bạn đã thấy sơ lược trình tự boot (BIOS → GRUB → kernel → init). Ở Module 03, bạn đã thấy installer ghi bootloader vào MBR hoặc ESP nhưng chưa hiểu chi tiết chuyện gì xảy ra sau đó. Module này lấp đầy khoảng trống đó — đây là kiến thức **bắt buộc** để xử lý một trong những loại sự cố đáng sợ nhất với người mới: **server không boot lên được**.

Không hiểu boot process, một lỗi GRUB đơn giản (thường sửa được trong 5 phút) có thể khiến bạn nghĩ phải cài lại toàn bộ hệ thống — mất dữ liệu, mất thời gian, và trong môi trường doanh nghiệp là một sự cố nghiêm trọng có thể ảnh hưởng SLA.

## Mục tiêu học tập

Xem danh sách đầy đủ ở [[README]]. Tóm tắt: hiểu toàn bộ trình tự boot, cấu trúc MBR/GPT, vai trò GRUB2/initramfs, PID 1 và systemd ở mức giới thiệu, và biết xử lý sự cố boot cơ bản.

## Kiến thức nền cần có trước

- Đã hoàn thành [[../03-Linux-Installation/README|Module 03]]: có ít nhất một VM đã cài Linux hoàn chỉnh để thực hành Lab.
- Đã hiểu khái niệm kernel space/user space từ [[../01-Linux-Architecture/README|Module 01]] — sẽ liên hệ khi giải thích lúc nào kernel "tiếp quản" từ bootloader.

> [!warning] Lab của module này có thể khiến VM tạm thời không boot được (đúng chủ đích)
> Một số Lab yêu cầu cố ý làm hỏng cấu hình GRUB để thực hành sửa lỗi. Khuyến nghị: thực hành trên một VM snapshot trước (VirtualBox/VMware đều hỗ trợ chụp snapshot — liên hệ Module 02), để có thể quay lại trạng thái ban đầu nếu sửa không thành công thay vì phải cài lại từ đầu.

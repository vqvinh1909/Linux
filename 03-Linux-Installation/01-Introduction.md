---
title: "01 - Introduction"
module: 03
tags: [linux, sysadmin, module-03, introduction]
---

# 01 — Giới thiệu

## Giới thiệu

Ở Module 02, bạn đã dùng Vagrant để có VM chạy Ubuntu chỉ trong vài phút — tiện lợi, nhưng Vagrant đã **âm thầm bỏ qua toàn bộ quá trình cài đặt** (box tải về đã là một hệ điều hành cài sẵn). Với vai trò sysadmin thực thụ, bạn sẽ không phải lúc nào cũng có sẵn box dựng trước: máy chủ vật lý mới giao tới, một VM cần distro không có box sẵn, hoặc một tổ chức yêu cầu quy trình cài đặt chuẩn hóa riêng theo chính sách bảo mật nội bộ — tất cả đều cần bạn tự tay trải qua (hoặc tự động hóa) quy trình cài đặt thật.

Module này quay lại một bước, cài đặt Linux **từ ISO thật**, để hiểu chính xác trình cài đặt đang làm gì trên đĩa, sau đó giới thiệu cách các tổ chức lớn không cài đặt thủ công 100 máy chủ mà dùng cấu hình cài đặt tự động (Kickstart/Autoinstall).

## Mục tiêu học tập

Xem danh sách đầy đủ ở [[README]]. Tóm tắt: hiểu quy trình cài đặt, MBR/GPT, filesystem mặc định theo distro, cài thành công 2 distro (Ubuntu + Rocky/AlmaLinux), hiểu unattended install.

## Kiến thức nền cần có trước

- Đã hoàn thành [[../02-Virtualization-Lab-Setup/README|Module 02]]: có hypervisor hoạt động, biết tạo VM.
- Đã tải sẵn ISO của: Ubuntu Server (ubuntu.com/download/server), Rocky Linux hoặc AlmaLinux (rockylinux.org/download hoặc almalinux.org) — tải trước khi bắt đầu Lab để tránh chờ đợi giữa chừng.

> [!warning] Không dùng lại Vagrant cho module này
> Các Lab trong module này yêu cầu tạo **VM trống mới** qua giao diện hypervisor (hoặc `VBoxManage createvm`), gắn file ISO, và tự tay trải qua trình cài đặt — đây là mục đích cốt lõi của module. Dùng Vagrant ở đây sẽ bỏ lỡ toàn bộ nội dung cần học.

---
title: "01 - Introduction"
module: 01
tags: [linux, sysadmin, module-01, introduction]
---

# 01 — Giới thiệu

## Giới thiệu

Ở Module 00, chúng ta đã nhìn kiến trúc Linux ở mức "bức tranh tổng quan": hardware → kernel → thư viện → shell → ứng dụng. Module này mở lớp vỏ đó ra và trả lời câu hỏi mà bất kỳ sysadmin nào sớm muộn cũng phải đối mặt khi debug một sự cố nghiêm trọng: **khi một lệnh hoặc chương trình chạy, chuyện gì thực sự xảy ra bên trong hệ thống, ở cấp độ kernel?**

Đây không phải kiến thức hàn lâm xa vời. Trong thực tế vận hành, rất nhiều sự cố khó (deadlock, memory leak, driver không nhận thiết bị, hiệu năng bất thường) chỉ có thể chẩn đoán đúng khi hiểu ranh giới giữa "chương trình của bạn" và "kernel", và biết cách "hỏi" kernel thông qua `/proc` và `/sys` thay vì đoán mò.

## Mục tiêu học tập

Xem danh sách đầy đủ ở [[README]]. Tóm tắt: hiểu ranh giới kernel space/user space, kiến trúc monolithic kernel của Linux, cơ chế system call, và cách khai thác `/proc`/`/sys` để quan sát hệ thống.

## Kiến thức nền cần có trước

- Đã hoàn thành [[../00-Linux-Introduction-History/README|Module 00]]: hiểu khái niệm kernel, distro, và đã thấy sơ đồ kiến trúc phân lớp.
- Hiểu khái niệm cơ bản về bộ nhớ máy tính (RAM) và CPU thực thi lệnh — không cần chuyên sâu, chỉ cần biết CPU chạy lệnh, RAM lưu dữ liệu tạm thời khi chương trình chạy.

> [!tip] Vì sao module này vẫn chưa cần máy ảo
> Module 01 vẫn là module lý thuyết nền tảng, nhưng khác Module 00, ở đây bạn **có thể** thực hành ngay trên máy Linux thật/WSL nếu có sẵn (đọc `/proc`, `/sys`), vì đây là filesystem ảo có sẵn trên mọi hệ thống Linux đang chạy, không cần cài đặt gì thêm. Nếu chưa có môi trường, hãy đợi tới [[../02-Virtualization-Lab-Setup/README|Module 02]] rồi quay lại làm Lab.

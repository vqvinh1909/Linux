---
title: "01 - Introduction"
module: 02
tags: [linux, sysadmin, module-02, introduction]
---

# 01 — Giới thiệu

## Giới thiệu

Từ Module 03 trở đi, giáo trình chuyển sang thực hành thật: cài đặt distro, cấu hình mạng, quản trị user, và rất nhiều thao tác có thể gây hỏng hệ thống nếu làm sai (xóa nhầm file, cấu hình sai firewall, format nhầm ổ đĩa). Không sysadmin chuyên nghiệp nào học và thử nghiệm trực tiếp trên hệ thống production hoặc máy tính cá nhân duy nhất của mình. Module này xây dựng **phòng lab ảo hóa** — nơi bạn có thể tạo, phá, dựng lại một hệ thống Linux bao nhiêu lần tùy ý, hoàn toàn cách ly với máy thật, không rủi ro.

Đây cũng là lúc giáo trình giới thiệu **Vagrant** — công cụ giúp việc dựng lại một VM giống hệt lần trước chỉ mất một lệnh, thay vì phải click qua lại trong giao diện hypervisor mỗi lần cần môi trường mới. Kỹ năng này sẽ được dùng lại xuyên suốt toàn bộ giáo trình, đặc biệt ở các Enterprise Lab nhiều máy từ Module 27–28.

## Mục tiêu học tập

Xem danh sách đầy đủ ở [[README]]. Tóm tắt: hiểu hypervisor Type 1/2, cài đặt được hypervisor Type 2, cấu hình network mode cơ bản, và dùng được Vagrant để dựng VM theo cách khai báo.

## Kiến thức nền cần có trước

- Đã hoàn thành [[../01-Linux-Architecture/README|Module 01]]: hiểu kernel space/user space — kiến thức này sẽ giúp hiểu tại sao ảo hóa cần hỗ trợ phần cứng đặc biệt (giải thích ở [[02-Theory]]).
- Máy tính cá nhân của bạn cần: CPU hỗ trợ ảo hóa phần cứng (hầu hết CPU Intel/AMD sản xuất sau 2010 đều hỗ trợ, nhưng có thể **đang bị tắt trong BIOS/UEFI** theo mặc định nhà sản xuất — kiểm tra ở [[05-Labs|Lab 1]]), tối thiểu 8GB RAM (khuyến nghị 16GB nếu định chạy nhiều VM cùng lúc ở các Enterprise Lab sau này), và ít nhất 60GB dung lượng đĩa trống.

> [!warning] Đây là module bắt buộc phải thực hành, không thể chỉ đọc lý thuyết
> Khác với Module 00–01, module này không có giá trị nếu chỉ đọc — toàn bộ giáo trình từ Module 03 trở đi phụ thuộc vào việc bạn có một môi trường lab hoạt động được. Dành đủ thời gian hoàn thành cài đặt trước khi sang Module 03.

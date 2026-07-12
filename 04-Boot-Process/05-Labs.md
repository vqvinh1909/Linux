---
title: "05 - Labs"
module: 04
tags: [linux, sysadmin, module-04, labs, grub, rescue]
---

# 05 — Labs

> [!warning] Chụp snapshot VM trước khi bắt đầu
> Lab 2 và 3 cố ý can thiệp vào cấu hình boot. Chụp snapshot (VirtualBox/VMware, học ở Module 02) trước khi bắt đầu để có thể quay lại nếu cần.

## Lab 1 — Beginner: Ghi lại toàn bộ trình tự boot (Mini Project của module)

**Mục tiêu:** Đây là Mini Project theo Master TOC — quan sát trực tiếp và ghi chú lại từng giai đoạn boot đã học ở [[03-Architecture]] trên chính VM của bạn.

**Các bước:**

1. Khởi động lại VM, quan sát và ghi lại: có thấy màn hình firmware (BIOS/UEFI logo) không, có thấy menu GRUB không (nếu menu ẩn, thử giữ Shift hoặc Esc lúc boot tùy hypervisor).
2. Ngay sau khi đăng nhập, chạy `journalctl -b` (học ở [[04-Commands]]), lướt từ đầu log — xác định các mốc: lúc kernel bắt đầu chạy, lúc initramfs chuyển sang root thật (tìm dòng log có "switch_root" hoặc tương tự), lúc systemd bắt đầu khởi động các service.
3. Chạy `systemctl get-default` — xác nhận target hệ thống đang boot vào.
4. Ghi lại thời gian tổng cộng bằng lệnh `systemd-analyze` (nếu có sẵn) để biết boot mất bao lâu và giai đoạn nào chiếm nhiều thời gian nhất.

**Kết quả cần đạt:** Một tài liệu ghi chú đầy đủ, có bằng chứng log thực tế (không chỉ chép lý thuyết), mô tả từng giai đoạn boot của chính VM bạn đang dùng — lưu vào [[labs/README|labs/]].

## Lab 2 — Intermediate: Cố ý làm hỏng và sửa GRUB

**Mục tiêu:** Thực hành khôi phục một lỗi GRUB phổ biến.

**Các bước:**

1. Vào file `/etc/default/grub`, backup lại bản gốc trước (`sudo cp /etc/default/grub /etc/default/grub.bak`).
2. Cố ý gây lỗi: đổi giá trị `GRUB_TIMEOUT` sang một chuỗi không hợp lệ hoặc xóa dòng cấu hình kernel mặc định, chạy lại `update-grub`/`grub2-mkconfig` (tùy distro, xem [[04-Commands]]).
3. Khởi động lại, quan sát hành vi (menu GRUB có thể hiển thị sai, hoặc kernel mặc định không đúng ý).
4. Khôi phục: khôi phục file backup, chạy lại lệnh sinh cấu hình, khởi động lại xác nhận đã đúng như ban đầu.

**Kết quả cần đạt:** Hiểu rõ mối liên hệ giữa `/etc/default/grub` và `grub.cfg`, tự tin sửa được lỗi cấu hình GRUB cơ bản mà không hoảng loạn.

## Lab 3 — Advanced: Boot vào Rescue và Emergency Target

**Mục tiêu:** Thực hành quy trình chẩn đoán khi hệ thống có vấn đề nghiêm trọng hơn.

**Các bước:**

1. Từ hệ thống đang chạy bình thường, thử chuyển ngay sang rescue target: `sudo systemctl isolate rescue.target`, quan sát các service bị dừng, đăng nhập lại bằng shell root được cung cấp.
2. Quay lại chế độ bình thường: `sudo systemctl isolate multi-user.target` (hoặc `graphical.target` nếu trước đó là chế độ đồ họa).
3. Thử tình huống nghiêm trọng hơn: chỉnh sửa `/etc/fstab` thêm một dòng mount trỏ tới thiết bị không tồn tại, khởi động lại — quan sát hệ thống tự động rơi vào `emergency.target` do lỗi mount (đây là hành vi mặc định của systemd khi một mount bắt buộc trong fstab thất bại).
4. Từ shell emergency, sửa lại `/etc/fstab` (xóa dòng sai), khởi động lại xác nhận hệ thống boot bình thường trở lại.

**Kết quả cần đạt:** Tự tin phân biệt và chủ động dùng đúng target (rescue vs emergency) tùy mức độ nghiêm trọng của sự cố, không hoảng loạn khi thấy shell tối giản không có network/dịch vụ.

## Lab 4 — Enterprise: Không áp dụng ở module này

> [!note] Vì sao không có Enterprise Lab ở đây
> Theo đúng TOC đã duyệt: kiến thức boot process là **nền tảng chẩn đoán**, được dùng lại trực tiếp khi một trong 3 VM ở Enterprise Lab Module 27–28 gặp sự cố không boot được — lúc đó kỹ năng học ở đây (rescue/emergency target, sửa GRUB, sinh lại initramfs) mới thực sự được áp dụng trong bối cảnh multi-server thật.

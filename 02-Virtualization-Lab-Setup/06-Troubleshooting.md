---
title: "06 - Troubleshooting"
module: 02
tags: [linux, sysadmin, module-02, troubleshooting, common-mistakes]
---

# 06 — Troubleshooting & Common Mistakes

## Common Mistakes

### Nhầm lẫn 1: Tưởng CPU không hỗ trợ ảo hóa vì lỗi khi tạo VM

- **Triệu chứng:** Hypervisor báo lỗi kiểu "VT-x is not available" hoặc "VT-x is disabled in the BIOS".
- **Nguyên nhân:** Trong tuyệt đại đa số trường hợp với CPU sản xuất sau 2010, đây **không phải** do CPU không hỗ trợ, mà do tính năng bị **tắt trong BIOS/UEFI** theo mặc định nhà sản xuất, hoặc đang xung đột với một hypervisor/tính năng khác đang chiếm dụng VT-x (ví dụ Windows Hyper-V/Device Guard đang bật cùng lúc với VirtualBox).
- **Kiểm tra:** Xác nhận CPU hỗ trợ bằng `egrep -c '(vmx|svm)' /proc/cpuinfo` (Linux) trước khi kết luận; trên Windows kiểm tra tính năng "Virtualization" trong Task Manager.
- **Khắc phục:** Vào BIOS/UEFI bật VT-x/AMD-V (thường ở mục Advanced/CPU Configuration); trên Windows nếu dùng VirtualBox, có thể cần tắt Hyper-V (`bcdedit /set hypervisorlaunchtype off`) vì Windows không cho hai hypervisor tranh chấp quyền truy cập VT-x cùng lúc theo cách mặc định.
- **Phòng tránh:** Kiểm tra hỗ trợ ảo hóa **trước khi** cài hypervisor, không đợi tới lúc tạo VM mới phát hiện.

### Nhầm lẫn 2: Dùng NAT rồi thắc mắc sao máy khác trong LAN không truy cập được VM

- **Triệu chứng:** VM chạy web server, nhưng máy khác trong mạng LAN không mở được trang web đó.
- **Nguyên nhân:** Network mode NAT (mặc định của nhiều hypervisor) cố ý cô lập VM khỏi LAN thật — đã giải thích ở [[02-Theory]].
- **Khắc phục:** Chuyển sang Bridged (nếu cần VM có IP thật trên LAN) hoặc cấu hình port forwarding thủ công trong NAT (chỉ forward đúng cổng cần thiết).
- **Phòng tránh:** Chọn network mode dựa trên nhu cầu thực tế ngay từ đầu, tham khảo bảng so sánh ở [[02-Theory]] trước khi tạo VM, không chọn mặc định rồi mới debug.

### Nhầm lẫn 3: `vagrant destroy` khi định dùng `vagrant halt`

- **Triệu chứng:** Mất toàn bộ dữ liệu/cấu hình đã làm trong VM sau khi chỉ định "tắt máy tạm".
- **Nguyên nhân:** Nhầm giữa hai lệnh có hành vi rất khác nhau — đã so sánh chi tiết ở [[04-Commands]].
- **Phòng tránh:** Tạo thói quen luôn `vagrant status` trước khi chạy bất kỳ lệnh nào có chữ "destroy", và không bao giờ dùng `-f` theo phản xạ.

## Tình huống chẩn đoán thực tế

**Triệu chứng:** Sau khi cài Vagrant và VirtualBox, `vagrant up` báo lỗi liên quan tới việc không tìm thấy provider phù hợp, dù VirtualBox đã cài.

**Kiểm tra:**

```bash
# Xác nhận VirtualBox thực sự cài đặt đúng và Vagrant nhận diện được
VBoxManage --version
vagrant version

# Xem provider nào Vagrant đang phát hiện được trên máy
vagrant up --provider=virtualbox --debug
```

**Nguyên nhân khả dĩ:** Version VirtualBox quá mới hoặc quá cũ so với version Vagrant đang dùng (thi thoảng có độ trễ tương thích giữa hai dự án phát triển độc lập); hoặc VirtualBox chưa cài đặt driver kernel cần thiết (trên Linux host, cần module `vboxdrv` — liên hệ trực tiếp kiến thức Loadable Kernel Module đã học ở Module 01).

**Khắc phục:** Cập nhật VirtualBox và Vagrant lên bản ổn định mới nhất tương thích nhau (kiểm tra release notes chính thức); trên Linux host, chạy `sudo modprobe vboxdrv` và kiểm tra `lsmod | grep vbox` (đã học ở [[../01-Linux-Architecture/04-Commands|Module 01]]) để xác nhận module đã nạp.

**Phòng tránh:** Sau khi cài đặt bất kỳ hypervisor nào, luôn chạy thử một VM đơn giản qua GUI trước khi chuyển sang Vagrant — giúp tách biệt vấn đề "hypervisor cài sai" khỏi vấn đề "Vagrant cấu hình sai".

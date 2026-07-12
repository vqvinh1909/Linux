---
title: "07 - Interview Questions"
module: 02
tags: [linux, sysadmin, module-02, interview]
---

# 07 — Câu hỏi phỏng vấn

## Câu hỏi Junior

1. **Hypervisor là gì?**
   *Đáp án tham khảo:* Phần mềm trung gian điều phối việc chia sẻ tài nguyên phần cứng vật lý cho nhiều máy ảo (VM), mỗi VM có CPU/RAM/disk/NIC ảo riêng.

2. **Khác biệt giữa Hypervisor Type 1 và Type 2 là gì?**
   *Đáp án tham khảo:* Type 1 (bare-metal) cài trực tiếp lên phần cứng, không cần OS host (ví dụ ESXi, KVM). Type 2 (hosted) chạy như một ứng dụng trên OS host có sẵn (ví dụ VirtualBox, VMware Workstation Pro).

3. **VT-x/AMD-V là gì?**
   *Đáp án tham khảo:* Tập lệnh mở rộng phần cứng CPU của Intel/AMD hỗ trợ ảo hóa, cho phép guest OS chạy gần tốc độ native thay vì phải giả lập từng lệnh bằng phần mềm.

4. **Nêu 3 network mode phổ biến của VM và khác biệt cơ bản.**
   *Đáp án tham khảo:* NAT (VM ra internet qua host, cô lập khỏi LAN), Bridged (VM có IP thật trên LAN), Host-only (VM chỉ giao tiếp với host và VM khác cùng chế độ, cô lập khỏi mạng ngoài).

5. **Vagrant dùng để làm gì?**
   *Đáp án tham khảo:* Công cụ định nghĩa và quản lý VM theo cách khai báo (declarative) qua file Vagrantfile, giúp tạo/hủy/tái tạo VM nhất quán, tự động hóa thay vì thao tác thủ công qua GUI.

## Câu hỏi Mid-level

6. **Vì sao Type 2 hypervisor luôn chậm hơn Type 1 về mặt kiến trúc, không phải do chất lượng phần mềm?**
   *Đáp án tham khảo:* Type 2 có thêm một lớp hệ điều hành host mà mọi I/O của guest phải đi qua, tạo overhead cấu trúc không thể loại bỏ hoàn toàn, trong khi Type 1 giao tiếp trực tiếp với phần cứng.

7. **Provider trong Vagrant là gì, và vì sao Vagrantfile viết một lần chạy được trên cả VirtualBox lẫn VMware?**
   *Đáp án tham khảo:* Provider là hypervisor thực sự đứng sau thực thi VM. Vagrant chỉ là lớp điều phối trung lập, gọi tới provider tương ứng — nên phần lớn Vagrantfile không phụ thuộc provider cụ thể, trừ khối `config.vm.provider` tùy chỉnh riêng.

8. **Giải thích VM Exit là gì và khi nào nó xảy ra.**
   *Đáp án tham khảo:* VM Exit là sự kiện CPU tự động chuyển quyền điều khiển từ guest OS (VMX non-root mode) về hypervisor (VMX root mode) khi guest thực hiện một thao tác nhạy cảm cần hypervisor xử lý thay (ví dụ truy cập phần cứng thật) — cơ chế nền tảng của hardware-assisted virtualization.

## Câu hỏi thực chiến

9. **Bạn cần dựng nhanh một môi trường 3 máy (web/db/backup) giống hệt nhau cho 3 thành viên trong team, đảm bảo ai cũng có môi trường y hệt. Bạn dùng cách nào và vì sao không dùng GUI thủ công?**
   *Đáp án tham khảo:* Dùng Vagrant với một Vagrantfile multi-machine chia sẻ qua Git — mỗi thành viên chỉ cần `vagrant up` để có môi trường giống hệt nhau, tránh sai lệch cấu hình do thao tác tay qua GUI (quên một tùy chọn, chọn nhầm version...).

10. **VM của bạn dùng NAT và không thể `ping` được từ máy laptop khác trong cùng phòng lab. Đồng nghiệp nói "chắc VM bị lỗi mạng". Bạn phản hồi thế nào?**
    *Đáp án tham khảo:* Đây nhiều khả năng không phải lỗi, mà là hành vi đúng theo thiết kế của NAT — NAT cố ý cô lập VM khỏi LAN thật, chỉ cho VM ra ngoài qua host. Cần xác nhận lại mục đích: nếu cần máy khác truy cập được VM, phải đổi sang Bridged hoặc cấu hình port forwarding, không phải "sửa lỗi".

11. **`vagrant destroy` đã chạy nhầm trên một VM đang chứa dữ liệu test quan trọng chưa backup. Bài học rút ra để tránh lặp lại là gì?**
    *Đáp án tham khảo:* Không dùng `-f` theo phản xạ; luôn `vagrant status` xác nhận đúng VM trước khi chạy lệnh phá hủy; với dữ liệu quan trọng dù chỉ là môi trường lab, vẫn cần có cơ chế backup/snapshot trước các thao tác không thể hoàn tác — nguyên tắc này áp dụng xuyên suốt mọi thao tác sysadmin, không riêng Vagrant.

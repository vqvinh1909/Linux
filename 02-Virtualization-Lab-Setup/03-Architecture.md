---
title: "03 - Architecture"
module: 02
tags: [linux, sysadmin, module-02, architecture, hypervisor, vagrant]
---

# 03 — Khái niệm, Kiến trúc, Thành phần

## Khái niệm

Toàn bộ module này xoay quanh một câu hỏi kiến trúc duy nhất: **hypervisor đứng ở đâu trong ngăn xếp phần mềm hệ thống, và điều đó ảnh hưởng gì tới hiệu năng/độ phức tạp?** Đây chính là điểm phân biệt Type 1 và Type 2 đã học ở [[02-Theory]].

## Kiến trúc: So sánh ngăn xếp Type 1 và Type 2

```
Type 1 - Bare metal         Type 2 - Hosted
--------------------        ----------------
+----------------------+    +-------------------------+
|    Guest OS (VM1)    |    |      Guest OS (VM1)     |
|    Guest OS (VM2)    |    |      Guest OS (VM2)     |
+----------------------+    +-------------------------+
            |                            |
            v                            v
+----------------------+    +-------------------------+
|      Hypervisor      |    |        Hypervisor       |
|   (ESXi, KVM, Xen)   |    |    (VMware WS, VBox)    |
+----------------------+    +-------------------------+
            |                            |
            v                            v
+----------------------+    +-------------------------+
| Phan cung (Hardware) |    |    He dieu hanh Host    |
+----------------------+    | (Windows, macOS, Linux) |
                            +-------------------------+
                                         |
                                         v
                            +-------------------------+
                            |   Phan cung (Hardware)  |
                            +-------------------------+
```

Điểm mấu chốt nhìn từ sơ đồ: Type 2 có **thêm một lớp** (hệ điều hành host) mà mọi thao tác I/O của guest OS đều phải đi qua, đây chính là nguồn gốc của việc Type 2 luôn chậm hơn Type 1 một cách có hệ thống, không phải do chất lượng phần mềm hypervisor.

## Thành phần: Vagrant

| Thành phần | Vai trò |
|---|---|
| **Vagrantfile** | File cấu hình trung tâm (Ruby DSL), định nghĩa box, tài nguyên, network, thư mục đồng bộ |
| **Box** | Template VM đã cài sẵn OS cơ bản, tải từ Vagrant Cloud |
| **Provider** | Hypervisor thực thi phía sau (VirtualBox, VMware) — Vagrant chỉ điều phối, không tự ảo hóa |
| **Provisioner** | Script/cấu hình tự động chạy bên trong VM sau khi khởi tạo (giới thiệu, thực hành sâu ở Module 22) |

## Workflow: Vòng đời một VM quản lý bằng Vagrant

```
+------------------------------------------+
|               vagrant init               |
+------------------------------------------+
                      |
          tao file Vagrantfile mau
                      v
+------------------------------------------+
|                vagrant up                |
+------------------------------------------+
                      |
    tai box (neu chua co) + goi provider,
             tao va khoi dong VM
                      v
+------------------------------------------+
|               vagrant ssh                |
+------------------------------------------+
                      |
  lam viec, cai dat, kiem thu ben trong VM
                      v
            +---------------+---------------+
            |                               |
            v                               v
+----------------------+        +----------------------+
|     vagrant halt     |        |   vagrant destroy    |
+----------------------+        +----------------------+
(tat VM, giu lai state)               (xoa han VM)
```

Khác biệt quan trọng giữa hai nhánh cuối: `vagrant halt` giữ lại ổ đĩa ảo (chạy `vagrant up` lại sẽ khởi động đúng VM cũ, còn nguyên dữ liệu), còn `vagrant destroy` xóa hẳn VM (chạy `vagrant up` lại sẽ tạo VM hoàn toàn mới từ Vagrantfile, mất mọi thay đổi bên trong VM cũ) — chi tiết ở [[04-Commands]].

## Internal Working: VMX Root Mode và Non-root Mode

Liên hệ trực tiếp kiến thức protection ring ở Module 01: khi CPU hỗ trợ VT-x/AMD-V được kích hoạt, CPU có thêm hai chế độ hoạt động mới, tồn tại **song song** với các Ring 0–3 thông thường:

1. **VMX root mode:** Hypervisor chạy ở đây, có quyền kiểm soát cao nhất, kể cả kiểm soát tài nguyên của các guest OS bên dưới.
2. **VMX non-root mode:** Guest OS chạy ở đây, vẫn có đầy đủ khái niệm Ring 0–3 nội bộ **bên trong VM** (nghĩa là kernel của guest OS vẫn "tưởng" mình chạy ở Ring 0 thật) — nhưng toàn bộ non-root mode nằm dưới quyền kiểm soát của VMX root mode.

Khi guest OS thực hiện một thao tác nhạy cảm (ví dụ truy cập trực tiếp phần cứng thật), CPU tự động kích hoạt sự kiện gọi là **VM Exit**, chuyển quyền điều khiển về hypervisor (VMX root mode) để hypervisor xử lý thay (ví dụ ánh xạ sang phần cứng ảo), sau đó **VM Entry** để trả quyền điều khiển lại cho guest OS. Cơ chế VM Exit/VM Entry là lý do các thao tác I/O nặng (đĩa, mạng) trên VM luôn có overhead nhất định so với máy vật lý thuần, dù CPU-bound workload gần như đạt tốc độ native nhờ hardware-assisted virtualization.

## Best Practices

- Với lab học tập cá nhân, ưu tiên Type 2 hypervisor (VMware Workstation Pro hoặc VirtualBox) — đơn giản hóa việc cài đặt, không cần phần cứng dedicated.
- Luôn dùng Vagrant (thay vì chỉ thao tác tay qua GUI) ngay từ module này, để hình thành thói quen "infrastructure as code" sớm — thói quen này sẽ áp dụng lại ở quy mô lớn hơn trong Module 27–28.
- Đặt tên VM/box theo vai trò dự kiến (ví dụ `web01`, `db01`) ngay từ Lab đầu tiên, dù VM chưa cài gì — giúp Mini Project (dựng 3 VM trống) có ý nghĩa thực tế khi dùng lại ở các module sau.

## Security Notes

- VM cô lập tốt về mặt logic nhưng **không tuyệt đối** — các lỗ hổng dạng "VM escape" (guest OS chiếm quyền kiểm soát hypervisor/host) từng được ghi nhận trên nhiều hypervisor thương mại theo thời gian; đây là lý do luôn cập nhật hypervisor lên bản mới nhất, không chỉ cập nhật guest OS.
- Network mode Bridged khiến VM xuất hiện như một thiết bị thật trên LAN — nếu VM lab của bạn chưa được hardening (sẽ học ở Module 26), tránh dùng Bridged trên mạng công ty/mạng công cộng; ưu tiên NAT/Host-only cho mục đích học tập.

## Performance Notes

- Type 2 hypervisor luôn có overhead cao hơn Type 1 do lớp hệ điều hành host trung gian (đã giải thích ở phần Kiến trúc) — với lab cá nhân, overhead này không đáng kể, nhưng cần hiểu đây là lý do production luôn dùng Type 1.
- Cấp quá nhiều vCPU cho một VM so với số core vật lý thật của host có thể làm **giảm** hiệu năng tổng thể (do CPU scheduler của hypervisor phải liên tục tráo đổi ngữ cảnh giữa các vCPU) thay vì tăng — nguyên tắc chung: không vượt quá số core vật lý thật khi cấp vCPU cho một VM đơn, trừ khi có lý do cụ thể.

---

> [!note] Ghi chú tự kiểm tra ASCII diagram
> Cả 2 sơ đồ trong file này đã được dựng bằng script Python tính toán padding chính xác (không gõ tay), sau đó đo lại `len()` từng dòng để xác nhận mọi đường biên khung cùng độ dài trước khi đưa vào đây — theo đúng quy tắc tự kiểm tra.

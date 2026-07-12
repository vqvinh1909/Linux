---
title: "08 - Summary"
module: 02
tags: [linux, sysadmin, module-02, summary]
next: "[[../03-Linux-Installation/README|Module 03 - Linux Installation]]"
---

# 08 — Tổng kết Module 02

## Key Takeaways

- **Hypervisor Type 1** (bare-metal: ESXi, KVM, Xen, Hyper-V) cài trực tiếp lên phần cứng, hiệu năng cao, dùng cho production. **Type 2** (hosted: VMware Workstation Pro, VirtualBox) chạy như ứng dụng trên OS host, phù hợp lab cá nhân.
- **VT-x/AMD-V** là hỗ trợ phần cứng CPU cho ảo hóa, tạo VMX root mode (hypervisor) và VMX non-root mode (guest OS), chuyển đổi qua cơ chế VM Exit/VM Entry — thường bị tắt mặc định trong BIOS, nguyên nhân phổ biến nhất của lỗi không tạo được VM.
- Network mode quyết định khả năng kết nối của VM: **NAT** (ra ngoài qua host, cô lập khỏi LAN), **Bridged** (IP thật trên LAN), **Host-only/Private Network** (chỉ nội bộ giữa các VM và host) — dùng đúng mode theo nhu cầu, không dùng mặc định rồi debug.
- **Vagrant** biến việc tạo VM thành khai báo qua Vagrantfile (Box, Provider, Provisioner), thay thế thao tác GUI thủ công — kỹ năng nền tảng cho mọi Enterprise Lab nhiều máy về sau.
- Bộ lệnh cốt lõi: `vagrant init/up/ssh/halt/destroy/status/global-status`. Ghi nhớ: `halt` giữ dữ liệu, `destroy` xóa hẳn.

## Liên kết kiến thức

- 3 VM (`web01`, `db01`, `backup01`) dựng ở Lab 3 sẽ được cài Linux thật ở **Module 03 — Linux Installation** ngay tiếp theo.
- Network mode Private Network dùng ở đây sẽ được hiểu sâu về cơ chế ở **Module 15 — Networking Fundamentals**.
- Provisioner của Vagrant sẽ được khai thác đầy đủ khi kết hợp với **Module 22 — Shell Scripting & Automation**.
- Toàn bộ hạ tầng 3 VM này là nền tảng trực tiếp cho **Module 27–28 — Enterprise Deployment & Capstone Project**.

## Điều kiện hoàn thành module

- [ ] Hoàn thành Lab 1–3 ở [[05-Labs]], có 3 VM trống (`web01`, `db01`, `backup01`) hoạt động qua Vagrant, thấy nhau qua Private Network.
- [ ] Tự trả lời được toàn bộ câu hỏi Junior ở [[07-Interview]] mà không cần xem lại tài liệu.
- [ ] Giải thích được (không nhìn tài liệu) vì sao Type 2 hypervisor luôn chậm hơn Type 1 về mặt kiến trúc.

---

**Module tiếp theo:** [[../03-Linux-Installation/README|Module 03 — Linux Installation]]

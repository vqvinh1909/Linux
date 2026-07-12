---
title: "02 - Theory"
module: 02
tags: [linux, sysadmin, module-02, theory, hypervisor, vagrant]
---

# 02 — Lý thuyết: Ảo hóa và Vagrant

## Kiến thức nền: Ảo hóa (Virtualization) là gì và vì sao nó tồn tại

**Ảo hóa** là kỹ thuật cho phép một máy vật lý (host) chạy nhiều "máy tính giả lập" độc lập (gọi là **máy ảo** — Virtual Machine, VM), mỗi VM có CPU ảo, RAM ảo, ổ đĩa ảo, card mạng ảo riêng, và tin rằng nó đang chạy trên phần cứng thật của chính nó. Phần mềm trung gian điều phối việc chia sẻ tài nguyên vật lý cho các VM gọi là **Hypervisor** (còn gọi là Virtual Machine Monitor — VMM).

Với vai trò sysadmin, lý do thực tế cần ảo hóa không chỉ để "học cho vui":

- **Cách ly (Isolation):** Một VM bị lỗi/nhiễm mã độc không ảnh hưởng tới VM khác hay máy host — nguyên lý này áp dụng cả trong lab học tập lẫn trong production doanh nghiệp (chạy nhiều dịch vụ trên nhiều VM riêng thay vì chung một máy vật lý).
- **Hiệu quả sử dụng phần cứng:** Một máy chủ vật lý mạnh có thể chạy hàng chục VM, tận dụng tài nguyên tốt hơn nhiều so với mỗi dịch vụ một máy vật lý riêng — đây là nền tảng kinh tế của cloud computing (sẽ liên hệ ở phần Cloud Fundamentals sau này).
- **Khả năng thử nghiệm/khôi phục nhanh:** VM có thể snapshot, xóa, dựng lại trong vài phút — không thể làm vậy với máy vật lý.

## Kiến trúc Hypervisor: Type 1 vs Type 2

Đây là phân loại nền tảng nhất trong ảo hóa, quyết định hypervisor chạy ở đâu trong ngăn xếp phần mềm hệ thống.

### Type 1 — Bare-metal Hypervisor

Hypervisor cài **trực tiếp lên phần cứng**, đóng vai trò như một hệ điều hành chuyên dụng cho việc ảo hóa — không cần một hệ điều hành host thông thường bên dưới nó.

| Đại diện | Ghi chú |
|---|---|
| VMware ESXi | Hypervisor Type 1 thương mại phổ biến nhất trong doanh nghiệp, sẽ học chi tiết ở Module 27–28 phần Virtualization của giáo trình (ngoài phạm vi Linux System Administrator thuần, thuộc mảng riêng) |
| Microsoft Hyper-V (chế độ server) | Tích hợp sẵn trong Windows Server |
| KVM (Kernel-based Virtual Machine) | Không phải phần mềm cài thêm riêng biệt — là một **module của chính Linux kernel** (đã học cơ chế Loadable Kernel Module ở Module 01) biến Linux kernel thành một hypervisor Type 1. Đây là công nghệ nền của nhiều nền tảng cloud mã nguồn mở (OpenStack...) |
| Xen | Hypervisor mã nguồn mở, từng là nền tảng ảo hóa chính của AWS EC2 giai đoạn đầu |

### Type 2 — Hosted Hypervisor

Hypervisor chạy như **một ứng dụng thông thường trên một hệ điều hành host đã có sẵn** (Windows, macOS, Linux) — đây là loại phù hợp để dựng lab học tập trên chính máy tính cá nhân của bạn, vì không cần cài hệ điều hành chuyên dụng riêng.

| Đại diện | Ghi chú |
|---|---|
| VMware Workstation Pro | Miễn phí cho **mọi đối tượng** (cá nhân, giáo dục, thương mại) kể từ 11/2024 sau khi Broadcom tiếp quản VMware — không còn cần license key, nhưng bắt buộc tải qua tài khoản Broadcom thay vì VMware account cũ. Chạy trên Windows/Linux host. |
| VMware Fusion Pro | Tương đương Workstation Pro nhưng cho macOS host, cùng chính sách miễn phí. |
| Oracle VirtualBox | Miễn phí, mã nguồn mở phần lớn (một số tính năng mở rộng như USB 3.0/RDP nằm trong Extension Pack có điều khoản riêng), chạy đa nền tảng (Windows/macOS/Linux). |

> [!note] Vì sao Module này không ép buộc dùng một hypervisor cụ thể
> VMware Workstation Pro và VirtualBox đều đáp ứng đủ nhu cầu giáo trình này. Các lệnh Vagrant ở [[04-Commands]] hoạt động với cả hai (Vagrant gọi hypervisor thông qua khái niệm **provider** — trình bày ở phần Vagrant bên dưới). Chọn một trong hai tùy máy bạn đang dùng (VirtualBox nhẹ hơn và mã nguồn mở nhiều hơn; VMware Workstation Pro thường tương thích tốt hơn với tính năng ảo hóa lồng nhau — nested virtualization).

## Hardware-assisted Virtualization: Intel VT-x / AMD-V

Đây là khái niệm liên hệ trực tiếp tới kiến thức **protection ring** đã học ở Module 01. Trước khi có hỗ trợ phần cứng, hypervisor phải dùng các kỹ thuật phần mềm phức tạp (binary translation) để "đánh lừa" hệ điều hành khách (guest OS) rằng nó đang chạy ở Ring 0 trong khi thực tế không phải — vừa phức tạp vừa chậm.

**Intel VT-x** (Intel) và **AMD-V** (AMD) là các tập lệnh mở rộng CPU, bổ sung một chế độ hoạt động mới gọi là **VMX root mode** (nơi hypervisor chạy, có quyền cao hơn cả Ring 0 thông thường) và **VMX non-root mode** (nơi guest OS chạy, guest OS vẫn "tưởng" mình đang ở Ring 0 thật). Nhờ đó guest OS chạy hầu hết lệnh trực tiếp trên CPU thật (native speed) thay vì phải giả lập từng lệnh, chỉ những thao tác nhạy cảm (truy cập phần cứng thật) mới cần hypervisor can thiệp (gọi là VM Exit).

> [!warning] Nguyên nhân phổ biến nhất khiến không tạo được VM 64-bit
> Nhiều máy tính có CPU hỗ trợ VT-x/AMD-V nhưng tính năng này **bị tắt mặc định trong BIOS/UEFI** bởi nhà sản xuất. Đây là nguyên nhân số một của lỗi "VT-x is not available" khi tạo VM — xử lý ở [[06-Troubleshooting]].

## Virtual Hardware: các thành phần ảo hóa trong một VM

| Thành phần ảo | Vai trò | Định dạng file phổ biến |
|---|---|---|
| Virtual CPU (vCPU) | CPU ảo cấp cho guest OS, ánh xạ tới CPU core thật qua hypervisor scheduler | (không phải file, chỉ là cấu hình) |
| Virtual RAM | Vùng nhớ cấp cho guest OS, trích từ RAM vật lý của host | (không phải file khi VM đang chạy; có thể lưu ra file khi suspend) |
| Virtual Disk | Ổ đĩa ảo của guest OS, thực chất là **một file lớn trên filesystem của host** | `.vmdk` (VMware), `.vdi` (VirtualBox), `.qcow2` (KVM/QEMU) |
| Virtual NIC | Card mạng ảo, kết nối theo một trong các network mode (trình bày dưới) | (không phải file, chỉ là cấu hình) |

## Network Mode — chế độ mạng ảo

Đây là phần hay gây nhầm lẫn nhất với người mới, và là nguyên nhân phổ biến của lỗi "VM không kết nối được mạng" hoặc "VM không truy cập được từ máy khác trong LAN".

| Network Mode | Nguyên lý | VM có IP cùng dải LAN với host không? | Máy khác trong LAN truy cập được VM không? |
|---|---|---|---|
| **NAT** | Host đóng vai trò router, VM ra internet qua địa chỉ IP của host, giống thiết bị sau một router gia đình | Không — VM có dải IP riêng do hypervisor cấp | Không (trừ khi cấu hình port forwarding thủ công) |
| **Bridged** | VM "cầu nối" trực tiếp vào card mạng vật lý của host, xin IP trực tiếp từ router/DHCP server của mạng LAN thật | Có — VM xuất hiện như một thiết bị độc lập trên LAN | Có |
| **Host-only** | VM chỉ giao tiếp được với host và các VM khác cùng chế độ Host-only, hoàn toàn cách ly khỏi mạng ngoài | Không, mạng riêng biệt chỉ giữa host và VM | Không |
| **Internal Network** (chỉ có ở một số hypervisor) | Giống Host-only nhưng **cách ly hoàn toàn kể cả với host** — chỉ các VM cùng Internal Network thấy nhau | Không | Không, kể cả host cũng không thấy |

> [!tip] Vì sao giáo trình sẽ dùng chủ yếu NAT + Host-only ở giai đoạn đầu
> NAT cho VM ra internet để cập nhật gói phần mềm (cần cho Module 03, 12...). Host-only cho phép các VM trong cùng một Enterprise Lab (ví dụ 3 VM Web/DB/Backup ở Mini Project bên dưới) nói chuyện với nhau như một mạng nội bộ cô lập — mô phỏng đúng một mạng doanh nghiệp thật mà không sợ xung đột với mạng nhà/công ty bạn đang dùng. Networking chi tiết học sâu ở Module 15–18.

## Vagrant — Infrastructure as Code cho máy lab

### Vì sao cần Vagrant nếu đã có hypervisor với giao diện đồ họa

Tạo VM qua giao diện đồ họa (click "New VM", chọn RAM, chọn ổ đĩa...) có ba vấn đề khi dùng cho mục đích học tập/lab lặp lại nhiều lần: chậm (nhiều bước click), không tái lập chính xác (dễ quên một cấu hình đã chỉnh lần trước), và không thể chia sẻ cấu hình cho người khác một cách chính xác. **Vagrant** (công cụ mã nguồn mở của HashiCorp, vẫn được duy trì phát triển tích cực tính đến 07/2026) giải quyết cả ba vấn đề bằng cách định nghĩa toàn bộ cấu hình VM trong **một file text duy nhất**, theo đúng triết lý "plain text làm giao diện phổ quát" đã học ở Module 00.

### Các khái niệm cốt lõi

- **Vagrantfile:** File cấu hình trung tâm (viết bằng Ruby, nhưng không cần biết Ruby để dùng — cú pháp đủ đơn giản để copy/chỉnh sửa), định nghĩa: dùng box nào, bao nhiêu RAM/CPU, network mode gì, thư mục nào trên host được đồng bộ vào VM.
- **Box:** Một "khuôn mẫu" VM đã cài sẵn hệ điều hành cơ bản (tương tự khái niệm image trong container, nhưng dành cho VM đầy đủ), được tải về từ kho box công khai (Vagrant Cloud, nay là HashiCorp Cloud Platform) hoặc tự đóng gói. Lưu ý thời sự: Canonical đã ngừng phát hành box Ubuntu chính thức (namespace `ubuntu/*`) từ Ubuntu 24.04 trở đi sau khi Vagrant bị gỡ khỏi Ubuntu archive; box thay thế được khuyến nghị hiện nay là namespace `bento/*` (dự án Chef Bento) — chi tiết ở [[04-Commands]].
- **Provider:** Hypervisor thực sự đứng sau chạy VM — Vagrant tự nó **không** ảo hóa gì cả, nó chỉ là lớp điều phối gọi tới VirtualBox, VMware, hoặc các provider khác để thực sự tạo VM. Đây là lý do các lệnh ở [[04-Commands]] hoạt động giống nhau bất kể bạn dùng VirtualBox hay VMware Workstation Pro bên dưới.
- **Provisioner:** Cơ chế tự động chạy script/lệnh cấu hình bên trong VM ngay sau khi VM khởi tạo xong (ví dụ tự cài gói, tự tạo user) — giới thiệu khái niệm ở đây, thực hành sâu khi kết hợp với Shell Scripting ở Module 22.

## Ưu điểm và Nhược điểm: Type 1 vs Type 2 Hypervisor

| Tiêu chí | Type 1 (bare-metal) | Type 2 (hosted) |
|---|---|---|
| Hiệu năng | Cao hơn (không có hệ điều hành host trung gian) | Thấp hơn (phải chia sẻ tài nguyên qua hệ điều hành host) |
| Độ phức tạp cài đặt | Cao hơn (cần phần cứng dedicated, cài như một hệ điều hành riêng) | Thấp hơn (cài như một ứng dụng bình thường trên máy đang dùng) |
| Phù hợp cho | Production, datacenter, server ảo hóa quy mô lớn | Lab học tập, phát triển phần mềm, máy cá nhân |
| Đại diện | VMware ESXi, Hyper-V, KVM, Xen | VMware Workstation Pro, VirtualBox |

## FAQ

**Hỏi: KVM có phải "cài thêm phần mềm" vào Linux không?**
Trả lời: Không hoàn toàn — KVM là module tích hợp sẵn trong Linux kernel mainline (từ kernel 2.6.20, năm 2007), chỉ cần nạp module (`modprobe kvm` — đã học cơ chế này ở Module 01) và cài thêm công cụ quản lý ở userland (như QEMU, libvirt) để sử dụng đầy đủ.

**Hỏi: VM snapshot trong VirtualBox/VMware có giống snapshot LVM sẽ học ở Module 20 không?**
Trả lời: Khác cơ chế nhưng giống mục đích. VM snapshot lưu trạng thái toàn bộ máy ảo (RAM + disk + CPU state) tại một thời điểm để có thể quay lại sau. LVM snapshot (Module 20) chỉ hoạt động ở tầng filesystem/block storage, dùng cơ chế copy-on-write ở tầng logical volume. Cả hai đều hữu ích cho việc "thử nghiệm rồi hoàn tác", nhưng không thể dùng thay thế cho nhau.

**Hỏi: Có bắt buộc phải dùng Vagrant không, hay chỉ cần biết dùng hypervisor qua giao diện?**
Trả lời: Với vai trò học tập cá nhân, dùng giao diện đồ họa vẫn đủ để hoàn thành Lab 1. Nhưng Vagrant là kỹ năng **bắt buộc** để hoàn thành hiệu quả các Enterprise Lab nhiều máy về sau (Module 27–28 cần dựng nhiều VM đồng thời) — học sớm ở đây sẽ tiết kiệm rất nhiều thời gian về sau.

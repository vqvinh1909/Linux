---
title: "02 - Theory"
module: 03
tags: [linux, sysadmin, module-03, theory, partitioning, kickstart]
---

# 02 — Lý thuyết: Quy trình cài đặt

## Kiến thức nền: Partition Table — MBR vs GPT

Trước khi cài hệ điều hành, đĩa cần một **bảng phân vùng** (partition table) — cấu trúc dữ liệu ở đầu đĩa mô tả đĩa được chia thành những phân vùng nào, ở đâu, kích thước bao nhiêu.

| Tiêu chí | MBR (Master Boot Record) | GPT (GUID Partition Table) |
|---|---|---|
| Ra đời | Chuẩn cũ, từ thời IBM PC/DOS | Chuẩn mới, một phần của đặc tả UEFI |
| Giới hạn dung lượng đĩa | Tối đa 2TB | Vượt xa 2TB (thực tế hàng zettabyte) |
| Số phân vùng chính tối đa | 4 (hoặc 3 + 1 extended chứa nhiều logical partition) | 128 theo mặc định, không cần khái niệm extended partition |
| Yêu cầu firmware boot | BIOS (Legacy) hoặc UEFI ở chế độ Legacy/CSM | UEFI |
| Có bản sao dự phòng không | Không — hỏng sector đầu đĩa có thể mất toàn bộ bảng phân vùng | Có — GPT lưu bản sao ở cuối đĩa, khôi phục được nếu bản đầu hỏng |

> [!note] Khuyến nghị thực tế
> Với máy/VM mới trong môi trường doanh nghiệp hiện đại, luôn dùng **GPT + UEFI** trừ khi có lý do tương thích ngược cụ thể (phần cứng rất cũ, hoặc yêu cầu đặc thù từ một phần mềm chỉ hỗ trợ Legacy BIOS). Toàn bộ VM tạo trong giáo trình này (VirtualBox/VMware hiện đại) đều hỗ trợ UEFI mặc định hoặc qua tùy chọn khi tạo VM.

## Filesystem mặc định: vì sao mỗi họ distro chọn khác nhau

Đã xác nhận qua tài liệu chính thức: **Ubuntu Server** (qua trình cài Subiquity, dùng cơ chế autoinstall) mặc định định dạng **ext4**. **RHEL, Rocky Linux, AlmaLinux** (qua Anaconda) mặc định định dạng **XFS**. Đây không phải lựa chọn ngẫu nhiên:

- **ext4** là lựa chọn an toàn, ổn định lâu đời, công cụ phục hồi dữ liệu (fsck) trưởng thành, phù hợp làm mặc định phổ quát cho nhiều loại workload khác nhau trên Ubuntu (server lẫn desktop dùng chung dòng distro).
- **XFS** được thiết kế tối ưu cho file lớn và throughput cao (nguồn gốc từ SGI IRIX), Red Hat chọn làm mặc định từ RHEL 7 vì phù hợp workload doanh nghiệp điển hình (database, storage server) mà RHEL nhắm tới.

So sánh kỹ thuật chi tiết hơn (journaling, khả năng resize, tình huống dùng cụ thể) được học sâu ở **Module 19 — Storage Fundamentals**; ở module này chỉ cần biết **mặc định của distro nào là gì** để không bất ngờ khi thấy XFS xuất hiện sau khi cài Rocky Linux dù trước đó quen ext4 trên Ubuntu.

## Quy trình cài đặt: các bước cốt lõi (đúng với mọi distro)

Bất kể dùng Subiquity (Ubuntu), Anaconda (RHEL-family), Debian-installer (Debian), hay YaST (SUSE), mọi trình cài đặt Linux đều thực hiện cùng một chuỗi quyết định cốt lõi:

1. **Chọn ngôn ngữ/bàn phím** — ảnh hưởng locale hệ thống sau này.
2. **Chọn nguồn cài đặt** — từ ISO cục bộ (offline) hay tải gói qua mạng (netinstall — ISO nhỏ, tải phần lớn gói lúc cài, cần internet).
3. **Phân vùng đĩa** — guided (installer tự đề xuất layout hợp lý) hoặc manual (tự chia từng phân vùng) — trình bày chi tiết ở [[03-Architecture]].
4. **Cấu hình mạng** — DHCP tự động hoặc static IP thủ công (chi tiết đầy đủ về networking ở Module 15, ở đây chỉ cần đủ để cài đặt xong có thể `apt update`/`dnf update`).
5. **Tạo user và mật khẩu** — một số distro (Ubuntu) khuyến khích không đặt mật khẩu root trực tiếp, dùng `sudo` từ user thường ngay từ đầu; một số khác (Debian truyền thống, RHEL-family) cho phép đặt mật khẩu root trực tiếp trong lúc cài.
6. **Chọn gói phần mềm cài kèm** — tối thiểu (minimal/server core) hay đầy đủ (desktop, dev tools...).
7. **Cài bootloader** — GRUB2 (phổ biến nhất) được ghi vào đúng vị trí (MBR nếu dùng Legacy BIOS, EFI System Partition nếu dùng UEFI) — cơ chế chi tiết học ở Module 04.
8. **Khởi động lại vào hệ thống mới cài.**

## Unattended Install (Automated Installation) — kỹ năng bắt buộc ở quy mô doanh nghiệp

Trải qua 8 bước trên bằng tay cho **một** máy là bình thường. Trải qua tay cho **100 máy chủ** là không thực tế và dễ sai lệch cấu hình giữa các máy (đúng vấn đề đã học ở Module 02 với Vagrant, nay áp dụng cho chính bước cài đặt). Giải pháp: viết sẵn **một file cấu hình trả lời trước mọi câu hỏi** của trình cài đặt, để nó tự chạy không cần người can thiệp.

| Distro / Installer | Tên cơ chế unattended install | Định dạng file |
|---|---|---|
| RHEL-family (Anaconda) | **Kickstart** | File `.ks`, cú pháp riêng của Anaconda |
| Ubuntu (Subiquity) | **Autoinstall** | File YAML, dựa trên cloud-init |
| Debian (Debian-installer) | **Preseed** (cơ chế cũ hơn, vẫn còn hỗ trợ) | File preseed, cặp key-value theo debconf |
| SUSE (YaST/AutoYaST) | **AutoYaST** | File XML |

Cả bốn cơ chế đều trả lời cùng một bộ câu hỏi logic đã liệt kê ở phần Quy trình cài đặt bên trên (ngôn ngữ, partition, network, user, package, bootloader) — chỉ khác cú pháp file. Đây chính là "Infrastructure as Code" áp dụng ở tầng cài đặt hệ điều hành, cùng triết lý với Vagrantfile đã học ở Module 02.

> [!tip] Liên hệ trực tiếp
> Enterprise Lab của module này ([[05-Labs]]) sẽ dùng Kickstart hoặc Autoinstall để cài tự động một trong 3 VM đã chuẩn bị ở Module 02 — áp dụng ngay khái niệm vừa học thay vì chỉ đọc lý thuyết.

## Ưu điểm và Nhược điểm: Guided Partitioning vs Manual Partitioning

| Tiêu chí | Guided (tự động đề xuất) | Manual (tự chia tay) |
|---|---|---|
| Tốc độ cài đặt | Nhanh, ít bước | Chậm hơn, nhiều quyết định |
| Phù hợp người mới | Có — installer chọn layout hợp lý sẵn | Không — dễ chọn sai kích thước/thiếu phân vùng |
| Kiểm soát chi tiết (LVM, RAID, phân vùng riêng /var, /home) | Hạn chế hoặc không có | Toàn quyền kiểm soát |
| Phù hợp môi trường production doanh nghiệp | Hiếm khi dùng nguyên trạng | Thường dùng, kết hợp LVM (học sâu Module 20) |

## FAQ

**Hỏi: Netinstall ISO và Full/DVD ISO khác nhau thế nào, nên chọn loại nào?**
Trả lời: Netinstall ISO rất nhỏ (vài trăm MB), chỉ chứa đủ để khởi động trình cài đặt, tải phần lớn gói qua internet lúc cài — phù hợp khi có kết nối mạng ổn định và muốn luôn lấy gói mới nhất. Full/DVD ISO chứa sẵn toàn bộ gói phổ biến, cài được không cần internet — phù hợp môi trường cách ly mạng (air-gapped) hoặc kết nối chậm. Cả hai đều cho ra hệ thống tương đương sau khi cài xong.

**Hỏi: Tại sao Ubuntu không cho đặt mật khẩu root trực tiếp lúc cài như một số distro khác?**
Trả lời: Đây là lựa chọn thiết kế bảo mật của Ubuntu theo nguyên tắc Least Privilege (đã nhắc ở Module 00) — mặc định tài khoản root bị khóa mật khẩu, mọi thao tác quyền cao phải qua `sudo` từ user thường, tạo dấu vết (log) rõ ràng ai đã làm gì thay vì thao tác ẩn danh dưới root trực tiếp. Chi tiết cơ chế `sudo` học ở Module 09.

**Hỏi: Có thể đổi filesystem mặc định lúc cài không (ví dụ dùng XFS trên Ubuntu)?**
Trả lời: Có, hầu hết installer cho phép chọn filesystem khác khi dùng chế độ manual partitioning, dù không phải lựa chọn mặc định của guided partitioning.

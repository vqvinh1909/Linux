---
title: "03 - Architecture"
module: 03
tags: [linux, sysadmin, module-03, architecture, installer, partitioning]
---

# 03 — Khái niệm, Kiến trúc, Thành phần

## Khái niệm

Trình cài đặt (installer) là một chương trình đặc biệt, tự nó **chạy từ một hệ điều hành tối giản nạp thẳng vào RAM** từ ISO (không phải hệ điều hành đích sẽ cài) — nhiệm vụ duy nhất của nó là chuẩn bị đĩa và ghi hệ thống đích lên đó, sau đó nhường quyền cho hệ thống mới ở lần khởi động tiếp theo.

## Thành phần: So sánh Installer theo distro

| Distro | Tên installer | Kiểu giao diện | Ghi chú |
|---|---|---|---|
| Ubuntu | **Subiquity** | Text-based UI (TUI), thân thiện | Backend dùng chung cho cả cài Server lẫn autoinstall |
| Debian | **Debian-installer (d-i)** | TUI truyền thống, có cả bản đồ họa (GTK) | Installer lâu đời nhất còn dùng, rất linh hoạt |
| RHEL / Rocky Linux / AlmaLinux | **Anaconda** | Đồ họa (GUI) mặc định, có chế độ text | Cũng là engine cho Kickstart |
| SUSE (SLES / openSUSE) | **YaST** | Đồ họa hoặc ncurses (text) | YaST còn dùng để quản trị hệ thống **sau khi cài**, không chỉ lúc cài |

> [!warning] Anaconda đang trong quá trình chuyển đổi giao diện — kiểm tra lại khi thực hành
> Dự án Anaconda (rhinstaller) đang phát triển **Anaconda Web UI** (giao diện web chạy qua Cockpit, thay thế dần giao diện GTK truyền thống mô tả trong module này), hiện đã là mặc định trên một số ảnh cài Fedora và đang mở rộng dần sang RHEL/các bản tương thích. Tại thời điểm biên soạn (07/2026), chưa xác nhận được chắc chắn phiên bản Rocky Linux/AlmaLinux cụ thể bạn dùng để thực hành đã chuyển sang WebUI hay còn dùng giao diện GTK cổ điển — các bước điều hướng trong [[05-Labs|Lab 2]] mô tả theo giao diện GTK truyền thống, có thể khác đôi chút nếu ISO bạn dùng đã lên Anaconda Web UI. Nguyên lý các bước (partition, network, user...) không đổi dù giao diện nào.

## Workflow: Quy trình cài đặt (áp dụng chung mọi distro)

```
+-------------------------------------+
|        1. Ngon ngu / ban phim       |
+-------------------------------------+
                   |
                   v
+-------------------------------------+
| 2. Nguon cai dat (ISO / netinstall) |
+-------------------------------------+
                   |
                   v
+-------------------------------------+
|  3. Phan vung dia (guided / manual) |
+-------------------------------------+
                   |
                   v
+-------------------------------------+
|   4. Cau hinh mang (DHCP / static)  |
+-------------------------------------+
                   |
                   v
+-------------------------------------+
|        5. Tao user & mat khau       |
+-------------------------------------+
                   |
                   v
+-------------------------------------+
|         6. Chon goi phan mem        |
+-------------------------------------+
                   |
                   v
+-------------------------------------+
|      7. Cai bootloader (GRUB2)      |
+-------------------------------------+
                   |
                   v
+-------------------------------------+
|  8. Khoi dong lai vao he thong moi  |
+-------------------------------------+
```

## Kiến trúc: Ví dụ layout phân vùng sau khi cài (guided partitioning, UEFI + GPT)

```
+---------------------------------------------------------------+
|                   Disk /dev/sda (vi du 20GB)                  |
+--------------+-------+---------------------+------------------+
|  /boot/efi   |  swap |          /          |      /home       |
| (ESP, 512MB) | (2GB) | (con lai, XFS/ext4) | (neu tach rieng) |
+--------------+-------+---------------------+------------------+
```

Giải thích từng phân vùng:

- **`/boot/efi`** (EFI System Partition — ESP): bắt buộc khi dùng UEFI, định dạng FAT32, chứa file bootloader (`.efi`) mà firmware UEFI đọc trực tiếp — cơ chế chi tiết ở Module 04.
- **`swap`**: vùng hoán đổi bộ nhớ, kích thước tùy nhu cầu (nhiều distro hiện đại dùng swap file thay vì phân vùng riêng — sẽ so sánh ở Module 21).
- **`/`** (root filesystem): chứa toàn bộ hệ thống, nhận phần dung lượng còn lại trong layout guided đơn giản.
- **`/home`**: một số installer guided tách riêng `/home` khỏi `/`, một số thì không — mục đích tách riêng là để có thể cài lại hệ điều hành (format `/`) mà không mất dữ liệu người dùng trong `/home`.

## Internal Working: điều gì thực sự xảy ra trên đĩa khi bấm "Install"

1. **Ghi partition table:** Installer ghi cấu trúc GPT (hoặc MBR) vào đầu đĩa — bước này **không thể hoàn tác**, dữ liệu cũ trên đĩa (nếu có) bị mất ngay tại bước này, trước cả khi copy file hệ thống.
2. **Format filesystem:** Mỗi phân vùng được định dạng theo loại đã chọn (`mkfs.ext4`, `mkfs.xfs`, `mkfs.fat` cho ESP) — các lệnh này chính là những lệnh sẽ học tường minh ở Module 19, installer chỉ đang tự động gọi chúng.
3. **Giải nén/copy base system:** Bộ file hệ thống cơ bản (base system) được giải nén hoặc copy vào phân vùng root vừa format.
4. **Cài đặt gói bổ sung:** Các gói được chọn ở bước 6 (Workflow) được cài qua package manager tương ứng (APT/DNF/Zypper — chi tiết Module 12), từ ISO cục bộ hoặc tải qua mạng.
5. **Sinh cấu hình hệ thống:** File `/etc/fstab` (bảng ánh xạ mount point — học ở Module 19), `/etc/hostname`, cấu hình mạng ban đầu được sinh tự động dựa trên lựa chọn ở các bước trước.
6. **Cài bootloader:** GRUB2 được cài vào MBR (Legacy) hoặc copy file `.efi` vào ESP (UEFI), kèm sinh file cấu hình GRUB trỏ đúng tới kernel và initramfs vừa cài — cơ chế đầy đủ ở Module 04.

## Ưu điểm và Nhược điểm: Cài qua ISO thủ công vs Unattended Install

| Tiêu chí | ISO thủ công (Interactive) | Unattended (Kickstart/Autoinstall/Preseed) |
|---|---|---|
| Tốc độ cho 1 máy | Nhanh, không cần chuẩn bị trước | Cần thời gian viết/kiểm thử file cấu hình trước |
| Tốc độ cho nhiều máy | Rất chậm, lặp lại thao tác tay | Rất nhanh, chạy song song nhiều máy |
| Tính nhất quán giữa các máy | Thấp — dễ sai lệch do thao tác tay | Cao — mọi máy nhận đúng cùng cấu hình |
| Khả năng review/audit trước khi cài | Khó (cấu hình chỉ tồn tại trong đầu người cài) | Dễ — file cấu hình có thể review qua Git giống Vagrantfile |
| Phù hợp | Học tập, máy cá nhân, số lượng rất nhỏ | Môi trường doanh nghiệp, số lượng lớn |

## Best Practices

- Luôn xác minh checksum (SHA256) của file ISO tải về trước khi dùng — đảm bảo file không bị hỏng hoặc bị thay đổi trong quá trình tải (chi tiết ở [[04-Commands]]).
- Trong môi trường doanh nghiệp, không bao giờ cài đặt thủ công quá vài máy — chuyển sang Kickstart/Autoinstall ngay khi số lượng máy chủ vượt quá khả năng kiểm soát nhất quán bằng tay.
- Luôn kiểm tra đúng đĩa đích (`/dev/sda` vs `/dev/sdb`...) trước khi xác nhận phân vùng, đặc biệt trên máy có nhiều ổ đĩa gắn sẵn — installer guided partitioning mặc định có thể chọn nhầm đĩa nếu không chú ý.

## Security Notes

- Bước "Ghi partition table" không thể hoàn tác — không có "Ctrl+Z" cho việc format nhầm đĩa chứa dữ liệu quan trọng. Đây là lý do quy trình chuẩn doanh nghiệp luôn xác nhận (double-check) đúng target disk qua serial number/kích thước trước khi tiến hành, đặc biệt khi cài trên phần cứng thật.
- Với môi trường cần tuân thủ (compliance), file Kickstart/Autoinstall nên được review và lưu trữ có kiểm soát phiên bản (version control) giống mã nguồn — vì nó quyết định toàn bộ cấu hình bảo mật ban đầu của hệ thống (user, mật khẩu, phân vùng...).

## Performance Notes

- Cài từ ISO cục bộ (Full/DVD) luôn nhanh hơn netinstall khi đường truyền mạng chậm, vì không phải tải gói qua internet trong lúc cài.
- Chọn filesystem đúng mục đích ngay từ lúc cài giúp tránh phải di chuyển dữ liệu/format lại sau này — XFS phù hợp workload nhiều file lớn/throughput cao, ext4 phù hợp mục đích tổng quát (chi tiết đầy đủ ở Module 19).

---

> [!note] Ghi chú tự kiểm tra ASCII diagram
> Cả 2 sơ đồ trong file này được dựng bằng script Python, đo `len()` từng dòng xác nhận mọi đường biên khung cùng độ dài trước khi đưa vào — theo quy tắc tự kiểm tra.

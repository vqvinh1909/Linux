---
title: "05 - Labs"
module: 03
tags: [linux, sysadmin, module-03, labs, kickstart, autoinstall]
---

# 05 — Labs

## Lab 1 — Beginner: Cài Ubuntu Server qua ISO (Debian family)

**Mục tiêu:** Trải qua đầy đủ quy trình cài đặt thủ công (không dùng Vagrant).

**Các bước:**

1. Tạo VM trống mới qua hypervisor GUI: 2GB RAM, 1 vCPU, 20GB ổ đĩa ảo, chế độ firmware UEFI, gắn ISO Ubuntu Server đã tải.
2. Khởi động VM, trải qua trình cài Subiquity: chọn ngôn ngữ, guided partitioning (dùng toàn bộ đĩa), network để DHCP mặc định, tạo user với `sudo`, bỏ qua cài thêm gói tùy chọn (giữ minimal).
3. Sau khi cài xong và khởi động lại, đăng nhập, chạy `lsblk` và `df -h /` để quan sát layout phân vùng thật vừa tạo, đối chiếu với sơ đồ ở [[03-Architecture]].
4. Chạy `cat /etc/fstab` — xác định filesystem mặc định đã dùng là gì (kỳ vọng: ext4).

**Kết quả cần đạt:** Một VM Ubuntu Server cài đặt hoàn chỉnh qua ISO, xác nhận được filesystem mặc định đúng như lý thuyết.

## Lab 2 — Beginner: Cài Rocky Linux hoặc AlmaLinux qua ISO (RHEL family)

**Mục tiêu:** Trải nghiệm Anaconda, đối chiếu với Subiquity vừa dùng ở Lab 1.

**Các bước:**

1. Tạo VM trống mới tương tự Lab 1, gắn ISO Rocky Linux hoặc AlmaLinux.
2. Trải qua Anaconda: chọn ngôn ngữ, vào mục "Installation Destination" chọn guided partitioning tự động, cấu hình network (bật interface — Anaconda mặc định **không** tự bật network như Subiquity, đây là khác biệt hay gây nhầm lẫn), đặt mật khẩu root **và** tạo thêm một user thường.
3. Sau khi cài xong, đăng nhập, chạy `cat /etc/fstab` — xác định filesystem mặc định (kỳ vọng: XFS).

**Kết quả cần đạt:** Một VM Rocky Linux/AlmaLinux cài đặt hoàn chỉnh, xác nhận filesystem mặc định XFS, ghi nhận được sự khác biệt thao tác so với Subiquity.

## Lab 3 — Intermediate: Đối chiếu hai bản cài đặt (Mini Project của module)

**Mục tiêu:** Đây là Mini Project theo Master TOC — lập bảng đối chiếu thực tế giữa Lab 1 và Lab 2.

**Yêu cầu:** Trên cả hai VM vừa cài, thu thập và lập bảng so sánh các thông tin sau (dùng đúng lệnh đã học ở Module 00–01):

| Tiêu chí | Lệnh dùng để kiểm tra | Ubuntu Server | Rocky/AlmaLinux |
|---|---|---|---|
| Filesystem mặc định của `/` | `cat /etc/fstab` | | |
| Package manager | `cat /etc/os-release` (trường `ID`) rồi suy ra | | |
| Init system | `ps -p 1 -o comm=` | | |
| Network có tự bật sau cài không | quan sát trực tiếp lúc cài | | |
| root có mật khẩu trực tiếp không | quan sát trực tiếp lúc cài | | |

**Kết quả cần đạt:** Bảng so sánh hoàn chỉnh dựa trên quan sát thực tế (không chép từ lý thuyết), lưu vào [[labs/README|labs/]].

## Lab 4 — Intermediate: Cài kiểu Minimal/Text-mode

**Mục tiêu:** Trải nghiệm cài đặt không giao diện đồ họa, dùng manual partitioning thay vì guided.

**Các bước:**

1. Tạo VM trống mới, gắn ISO của một trong hai distro đã dùng, nhưng lần này chọn chế độ cài **text/minimal** (Anaconda hỗ trợ `text` mode qua tham số boot; Subiquity vốn đã là TUI).
2. Chọn **manual partitioning** thay vì guided: tự tạo `/boot/efi` (512MB, FAT32), `swap` (2GB), `/` (phần còn lại) theo đúng sơ đồ đã học ở [[03-Architecture]].
3. Bỏ chọn mọi gói phần mềm tùy chọn, chỉ giữ base system tối thiểu.

**Kết quả cần đạt:** Một VM cài đặt tối giản, tự tay tạo đúng layout phân vùng theo ý muốn thay vì để installer tự quyết định — kỹ năng bắt buộc trước khi viết Kickstart/Autoinstall ở Lab 5.

## Lab 5 — Enterprise: Cài đặt tự động bằng Autoinstall/Kickstart cho 1 trong 3 VM đã chuẩn bị ở Module 02

**Mục tiêu:** Áp dụng khái niệm unattended install ([[02-Theory]]) vào đúng hạ tầng đã chuẩn bị (`web01`/`db01`/`backup01` từ Module 02), chuẩn hóa cách cài đặt thay vì lặp lại thao tác tay của Lab 1–4.

**Yêu cầu (ví dụ dùng Ubuntu Autoinstall — YAML, dựa trên cloud-init):**

```yaml
#cloud-config
autoinstall:
  version: 1
  locale: en_US.UTF-8
  keyboard:
    layout: us
  storage:
    layout:
      name: direct
  identity:
    hostname: db01
    username: sysadmin
    password: "$6$....."   # hash mat khau, khong ghi plaintext
  ssh:
    install-server: true
  packages:
    - xfsprogs
  late-commands:
    - echo "db01 provisioned via autoinstall" > /target/etc/motd
```

**Các bước:**

1. Viết file `autoinstall.yaml` tương tự mẫu trên cho máy `db01`.
2. Gắn file cấu hình vào ISO cài đặt theo hướng dẫn autoinstall chính thức của Ubuntu (Subiquity đọc cấu hình qua cloud-init datasource — chi tiết thao tác gắn cấu hình thay đổi theo version, luôn đối chiếu tài liệu chính thức tại thời điểm thực hành).
3. Khởi động VM `db01` với ISO + cấu hình autoinstall, quan sát quá trình cài diễn ra **không cần bấm chọn gì**.
4. Sau khi cài xong, xác nhận hostname, user, gói `xfsprogs` đã được thiết lập đúng như file cấu hình.

**Kết quả cần đạt:** VM `db01` được cài đặt hoàn toàn tự động, cấu hình có thể review qua Git và tái sử dụng cho các máy chủ khác — đúng tinh thần chuẩn hóa hạ tầng doanh nghiệp. File cấu hình lưu vào [[scripts/README|scripts/]].

> [!note] Vì sao đây là Enterprise Lab, khác Lab 4 (Advanced)
> Lab 4 vẫn là thao tác tay (dù thủ công hơn). Lab 5 loại bỏ hoàn toàn thao tác tay, biến việc cài đặt thành **cấu hình có thể lưu trữ, review, tái sử dụng** — đúng bản chất công việc chuẩn hóa hạ tầng ở quy mô doanh nghiệp mà TOC yêu cầu.

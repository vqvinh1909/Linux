---
title: "Module 03 — Linux Installation"
tags: [linux, sysadmin, module-03, basic, installation, kickstart, autoinstall]
module: 03
part: "I - Basic"
difficulty: Basic
status: draft
created: 2026-07-12
prerequisites: ["[[../02-Virtualization-Lab-Setup/README|Module 02]]"]
next: "[[../04-Boot-Process/README|Module 04]]"
---

# Module 03 — Linux Installation

> [!info] Vị trí trong giáo trình
> Part I — Basic · Module 03/28 · Tiên quyết: [[../02-Virtualization-Lab-Setup/README|Module 02 — Virtualization & Lab Setup]]

## Mục lục module

| File | Nội dung |
|---|---|
| [[01-Introduction]] | Giới thiệu, mục tiêu học tập, kiến thức nền cần có trước |
| [[02-Theory]] | Quy trình cài đặt, MBR/GPT, filesystem, network config, unattended install |
| [[03-Architecture]] | Kiến trúc installer, thành phần, workflow cài đặt, internal working trên đĩa |
| [[04-Commands]] | `sha256sum`, `lsblk`, `dd` (ghi USB boot — có cảnh báo an toàn) |
| [[05-Labs]] | Lab Beginner ×2 (Ubuntu + Rocky/AlmaLinux), Intermediate ×2 (minimal install, đối chiếu) |
| [[06-Troubleshooting]] | Lỗi boot media, sai đĩa cài, network không cấu hình được lúc cài |
| [[07-Interview]] | Câu hỏi phỏng vấn về cài đặt, partitioning, unattended install |
| [[08-Summary]] | Tóm tắt, key takeaways, cầu nối sang Module 04 |

## Learning Objectives (tổng)

Sau khi hoàn thành module này, người học phải:

1. Giải thích được các bước cốt lõi mà mọi trình cài đặt Linux đều thực hiện, bất kể distro.
2. Phân biệt **MBR** và **GPT** (partition table), biết khi nào bắt buộc phải dùng GPT.
3. Biết filesystem mặc định của từng họ distro (ext4 cho Debian/Ubuntu, XFS cho RHEL-family) và lý do khác biệt.
4. Cài đặt hoàn chỉnh được ít nhất một distro Debian-family (Ubuntu) và một distro RHEL-family (Rocky Linux/AlmaLinux) qua ISO thủ công, không dùng Vagrant.
5. Giải thích khái niệm **unattended/automated install** (Kickstart, Autoinstall, Preseed) và vì sao đây là kỹ năng bắt buộc ở quy mô doanh nghiệp.

## Self-Review (theo quy trình bắt buộc — xem quy tắc)

> [!note] Đánh giá nội bộ
> - **Technical Accuracy:** Đã xác minh qua WebSearch trước khi viết: Ubuntu Server (Subiquity/autoinstall) mặc định dùng ext4; RHEL-family (Anaconda/Kickstart, gồm Rocky/AlmaLinux) mặc định dùng XFS — đây là thông tin kỹ thuật ổn định nhưng vẫn kiểm chứng vì liên quan tới version installer hiện hành.
> - **Completeness:** Đủ Khái niệm, Kiến trúc, Thành phần, Workflow, Internal Working, Command, Parameters, Examples, Labs, Troubleshooting, Common Mistakes, Interview, Best Practices, Security Notes, Performance Notes, FAQ, Summary, Ưu điểm/Nhược điểm (guided vs manual partitioning; interactive vs unattended install).
> - **Enterprise Review:** Lab Enterprise ở module này dùng Kickstart/Autoinstall để cài đặt tự động một trong 3 VM đã chuẩn bị ở Module 02 — đây là thực hành enterprise thật (chuẩn hóa cài đặt hàng loạt), không phải kịch bản giả.
> - **Learning Review:** Giải thích rõ vì sao Lab module này phải cài **thủ công qua ISO**, không dùng lại Vagrant từ Module 02 — vì Vagrant box đã có OS cài sẵn, bỏ qua đúng phần installer mà module này cần dạy.
> - **ASCII Diagram Check:** Sơ đồ đã đo bằng script Python trước khi đưa vào [[03-Architecture]].

## Cấu trúc thư mục

```
03-Linux-Installation/
├── README.md
├── 01-Introduction.md
├── 02-Theory.md
├── 03-Architecture.md
├── 04-Commands.md
├── 05-Labs.md
├── 06-Troubleshooting.md
├── 07-Interview.md
├── 08-Summary.md
├── images/
├── labs/
└── scripts/
```

---
title: "Module 04 — Boot Process"
tags: [linux, sysadmin, module-04, basic, boot, grub, initramfs, systemd]
module: 04
part: "I - Basic"
difficulty: Basic
status: draft
created: 2026-07-12
prerequisites: ["[[../03-Linux-Installation/README|Module 03]]"]
next: "[[../05-Command-Line-Bash/README|Module 05]]"
---

# Module 04 — Boot Process

> [!info] Vị trí trong giáo trình
> Part I — Basic · Module 04/28 · Tiên quyết: [[../03-Linux-Installation/README|Module 03 — Linux Installation]]

## Mục lục module

| File | Nội dung |
|---|---|
| [[01-Introduction]] | Giới thiệu, mục tiêu học tập, kiến thức nền cần có trước |
| [[02-Theory]] | BIOS/UEFI, GRUB2, initramfs, PID 1, SysVinit → Upstart → systemd |
| [[03-Architecture]] | Cấu trúc MBR/GPT chi tiết, workflow boot đầy đủ, internal working |
| [[04-Commands]] | `grub2-mkconfig`/`update-grub`, `lsinitrd`, `systemctl isolate`, `journalctl -b` |
| [[05-Labs]] | Lab Beginner (ghi lại boot sequence — Mini Project), Intermediate (sửa GRUB), Advanced (rescue/emergency target) |
| [[06-Troubleshooting]] | GRUB rescue prompt, thiếu module initramfs, boot menu không hiện |
| [[07-Interview]] | Câu hỏi phỏng vấn về boot process |
| [[08-Summary]] | Tóm tắt, key takeaways, cầu nối sang Module 05 |

## Learning Objectives (tổng)

Sau khi hoàn thành module này, người học phải:

1. Trình bày được toàn bộ trình tự boot từ lúc bấm nút nguồn tới màn hình đăng nhập, gọi đúng tên từng giai đoạn.
2. Phân biệt **BIOS** và **UEFI** ở vai trò firmware khởi động, không chỉ ở tên gọi.
3. Vẽ và giải thích được cấu trúc byte-level của **MBR** và bố cục **GPT**.
4. Giải thích vai trò của **GRUB2** và **initramfs**, vì sao hệ thống cần cả hai trước khi vào được kernel thật/root filesystem thật.
5. Giải thích khái niệm **PID 1**, lịch sử SysVinit → Upstart → systemd, và vì sao systemd ra đời (kiến trúc chi tiết học ở Module 13).
6. Khôi phục được một hệ thống bị lỗi GRUB cơ bản, và biết cách boot vào rescue/emergency target khi cần chẩn đoán sự cố.

## Self-Review (theo quy trình bắt buộc — xem quy tắc)

> [!note] Đánh giá nội bộ
> - **Technical Accuracy:** Nội dung dựa trên kiến trúc MBR/GPT, GRUB2, initramfs — đây là kiến thức nền tảng ổn định lâu dài (không phải version-specific), đối chiếu với GRUB Manual và Red Hat "Booting Process" documentation. Không đưa số liệu version cụ thể nào cần xác minh thời sự ở module này.
> - **Completeness:** Đủ Khái niệm, Kiến trúc, Thành phần, Workflow, Internal Working, Command, Parameters, Examples, Labs, Troubleshooting, Common Mistakes, Interview, Best Practices, Security Notes, Performance Notes, FAQ, Summary, Ưu điểm/Nhược điểm (BIOS vs UEFI, SysVinit vs systemd).
> - **Enterprise Review:** Theo đúng TOC, module này không có Enterprise Lab riêng — đây là nền tảng kiến thức được dùng lại trực tiếp ở Enterprise Lab của Module 27–28 (khi cần chẩn đoán một trong 3 VM không boot được).
> - **Learning Review:** systemd chỉ giới thiệu vai trò là PID 1 và target ở mức cần thiết cho troubleshooting boot; kiến trúc unit/dependency đầy đủ dành cho Module 13, tránh nhảy cóc.
> - **ASCII Diagram Check:** Cả 3 sơ đồ (boot sequence, cấu trúc MBR, cấu trúc GPT) đã đo bằng script Python trước khi đưa vào [[03-Architecture]].

## Cấu trúc thư mục

```
04-Boot-Process/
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

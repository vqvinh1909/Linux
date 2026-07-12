---
title: "Module 02 — Virtualization & Lab Setup"
tags: [linux, sysadmin, module-02, basic, virtualization, vagrant]
module: 02
part: "I - Basic"
difficulty: Basic
status: draft
created: 2026-07-12
prerequisites: ["[[../01-Linux-Architecture/README|Module 01]]"]
next: "[[../03-Linux-Installation/README|Module 03]]"
---

# Module 02 — Virtualization & Lab Setup

> [!info] Vị trí trong giáo trình
> Part I — Basic · Module 02/28 · Tiên quyết: [[../01-Linux-Architecture/README|Module 01 — Linux Architecture]]

## Mục lục module

| File | Nội dung |
|---|---|
| [[01-Introduction]] | Giới thiệu, mục tiêu học tập, kiến thức nền cần có trước |
| [[02-Theory]] | Hypervisor Type 1/2, VT-x/AMD-V, virtual hardware, network mode, Vagrant |
| [[03-Architecture]] | Kiến trúc ảo hóa, thành phần Vagrant, workflow `vagrant up`, internal working |
| [[04-Commands]] | `vagrant init/up/ssh/halt/destroy/status`, `VBoxManage` |
| [[05-Labs]] | Lab Beginner → Advanced (dựng 3 VM trống bằng Vagrant — Mini Project) |
| [[06-Troubleshooting]] | VT-x chưa bật BIOS, lỗi network mode, Vagrant box lỗi |
| [[07-Interview]] | Câu hỏi phỏng vấn về ảo hóa và Vagrant |
| [[08-Summary]] | Tóm tắt, key takeaways, cầu nối sang Module 03 |

## Learning Objectives (tổng)

Sau khi hoàn thành module này, người học phải:

1. Giải thích được vì sao cần môi trường lab ảo hóa trước khi thực hành cài đặt/cấu hình Linux thật, thay vì cài trực tiếp lên máy vật lý.
2. Phân biệt kiến trúc **Hypervisor Type 1 (bare-metal)** và **Type 2 (hosted)**, nêu được đại diện của mỗi loại và use case phù hợp.
3. Giải thích vai trò của **hardware-assisted virtualization** (Intel VT-x / AMD-V) — vì sao ảo hóa hiện đại cần đến hỗ trợ phần cứng CPU.
4. Cài đặt được một hypervisor Type 2 (VMware Workstation Pro hoặc VirtualBox) và tạo một VM thủ công qua giao diện.
5. Giải thích và cấu hình được các chế độ mạng ảo cơ bản: NAT, Bridged, Host-only.
6. Cài đặt và sử dụng được **Vagrant** để định nghĩa và dựng VM theo cách khai báo (declarative), tái lập được (reproducible) — kỹ năng nền tảng cho việc dựng lab nhiều máy ở các module sau.

## Self-Review (theo quy trình bắt buộc — xem quy tắc)

> [!note] Đánh giá nội bộ
> - **Technical Accuracy:** Đã xác minh qua WebSearch trước khi viết: VMware Workstation Pro miễn phí cho mọi đối tượng (kể cả thương mại) từ 11/2024 sau khi Broadcom tiếp quản, phân phối qua tài khoản Broadcom (không phải VMware account cũ); VirtualBox bản ổn định mới nhất 7.2.12 (30/06/2026); Vagrant vẫn được HashiCorp duy trì tích cực tại 07/2026. Đây đều là thông tin có tính thời sự cao (thay đổi giấy phép, tổ chức lại phân phối) nên bắt buộc phải search thay vì dùng kiến thức cũ.
> - **Completeness:** Đủ Khái niệm, Kiến trúc, Thành phần, Workflow, Internal Working, Command, Parameters, Examples, Labs, Troubleshooting, Common Mistakes, Interview, Best Practices, Security Notes, Performance Notes, FAQ, Summary, Ưu điểm/Nhược điểm (Type 1 vs Type 2).
> - **Enterprise Review:** Lab Enterprise ở module này ghi rõ "không áp dụng" theo đúng TOC đã duyệt — 3 VM dựng ở Lab Advanced (Mini Project) mới chỉ là hạ tầng trống, sẽ được cài OS thật ở Module 03 và cấu hình vai trò thật dần qua các module, hoàn thiện ở Module 28.
> - **Learning Review:** Không giả định người học đã biết ảo hóa; giải thích từ khái niệm hypervisor là gì trước khi vào Vagrant.
> - **ASCII Diagram Check:** Mọi sơ đồ đã đo bằng script Python xác nhận căn chỉnh cột trước khi đưa vào file (chi tiết cuối [[03-Architecture]]).

## Cấu trúc thư mục

```
02-Virtualization-Lab-Setup/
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

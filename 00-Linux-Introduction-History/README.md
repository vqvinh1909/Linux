---
title: "Module 00 — Linux Introduction & History"
tags: [linux, sysadmin, module-00, basic, history, gnu-linux]
module: 00
part: "I - Basic"
difficulty: Basic
status: draft
created: 2026-07-12
prerequisites: []
next: "[[../01-Linux-Architecture/README|Module 01]]"
---

# Module 00 — Linux Introduction & History

> [!info] Vị trí trong giáo trình
> Part I — Basic · Module 00/28 · Không có tiên quyết (module đầu tiên).

## Mục lục module

| File | Nội dung |
|---|---|
| [[01-Introduction]] | Giới thiệu, mục tiêu học tập, kiến thức nền cần có trước |
| [[02-Theory]] | Lịch sử Unix → GNU → Linux, triết lý, giấy phép |
| [[03-Architecture]] | Khái niệm, kiến trúc, thành phần, workflow, internal working |
| [[04-Commands]] | Các lệnh nhận diện hệ thống: uname, hostnamectl, os-release |
| [[05-Labs]] | Lab Beginner, Intermediate (Advanced/Enterprise: không áp dụng, xem ghi chú) |
| [[06-Troubleshooting]] | Nhầm lẫn khái niệm thường gặp + 1 tình huống chẩn đoán thực tế |
| [[07-Interview]] | Câu hỏi phỏng vấn liên quan tới module này |
| [[08-Summary]] | Tóm tắt, key takeaways, cầu nối sang Module 01 |

## Learning Objectives (tổng)

Sau khi hoàn thành module này, người học phải:

1. Giải thích được sự khác biệt giữa Unix, GNU, Linux kernel, và "một bản phân phối Linux" (distro) — đây là ba khái niệm hay bị gộp nhầm làm một.
2. Trình bày được nguồn gốc lịch sử dẫn tới sự tồn tại của Linux ngày nay, và vì sao lịch sử này ảnh hưởng đến cách Linux được cấp phép và phát triển hiện tại.
3. Phân loại được các họ distro chính (Debian family, RHEL family, SUSE family) và biết một hệ thống đang chạy distro nào bằng lệnh thực tế.
4. Giải thích triết lý thiết kế Unix/Linux và vì sao triết lý này vẫn định hình cách sysadmin thao tác với hệ thống ngày nay (ví dụ: "everything is a file", công cụ nhỏ kết hợp qua pipe).

## Self-Review (bắt buộc theo quy trình)

> [!note] Đánh giá nội bộ trước khi đóng module
> - **Technical Accuracy:** Nội dung dựa trên tài liệu GNU Project, kernel.org, và tài liệu chính thức của Debian/Red Hat/SUSE. Không có số liệu hiệu năng hay benchmark nào được đưa ra trong module này (module lý thuyết/lịch sử), do đó không có rủi ro "bịa thông số".
> - **Completeness:** Đã bao phủ đủ: lịch sử, triết lý, kiến trúc khái quát, phân loại distro, lệnh nhận diện hệ thống, lab, troubleshooting, interview, best practice, security note, performance note.
> - **Enterprise Review:** Ở mức module giới thiệu, "Enterprise Lab" không áp dụng được một cách có ý nghĩa (chưa có kỹ năng kỹ thuật để triển khai gì ở quy mô doanh nghiệp) — điều này được ghi rõ thay vì bịa ra một lab không thực chất, đúng theo TOC đã duyệt.
> - **Learning Review:** Không giả định người học biết trước bất kỳ thuật ngữ nào; mọi khái niệm (kernel, shell, distro, GPL...) được định nghĩa trước khi sử dụng.

## Cấu trúc thư mục

```
00-Linux-Introduction-History/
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

---
title: "Module 06 — Filesystem Hierarchy Standard & File Operations"
tags: [linux, sysadmin, module-06, basic, fhs, inode, link]
module: 06
part: "I - Basic"
difficulty: Basic
status: draft
created: 2026-07-12
prerequisites: ["[[../05-Command-Line-Bash/README|Module 05]]"]
next: "[[../07-Text-Processing/README|Module 07]]"
---

# Module 06 — Filesystem Hierarchy Standard & File Operations

> [!info] Vị trí trong giáo trình
> Part I — Basic · Module 06/28 · Tiên quyết: [[../05-Command-Line-Bash/README|Module 05 — Command Line & Bash]]

## Mục lục module

| File | Nội dung |
|---|---|
| [[01-Introduction]] | Giới thiệu, mục tiêu học tập |
| [[02-Theory]] | FHS, inode, hard link vs soft link, wildcard |
| [[03-Architecture]] | Sơ đồ inode/data block, hard vs soft link, cây thư mục FHS |
| [[04-Commands]] | `ls`, `cp`, `mv`, `rm`, `find`, `stat`, `ln` |
| [[05-Labs]] | Xây cây thư mục chuẩn FHS (Mini Project), thực hành link, `find` |
| [[06-Troubleshooting]] | `rm -rf` sai, symlink gãy, hết inode dù còn dung lượng |
| [[07-Interview]] | Câu hỏi phỏng vấn FHS/inode/link |
| [[08-Summary]] | Tóm tắt, cầu nối sang Module 07 |

## Learning Objectives (tổng)

1. Trình bày được vai trò của các thư mục chính trong FHS (`/etc`, `/var`, `/usr`, `/opt`, `/home`, `/tmp`...).
2. Giải thích khái niệm **inode**, phân biệt inode với tên file.
3. Phân biệt **hard link** và **soft link (symlink)** ở cấp độ inode, biết khi nào dùng loại nào.
4. Sử dụng thành thạo `ls`, `cp`, `mv`, `rm`, `find`, `stat`, `ln` với các tùy chọn quan trọng nhất.
5. Xây dựng được một cây thư mục ứng dụng tuân thủ FHS.

## Self-Review (quy tắc tự kiểm tra)

> [!note] Đánh giá nội bộ
> - **Accuracy:** FHS, inode, hard/soft link là kiến thức nền tảng ổn định (Linux Foundation FHS spec, man pages) — không có yếu tố version-specific.
> - **Completeness:** Đủ checklist gồm Ưu/Nhược điểm (hard link vs soft link).
> - **Enterprise:** Không áp dụng theo TOC — nền tảng dùng xuyên suốt các module sau.
> - **ASCII Diagram:** 3 sơ đồ (inode/data block, hard vs soft link, cây thư mục FHS) đã đo bằng script trước khi đưa vào [[03-Architecture]]; cây thư mục dùng ký tự `+ - |` thay vì Unicode box-drawing để tuân thủ quy định ASCII thuần.

## Cấu trúc thư mục

```
06-Filesystem-Hierarchy/
├── README.md ... 08-Summary.md
├── images/ labs/ scripts/
```

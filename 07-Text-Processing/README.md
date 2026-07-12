---
title: "Module 07 — Text Processing Tools"
tags: [linux, sysadmin, module-07, basic, grep, sed, awk]
module: 07
part: "I - Basic"
difficulty: Basic
status: draft
created: 2026-07-12
prerequisites: ["[[../06-Filesystem-Hierarchy/README|Module 06]]"]
next: "[[../08-Archive-Compression/README|Module 08]]"
---

# Module 07 — Text Processing Tools

> [!info] Vị trí trong giáo trình
> Part I — Basic · Module 07/28 · Tiên quyết: [[../06-Filesystem-Hierarchy/README|Module 06 — Filesystem Hierarchy]]

## Mục lục module

| File | Nội dung |
|---|---|
| [[01-Introduction]] | Giới thiệu, mục tiêu học tập |
| [[02-Theory]] | Regex (BRE/ERE), stream editing, field-based processing |
| [[03-Architecture]] | Sơ đồ pipeline xử lý văn bản, chu trình pattern space của `sed` |
| [[04-Commands]] | `grep`, `sed`, `awk`, `cut`, `sort`, `uniq`, `tr`, `xargs` |
| [[05-Labs]] | Lọc log, thay thế hàng loạt, thống kê từ log Nginx/Apache |
| [[06-Troubleshooting]] | Regex không khớp, sed sửa nhầm không backup, awk field sai do delimiter |
| [[07-Interview]] | Câu hỏi phỏng vấn regex/grep/sed/awk |
| [[08-Summary]] | Tóm tắt, cầu nối sang Module 08 |

## Learning Objectives (tổng)

1. Viết được biểu thức chính quy cơ bản và mở rộng (BRE/ERE) để lọc văn bản bằng `grep`.
2. Dùng `sed` để tìm-thay-thế và hiểu chu trình pattern space.
3. Dùng `awk` để xử lý dữ liệu theo field/cột, viết được script AWK ngắn có điều kiện và biến.
4. Kết hợp `cut`, `sort`, `uniq`, `tr`, `xargs` trong pipeline xử lý log thực tế.
5. Phân tích log Nginx/Apache để trích xuất thống kê (top IP, mã lỗi HTTP...).

## Self-Review (quy tắc tự kiểm tra)

> [!note] Đánh giá nội bộ
> - **Accuracy:** đã WebSearch xác nhận Ubuntu mặc định dùng `mawk` (không phải `gawk`) từ 24.04 trở đi, RHEL/Fedora mặc định `gawk` — nêu rõ trong [[04-Commands]] để tránh script AWK dùng GNU extension chạy lỗi trên Ubuntu.
> - **Completeness:** đủ checklist gồm so sánh BRE vs ERE, `grep` vs `awk` vs `sed` (Ưu/Nhược điểm khi nào dùng cái nào).
> - **Enterprise:** Lab phân tích log Nginx thực tế mô phỏng công việc troubleshooting hàng ngày của sysadmin.
> - **ASCII Diagram:** 2 sơ đồ (pipeline xử lý văn bản, chu trình pattern space `sed`) đã đo bằng script trước khi đưa vào [[03-Architecture]].

## Cấu trúc thư mục

```
07-Text-Processing/
├── README.md ... 08-Summary.md
├── images/ labs/ scripts/
```

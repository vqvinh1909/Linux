---
title: "Module 08 — Archive & Compression"
tags: [linux, sysadmin, module-08, basic, tar, gzip, xz, zstd]
module: 08
part: "I - Basic"
difficulty: Basic
status: draft
created: 2026-07-12
prerequisites: ["[[../07-Text-Processing/README|Module 07]]"]
next: "[[../09-User-Group-Management/README|Module 09]]"
---

# Module 08 — Archive & Compression

> [!info] Vị trí trong giáo trình
> Part I — Basic · Module 08/28 · Tiên quyết: [[../07-Text-Processing/README|Module 07 — Text Processing Tools]]

## Mục lục module

| File | Nội dung |
|---|---|
| [[01-Introduction]] | Giới thiệu, mục tiêu học tập |
| [[02-Theory]] | Archive vs Compression, thuật toán nén, đánh đổi tốc độ/tỉ lệ nén |
| [[03-Architecture]] | Sơ đồ quy trình `tar` + nén, cấu trúc archive nhiều lớp |
| [[04-Commands]] | `tar`, `gzip`, `bzip2`, `xz`, `zstd`, `zip`/`unzip` |
| [[05-Labs]] | Đóng gói backup, nén log xoay vòng, so sánh tỉ lệ nén thực tế |
| [[06-Troubleshooting]] | Archive hỏng giữa chừng, hết dung lượng khi giải nén, sai định dạng nén |
| [[07-Interview]] | Câu hỏi phỏng vấn tar/gzip/xz/zstd |
| [[08-Summary]] | Tóm tắt, cầu nối sang Module 09 |

## Learning Objectives (tổng)

1. Phân biệt rõ **archiving** (gộp nhiều file thành một) và **compression** (giảm dung lượng) — hai việc `tar` làm riêng biệt dù thường dùng chung.
2. So sánh được gzip, bzip2, xz, zstd về tốc độ, tỉ lệ nén, mức dùng CPU/RAM, và biết chọn thuật toán phù hợp tình huống.
3. Sử dụng thành thạo `tar` để tạo, liệt kê, giải nén archive kết hợp các thuật toán nén khác nhau.
4. Nén/giải nén file đơn lẻ bằng `gzip`, `xz`, `zstd`; xử lý file `.zip` tương thích Windows.
5. Áp dụng vào tình huống thực tế: đóng gói backup, nén log xoay vòng (logrotate).

## Self-Review (quy tắc tự kiểm tra)

> [!note] Đánh giá nội bộ
> - **Accuracy:** đã WebSearch xác nhận tính đến 07/2026, `zstd` đã trở thành lựa chọn cân bằng tốc độ/tỉ lệ nén được khuyến nghị cho hầu hết workload server, được Fedora/Ubuntu/Arch dùng làm nén gói mặc định; GNU tar (từ 1.31) hỗ trợ `--zstd` gốc — module cập nhật `zstd` ngang hàng gzip/bzip2/xz thay vì chỉ nhắc tới ba thuật toán cũ.
> - **Completeness:** đủ bảng so sánh Ưu/Nhược điểm 4 thuật toán nén (gzip/bzip2/xz/zstd).
> - **Enterprise:** Lab đóng gói backup mô phỏng quy trình sao lưu thực tế, liên hệ trước Module 23 — Backup & Restore Strategy.
> - **ASCII Diagram:** 2 sơ đồ (quy trình tar+nén, cấu trúc archive nhiều lớp) đã đo bằng script trước khi đưa vào [[03-Architecture]].

## Cấu trúc thư mục

```
08-Archive-Compression/
├── README.md ... 08-Summary.md
├── images/ labs/ scripts/
```

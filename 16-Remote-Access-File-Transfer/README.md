---
title: "Module 16 — Remote Access & File Transfer"
tags: [linux, sysadmin, module-16, intermediate, ssh, scp, sftp, rsync]
module: 16
part: "II - Intermediate"
difficulty: Intermediate
status: draft
created: 2026-07-12
prerequisites: ["[[../15-Networking-Fundamentals/README|Module 15]]"]
next: "[[../17-DNS-Name-Resolution/README|Module 17]]"
---

# Module 16 — Remote Access & File Transfer

> [!info] Vị trí trong giáo trình
> Part II — Intermediate · Module 16/28 · Tiên quyết: [[../15-Networking-Fundamentals/README|Module 15 — Networking Fundamentals]]

## Mục lục module

| File | Nội dung |
|---|---|
| [[01-Introduction]] | Giới thiệu, mục tiêu học tập |
| [[02-Theory]] | SSH protocol, mã hóa bất đối xứng, key exchange, SCP/SFTP/rsync |
| [[03-Architecture]] | Sơ đồ bắt tay SSH, luồng xác thực bằng key |
| [[04-Commands]] | `ssh`, `ssh-keygen`, `ssh-copy-id`, `scp`, `sftp`, `rsync`, SSH config |
| [[05-Labs]] | Tạo SSH key, đăng nhập không mật khẩu, đồng bộ file bằng rsync, port forwarding |
| [[06-Troubleshooting]] | Permission denied (publickey), host key thay đổi, kết nối SSH bị treo |
| [[07-Interview]] | Câu hỏi phỏng vấn SSH/remote access |
| [[08-Summary]] | Tóm tắt, cầu nối sang Module 17 |

## Learning Objectives (tổng)

1. Giải thích cơ chế SSH: mã hóa bất đối xứng, trao đổi khóa, xác minh host key.
2. Tạo và quản lý cặp khóa SSH, cấu hình đăng nhập không cần mật khẩu an toàn.
3. Phân biệt SCP, SFTP, rsync — khi nào dùng công cụ nào.
4. Cấu hình `~/.ssh/config` để đơn giản hóa truy cập nhiều server.
5. Sử dụng SSH port forwarding (local/remote/dynamic) cho các tình huống truy cập gián tiếp.

## Self-Review (quy tắc tự kiểm tra)

> [!note] Đánh giá nội bộ
> - **Accuracy:** đã WebSearch xác nhận OpenSSH đã deprecate giao thức SCP từ bản 9.0 (04/2022) — lệnh `scp` hiện đại dùng SFTP protocol bên dưới theo mặc định, giữ lại chỉ để tương thích ngược; Ed25519 là loại khóa được khuyến nghị hiện nay thay vì RSA (trừ khi cần tương thích hệ thống rất cũ, OpenSSH < 6.5). Module cập nhật đúng khuyến nghị này thay vì mặc định dạy RSA như tài liệu cũ.
> - **Completeness:** đủ bảng so sánh Ưu/Nhược điểm SCP vs SFTP vs rsync.
> - **Enterprise:** Lab cấu hình SSH key-based auth + disable password login cho cụm 3 VM mô phỏng đúng bước hardening truy cập chuẩn doanh nghiệp.
> - **ASCII Diagram:** 2 sơ đồ (bắt tay SSH, luồng xác thực public key) đã đo bằng script trước khi đưa vào [[03-Architecture]].

## Cấu trúc thư mục

```
16-Remote-Access-File-Transfer/
├── README.md ... 08-Summary.md
├── images/ labs/ scripts/
```

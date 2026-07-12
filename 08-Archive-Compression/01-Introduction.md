---
title: "01 - Introduction"
module: 08
tags: [linux, sysadmin, module-08, introduction]
---

# 01 — Giới thiệu

## Giới thiệu

Backup hàng đêm, chuyển log sang server lưu trữ dài hạn, đóng gói mã nguồn để deploy — tất cả đều cần nén và đóng gói dữ liệu. Nhiều người mới nhầm lẫn "nén" và "đóng gói" là một việc, dẫn tới hiểu sai vì sao `tar` cần thêm cờ `-z`/`-J` mới thực sự nén được. Module này tách bạch hai khái niệm và trang bị bộ công cụ nén dùng hàng ngày trong vận hành hệ thống.

## Mục tiêu học tập

Xem [[README]]. Tóm tắt: archive vs compression, `tar/gzip/bzip2/xz/zstd/zip`, đóng gói backup.

## Kiến thức nền cần có trước

- Đã hoàn thành [[../07-Text-Processing/README|Module 07]]: biết dùng pipe để nối lệnh.
- Hiểu khái niệm FHS/inode từ [[../06-Filesystem-Hierarchy/README|Module 06]] — hữu ích khi giải thích vì sao archive giữ được permission/owner của file gốc.

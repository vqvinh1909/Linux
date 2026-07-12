---
title: "01 - Introduction"
module: 12
tags: [linux, sysadmin, module-12, introduction]
---

# 01 — Giới thiệu

## Giới thiệu

Cài phần mềm trên Linux không phải là tải file cài đặt từ website rồi double-click như Windows — nó là một hệ sinh thái có tổ chức: package được đóng gói chuẩn hóa, ký số để xác minh nguồn gốc, phân phối qua repository, và một công cụ trung tâm tự động giải quyết dependency. Hiểu đúng cơ chế này giúp sysadmin cài đặt an toàn, gỡ lỗi khi package "xung đột", và tự dựng repository nội bộ cho môi trường doanh nghiệp không có Internet trực tiếp.

## Mục tiêu học tập

Xem [[README]]. Tóm tắt: package/repository/dependency, GPG signing, `apt`/`dpkg` vs `dnf`/`rpm`.

## Kiến thức nền cần có trước

- Đã hoàn thành [[../11-Process-Management/README|Module 11]].
- Hiểu khái niệm nén/đóng gói từ [[../08-Archive-Compression/README|Module 08]] — package thực chất là một dạng archive có cấu trúc.

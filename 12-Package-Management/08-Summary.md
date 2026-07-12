---
title: "08 - Summary"
module: 12
tags: [linux, sysadmin, module-12, summary]
---

# 08 — Tóm tắt

Module này xây nền tảng cài đặt phần mềm đúng chuẩn: package manager cấp thấp (`dpkg`/`rpm`) thao tác trực tiếp file package, cấp cao (`apt`/`dnf`) thêm khả năng tải từ repository và tự động giải quyết dependency. Repository tách riêng metadata index (nhẹ, đồng bộ thường xuyên) và package file thật (nặng, chỉ tải khi cần), mọi package được xác minh GPG trước khi cài để đảm bảo tính toàn vẹn. DNF5 (viết lại C++) nay là mặc định trên Fedora 41+/RHEL 10/Rocky 10/AlmaLinux 10, thay thế DNF4 Python cũ.

**Điểm cần nhớ:**
- Luôn `apt update`/`dnf makecache` trước khi cài để tránh phiên bản cache lỗi thời.
- `apt upgrade` không cài/gỡ thêm package; `full-upgrade` thì có.
- Không bao giờ tắt kiểm tra GPG trên repository sản xuất kết nối Internet.
- `dpkg -i` thiếu dependency → `apt install -f` để tự sửa.
- `apt purge` khác `apt remove` ở việc xóa luôn file cấu hình.

**Tiếp theo:** [[../13-systemd-In-Depth/README|Module 13 — systemd In-Depth]] đào sâu vào hệ thống init/service manager mà chính các package vừa cài đặt (ví dụ `nginx`) sẽ đăng ký chạy như một service.

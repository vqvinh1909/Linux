---
title: "08 - Summary"
module: 09
tags: [linux, sysadmin, module-09, summary]
---

# 08 — Tóm tắt

Module này xây nền tảng quản lý danh tính và quyền truy cập: `/etc/passwd` khai báo tài khoản (không chứa mật khẩu thật), `/etc/shadow` lưu hash mật khẩu và chính sách hết hạn, `/etc/group` quản lý nhóm. Kernel và filesystem chỉ nhận diện user qua **UID số**, tên chỉ là lớp ánh xạ tiện dụng. `sudo` khác `su` ở cơ chế xác thực (mật khẩu của ai) và khả năng audit/phân quyền chi tiết — đây là lý do `sudo` gần như luôn là lựa chọn chuẩn trong môi trường doanh nghiệp, cấu hình qua `visudo` và ưu tiên tổ chức theo `/etc/sudoers.d/` cùng phân quyền theo nhóm.

**Điểm cần nhớ:**
- `x` trong `/etc/passwd` nghĩa là mật khẩu thật nằm ở `/etc/shadow`.
- UID 0 luôn là root; UID ≥ 1000 (mặc định) là user thường; UID hệ thống nằm giữa.
- Luôn `usermod -aG`, không bao giờ `usermod -G` (mất nhóm cũ).
- Luôn `visudo`, không sửa `/etc/sudoers` bằng editor thường.
- Tài khoản dịch vụ: shell `nologin`.

**Tiếp theo:** [[../10-Permission-ACL-Umask/README|Module 10 — Permission, ACL, umask]] sẽ dùng chính khái niệm UID/GID vừa học ở đây để giải thích cách Linux quyết định ai được đọc/ghi/thực thi một file.

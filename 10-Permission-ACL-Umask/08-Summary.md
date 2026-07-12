---
title: "08 - Summary"
module: 10
tags: [linux, sysadmin, module-10, summary]
---

# 08 — Tóm tắt

Module này giải thích cơ chế Linux quyết định ai được đọc/ghi/thực thi một file: mô hình owner/group/other với 3 bit rwx mỗi nhóm (biểu diễn octal), kernel kiểm tra theo thứ tự cố định và dừng ở lần khớp đầu tiên. Ba bit đặc biệt SUID/SGID/Sticky giải quyết các bài toán cụ thể (chạy với quyền owner, kế thừa group thư mục, bảo vệ file trong thư mục dùng chung). `umask` kiểm soát quyền mặc định khi tạo mới. Khi mô hình owner/group/other không đủ linh hoạt cho nhiều nhóm quyền khác nhau trên cùng một tài nguyên, ACL (`getfacl`/`setfacl`) là công cụ chuẩn — POSIX ACL vẫn là chuẩn production duy nhất trên ext4/XFS/Btrfs, `richacl` chưa từng vào mainline kernel.

**Điểm cần nhớ:**
- Quyền xóa file phụ thuộc quyền `w` trên thư mục chứa, không phải trên file.
- Kernel dừng ở bước khớp đầu tiên (root → owner → group → other) — owner hẹp hơn group vẫn chỉ được dùng quyền owner.
- SUID = chạy với quyền owner; SGID trên thư mục = file mới kế thừa group thư mục; Sticky = chỉ owner file mới xóa được.
- `chmod` trên file có ACL có thể vô tình sửa ACL mask.

**Tiếp theo:** [[../11-Process-Management/README|Module 11 — Process Management, Job Control, Signals]] chuyển sang góc nhìn tiến trình — nơi UID/GID vừa học ở Module 09-10 quyết định một tiến trình được phép làm gì.

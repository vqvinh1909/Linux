---
title: "08 - Summary"
module: 05
tags: [linux, sysadmin, module-05, summary]
next: "[[../06-Filesystem-Hierarchy/README|Module 06 - Filesystem Hierarchy Standard]]"
---

# 08 — Tổng kết Module 05

## Key Takeaways

- **Shell** là chương trình user space đọc lệnh và tạo tiến trình thực thi qua `fork`/`execve` — không phải kernel.
- **Biến shell** không truyền cho tiến trình con; **biến môi trường** (`export`) thì có.
- **PATH** quyết định shell tìm chương trình ở đâu; thư mục hiện tại (`.`) cố ý không nằm trong PATH mặc định vì lý do bảo mật.
- **Builtin** (`cd`, `echo`, `export`...) chạy trong chính tiến trình shell; **external command** (`ls`, `grep`...) cần `fork`/`execve` tạo tiến trình mới.
- **Redirection** (`>`, `>>`, `<`, `2>`) nối luồng dữ liệu với **file**; **pipe** (`|`) nối trực tiếp hai tiến trình qua buffer RAM do kernel quản lý.
- Shell startup file khác nhau theo login/non-login: `.bash_profile` (login) vs `.bashrc` (non-login interactive) — nguyên nhân phổ biến của "alias biến mất khi SSH".

## Liên kết kiến thức

- Redirection/pipe sẽ dùng liên tục ngay từ **Module 06** (file operations) và đặc biệt ở **Module 07 — Text Processing Tools**.
- Cơ chế environment khi chạy qua cron sẽ mở rộng đầy đủ ở **Module 11 — Process Management, Job Control**.
- `.bashrc` cá nhân hóa ở Lab 3 sẽ tiếp tục được mở rộng khi học **Module 22 — Shell Scripting & Automation**.

## Điều kiện hoàn thành module

- [ ] Hoàn thành Lab 1–3 ở [[05-Labs]], có file `.bashrc` cá nhân hóa hoàn chỉnh.
- [ ] Tự trả lời được toàn bộ câu hỏi Junior ở [[07-Interview]] mà không cần xem lại tài liệu.
- [ ] Giải thích được (không nhìn tài liệu) vì sao `cd` bắt buộc phải là shell builtin.

---

**Module tiếp theo:** [[../06-Filesystem-Hierarchy/README|Module 06 — Filesystem Hierarchy Standard]]

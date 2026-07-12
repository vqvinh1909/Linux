---
title: "05 - Labs"
module: 05
tags: [linux, sysadmin, module-05, labs, bashrc]
---

# 05 — Labs

## Lab 1 — Beginner: Khám phá PATH và Builtin vs External

**Mục tiêu:** Củng cố kiến thức PATH và phân loại lệnh ở [[02-Theory]].

**Các bước:**

1. `echo $PATH`, liệt kê từng thư mục, giải thích thứ tự ưu tiên.
2. Chạy `type` cho ít nhất 5 lệnh khác nhau (`cd`, `ls`, `echo`, `grep`, `export`) — phân loại builtin/external.
3. Tạo một script đơn giản trong thư mục hiện tại (`echo "hello" > myscript.sh`), thử chạy `myscript.sh` (kỳ vọng lỗi "command not found"), rồi chạy `./myscript.sh` — giải thích vì sao có sự khác biệt dựa trên kiến thức PATH.

**Kết quả cần đạt:** Giải thích được chính xác vì sao `./myscript.sh` chạy được còn `myscript.sh` thì không.

## Lab 2 — Beginner: Redirection và Pipe

**Mục tiêu:** Thực hành phân biệt `>`/`>>` và pipe.

**Các bước:**

1. `echo "dong 1" > test.txt`, xem nội dung. Chạy lại `echo "dong 2" > test.txt` — quan sát nội dung cũ bị mất (ghi đè).
2. Chạy `echo "dong 3" >> test.txt` — quan sát nội dung được nối thêm, không mất dòng trước.
3. Thử `ls /thumuc-khong-ton-tai 2> error.log` — xem nội dung `error.log`, xác nhận lỗi được chuyển hướng thay vì hiện ra màn hình.
4. Kết hợp pipe: `cat /etc/passwd | grep bash | wc -l` — giải thích từng bước dữ liệu được xử lý qua 3 lệnh.

**Kết quả cần đạt:** Không còn nhầm lẫn `>` và `>>`, hiểu rõ dữ liệu "chảy" qua pipe như thế nào.

## Lab 3 — Intermediate: Tùy chỉnh `.bashrc` cá nhân (Mini Project của module)

**Mục tiêu:** Đây là Mini Project theo Master TOC — cá nhân hóa `.bashrc` với alias, PATH, prompt riêng.

**Yêu cầu:** Thêm vào `~/.bashrc`:

```bash
# --- Alias tự chọn (ít nhất 5) ---
alias ll='ls -la'
alias gs='git status'
alias update='sudo apt update && sudo apt upgrade -y'   # doi lenh phu hop distro dang dung
alias ..='cd ..'
alias h='history'

# --- Thêm thư mục cá nhân vào PATH ---
export PATH="$HOME/.local/bin:$PATH"

# --- Tùy chỉnh prompt (PS1) hiển thị user, host, thư mục hiện tại ---
export PS1='\u@\h:\w\$ '
```

**Các bước:**

1. Thêm nội dung trên (điều chỉnh theo sở thích cá nhân) vào cuối `~/.bashrc`.
2. Chạy `source ~/.bashrc` để áp dụng ngay không cần mở lại terminal.
3. Xác nhận alias hoạt động (`ll`, `gs`...), xác nhận `echo $PATH` có chứa `~/.local/bin`, xác nhận prompt đã đổi theo `PS1` mới.
4. Mở một terminal/tab mới (không phải `source`), xác nhận cấu hình vẫn tự động có hiệu lực — chứng minh `.bashrc` được nạp tự động cho shell tương tác mới.

**Kết quả cần đạt:** File `.bashrc` cá nhân hóa hoàn chỉnh, lưu bản sao vào [[scripts/README|scripts/]] để tái sử dụng khi cài đặt máy mới sau này.

## Lab 4 — Enterprise: Không áp dụng ở module này

> [!note] Vì sao không có Enterprise Lab
> Theo TOC, kỹ năng dòng lệnh là công cụ nền dùng xuyên suốt mọi module — không có kịch bản "enterprise" tách biệt ở mức module cơ bản này. Kỹ năng này sẽ áp dụng trực tiếp khi viết script vận hành ở Module 22 và trong mọi Enterprise Lab từ đó trở đi.

---
title: "03 - Architecture"
module: 05
tags: [linux, sysadmin, module-05, architecture, shell, startup-files, pipe]
---

# 03 — Khái niệm, Kiến trúc, Thành phần

## Khái niệm

Shell chỉ là một tiến trình user space bình thường — điều làm nó "đặc biệt" không phải quyền hạn, mà là **các file cấu hình nó tự động đọc lúc khởi động**, quyết định alias/PATH/prompt nào có sẵn trong phiên làm việc của bạn.

## Kiến trúc: Shell Startup Files

| File | Đọc khi nào |
|---|---|
| `/etc/profile` | Login shell (mọi user), thường gọi thêm các file trong `/etc/profile.d/` |
| `~/.bash_profile` (hoặc `~/.profile` nếu không có) | Login shell, riêng từng user |
| `~/.bashrc` | Non-login **interactive** shell (ví dụ mở thêm terminal/tab) |
| `/etc/bash.bashrc` | Tương đương `.bashrc` nhưng áp dụng toàn hệ thống (mọi user), Debian-family |

Quy ước phổ biến (không bắt buộc nhưng rất thường gặp): `~/.bash_profile` sẽ tự `source ~/.bashrc` ở cuối file, để login shell **cũng** có được alias/hàm định nghĩa trong `.bashrc` — tránh phải định nghĩa hai lần.

> [!note] SSH login thường là loại shell nào
> Khi bạn `ssh user@host`, shell được tạo ra là **login + interactive shell** — đọc `/etc/profile` rồi `~/.bash_profile` (không tự đọc `~/.bashrc` trừ khi `.bash_profile` chủ động gọi nó). Đây là lý do một số alias "biến mất" khi SSH vào máy nếu `.bash_profile` không gọi `.bashrc` — nhầm lẫn rất phổ biến, xử lý ở [[06-Troubleshooting]].

## Thành phần: File Descriptor chuẩn của mọi tiến trình

| fd | Tên | Mặc định | Redirection tương ứng |
|---|---|---|---|
| `0` | stdin | Bàn phím | `<` |
| `1` | stdout | Màn hình | `>`, `>>` |
| `2` | stderr | Màn hình | `2>`, `2>>` |

> [!warning] Ghi chú minh bạch về sơ đồ ASCII ở phần này
> Ban đầu module này dự định có một sơ đồ ASCII dạng nhánh minh họa fd 0/1/2 (một tiến trình, một luồng vào, hai luồng ra). Khi đo bằng script theo đúng quy trình tự kiểm tra, sơ đồ nhánh bị lệch cột không đáng tin cậy để đưa vào tài liệu. Thay vì cố sửa tay (dễ sai lại) hoặc để một sơ đồ lỗi, bảng ở trên được dùng thay thế — truyền tải đủ thông tin mà không có rủi ro hiển thị sai trong Obsidian.

## Workflow: Cơ chế Pipe ở mức kernel

```
+----------------------------------------+
|                  cmd1                  |
|          vi du: cat file.log           |
+----------------------------------------+
                     |
                     v
+----------------------------------------+
|          Pipe buffer (kernel)          |
| vung dem trong RAM, quan ly boi kernel |
+----------------------------------------+
                     |
                     v
+----------------------------------------+
|                  cmd2                  |
|           vi du: grep ERROR            |
+----------------------------------------+
```

Khi shell gặp `cmd1 | cmd2`, nó thực hiện (liên hệ trực tiếp system call đã học ở Module 01):

1. Gọi syscall `pipe()` để kernel tạo một **pipe buffer** trong RAM, trả về hai file descriptor: một để ghi, một để đọc.
2. `fork()` hai tiến trình con cho `cmd1` và `cmd2`.
3. Ở tiến trình `cmd1`, dùng `dup2()` để "ép" fd 1 (stdout) trỏ vào đầu ghi của pipe thay vì màn hình.
4. Ở tiến trình `cmd2`, dùng `dup2()` để "ép" fd 0 (stdin) trỏ vào đầu đọc của pipe thay vì bàn phím.
5. `execve()` cả hai chương trình — chúng chạy mà **không hề biết** mình đang được nối pipe, vì với chúng, đơn giản chỉ là đọc/ghi fd 0/1 như bình thường.

Đây là minh chứng rõ ràng cho triết lý thiết kế Unix: chương trình không cần biết gì về pipe — toàn bộ "phép thuật" nằm ở chỗ shell sắp xếp lại file descriptor trước khi chương trình chạy.

## Internal Working: PATH search chi tiết

Khi shell nhận một lệnh không chứa dấu `/` (ví dụ `ls`, không phải `./ls` hay `/bin/ls`), nó thực hiện:

1. Kiểm tra lệnh có phải shell builtin không (nếu có, chạy ngay, không tra PATH).
2. Kiểm tra lệnh có khớp alias không (nếu có, thay thế văn bản rồi xử lý lại từ đầu).
3. Nếu không phải builtin/alias, tách chuỗi `PATH` theo dấu `:`, tra tuần tự từng thư mục, dừng lại ở file thực thi đầu tiên tìm thấy.
4. Bash còn duy trì một **bảng băm (hash table)** ghi nhớ vị trí đã tìm thấy cho các lệnh đã chạy trước đó trong phiên, để lần gọi sau không cần quét lại toàn bộ PATH — xem bằng lệnh `hash` (không tra cứu chi tiết ở module này, chỉ cần biết nó tồn tại để giải thích vì sao đôi khi cài lệnh mới cùng tên nhưng shell hiện tại vẫn chạy nhầm bản cũ cho tới khi `hash -r`).

## Best Practices

- Alias/hàm/PATH tùy chỉnh cá nhân đặt trong `~/.bashrc`, đảm bảo `.bash_profile` có gọi `source ~/.bashrc` để nhất quán giữa SSH login và mở terminal thêm.
- Trên script tự động hóa, luôn khai báo đúng shebang (`#!/bin/bash` nếu dùng cú pháp riêng của bash, không phải `#!/bin/sh`).
- Không thêm thư mục hiện tại (`.`) vào `PATH` — đây là rủi ro bảo mật cổ điển (xem Security Notes).

## Security Notes

- **Không bao giờ** thêm `.` (thư mục hiện tại) vào `PATH`, đặc biệt không đặt ở đầu `PATH`. Nếu làm vậy, một kẻ tấn công có thể đặt một file độc hại tên trùng lệnh phổ biến (ví dụ `ls`) vào một thư mục bạn hay `cd` vào, và bạn vô tình chạy mã độc thay vì lệnh hệ thống thật.
- Với môi trường nhiều user dùng chung, cẩn trọng khi `export` biến môi trường chứa thông tin nhạy cảm (API key, mật khẩu) — như đã nhắc ở [[02-Theory]], mọi user có quyền đọc `/proc/[PID]/environ` của tiến trình đó (tùy cấu hình quyền) đều xem được.

## Performance Notes

- Alias và biến shell không tốn chi phí đáng kể. Nhưng có quá nhiều lệnh nặng (gọi chương trình ngoài, truy vấn mạng...) trong `.bashrc` sẽ làm **mọi** terminal mới mở chậm đi rõ rệt, vì `.bashrc` được đọc lại mỗi lần mở shell tương tác mới.
- Pipe nhanh hơn ghi/đọc qua file trung gian vì hoàn toàn xử lý trong RAM qua kernel buffer, không có chi phí I/O đĩa.

---

> [!note] Ghi chú tự kiểm tra ASCII diagram
> Sơ đồ pipe trong file này đã được dựng bằng script Python, đo `len()` xác nhận căn chỉnh trước khi đưa vào — theo quy tắc tự kiểm tra. Sơ đồ fd 0/1/2 dạng nhánh đã thử nhưng không đạt yêu cầu căn chỉnh, đã thay bằng bảng (xem ghi chú minh bạch ở phần Thành phần).

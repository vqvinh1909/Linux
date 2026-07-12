---
title: "02 - Theory"
module: 05
tags: [linux, sysadmin, module-05, theory, shell, bash, path, redirection]
---

# 02 — Lý thuyết: Shell, PATH, Redirection, Pipe

## Kiến thức nền: Shell là gì

**Shell** là một chương trình user space bình thường (không có gì đặc biệt về quyền hạn so với chương trình khác — liên hệ kernel space/user space đã học ở Module 01) có nhiệm vụ: đọc lệnh bạn gõ, phân tích cú pháp, và yêu cầu kernel tạo tiến trình mới để thực thi lệnh đó (qua system call `fork`/`execve` — đã thấy sơ đồ ở Module 00). Shell là **giao diện dòng lệnh**, không phải kernel, không phải hệ điều hành.

### Các loại shell phổ biến

| Shell | Ghi chú |
|---|---|
| **sh** (Bourne Shell) | Shell gốc nguyên thủy trên Unix, chuẩn POSIX dựa trên đặc tả hành vi của nó |
| **bash** (Bourne Again SHell) | Shell mặc định phổ biến nhất trên distro Linux hiện đại, do dự án GNU phát triển, tương thích ngược với `sh` nhưng có nhiều tính năng mở rộng |
| **dash** (Debian Almquist Shell) | Nhỏ gọn, khởi động nhanh, tuân thủ POSIX nghiêm ngặt hơn bash — Debian/Ubuntu dùng làm `/bin/sh` mặc định (không phải bash) |
| **zsh** | Nhiều tính năng nâng cao (auto-completion mạnh, plugin), phổ biến làm shell tùy chọn cho người dùng thích tùy biến sâu |

> [!warning] Vì sao script viết `#!/bin/sh` có thể chạy khác nhau giữa các distro
> Trên nhiều distro, `/bin/sh` là **symlink trỏ tới bash** (khi đó bash tự nhận diện được gọi dưới tên `sh` và giới hạn một số tính năng mở rộng). Nhưng trên Debian/Ubuntu, `/bin/sh` trỏ tới **dash**, không phải bash — một script dùng cú pháp mở rộng riêng của bash (bashism) nhưng khai báo shebang `#!/bin/sh` sẽ **lỗi hoặc chạy sai** trên Debian/Ubuntu dù chạy đúng trên distro khác. Quy tắc an toàn: nếu script cần tính năng riêng của bash, khai báo đúng `#!/bin/bash`, không dùng `#!/bin/sh`.

## Prompt và các loại Shell (Interactive/Non-interactive, Login/Non-login)

Prompt (dấu nhắc lệnh, ví dụ `user@host:~$`) được cấu hình qua biến `PS1`. Shell còn được phân loại theo hai trục độc lập:

- **Interactive vs Non-interactive:** Interactive shell chờ bạn gõ lệnh và hiển thị prompt (ví dụ khi SSH vào máy). Non-interactive shell chạy một script/lệnh rồi thoát ngay, không hiển thị prompt.
- **Login vs Non-login:** Login shell là shell được khởi tạo như một phần của quá trình đăng nhập (ví dụ SSH login, hoặc terminal đầu tiên sau khi đăng nhập console). Non-login shell là shell mở thêm sau đó (ví dụ mở thêm tab terminal, hoặc `bash` gọi từ trong một shell khác).

Sự phân loại này quyết định **file cấu hình nào được nạp** — trình bày chi tiết ở [[03-Architecture]].

## Biến Shell vs Biến Môi Trường (Environment Variable)

| Loại | Phạm vi | Cách tạo |
|---|---|---|
| **Biến shell (shell variable)** | Chỉ tồn tại trong phiên shell hiện tại, **không** truyền được cho tiến trình con | `MYVAR=hello` |
| **Biến môi trường (environment variable)** | Truyền được cho mọi tiến trình con được tạo ra từ shell này (qua cơ chế kế thừa environment lúc `fork`/`exec`) | `export MYVAR=hello` |

> [!tip] Liên hệ trực tiếp Module 01
> Biến môi trường của một tiến trình đang chạy có thể xem qua `/proc/[PID]/environ` — chính là ứng dụng thực tế của kiến thức procfs đã học, và cũng là lý do đã cảnh báo ở Module 01: không truyền secret qua biến môi trường một cách bất cẩn trên hệ thống nhiều user vì `/proc/[PID]/environ` có thể đọc được tùy quyền.

## PATH — Cơ chế shell tìm chương trình để chạy

Khi bạn gõ `ls`, shell **không** tìm kiếm khắp ổ đĩa — nó tra cứu tuần tự từng thư mục liệt kê trong biến môi trường `PATH` (các thư mục phân cách bằng dấu `:`), dừng lại ở thư mục đầu tiên tìm thấy file thực thi tên `ls`.

```bash
echo $PATH
# Ví dụ output: /usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin
```

- Đây là lý do gõ `myscript.sh` (không có đường dẫn) thường báo "command not found" dù file có thật trong thư mục hiện tại — thư mục hiện tại (`.`) **không** nằm trong `PATH` mặc định (đây là chủ đích thiết kế bảo mật, không phải thiếu sót — xem Security Notes ở [[03-Architecture]]). Phải gõ `./myscript.sh` để chỉ định rõ đường dẫn tương đối.
- Nếu nhiều thư mục trong `PATH` có file cùng tên, thư mục xuất hiện **trước** trong `PATH` được ưu tiên — đây là cơ chế cho phép user tự cài phiên bản riêng của một lệnh (đặt trong `~/.local/bin` và đưa `~/.local/bin` lên đầu `PATH`) để ghi đè lệnh hệ thống mà không cần quyền root.

## Shell Builtin vs External Command

| Loại | Ví dụ | Cơ chế thực thi |
|---|---|---|
| **Builtin** | `cd`, `echo`, `export`, `alias`, `pwd`, `type` | Chạy **trực tiếp trong tiến trình shell hiện tại**, không tạo tiến trình mới |
| **External command** | `ls`, `cat`, `grep`, `sed` | Là file thực thi riêng nằm trong `PATH`, shell phải `fork` + `execve` (đã học ở Module 00) để tạo tiến trình mới chạy nó |

> [!note] Vì sao `cd` bắt buộc phải là builtin
> Nếu `cd` là external command, nó sẽ chạy trong một **tiến trình con riêng biệt** — đổi thư mục làm việc trong tiến trình con đó, rồi tiến trình con kết thúc, hoàn toàn không ảnh hưởng gì tới thư mục làm việc của shell cha. `cd` phải là builtin (chạy ngay trong chính tiến trình shell) để việc đổi thư mục thực sự "dính" lại sau khi lệnh chạy xong.

Kiểm tra loại lệnh bằng `type` — thực hành ở [[04-Commands]].

## Command History

Bash lưu lịch sử lệnh đã gõ vào bộ nhớ trong phiên hiện tại, và ghi ra file `~/.bash_history` khi thoát phiên (hoặc định kỳ tùy cấu hình). Biến `HISTSIZE` (số lệnh giữ trong bộ nhớ phiên hiện tại) và `HISTFILESIZE` (số dòng giữ trong file) kiểm soát giới hạn này. Phím tắt `Ctrl+R` cho phép tìm kiếm ngược (reverse search) trong lịch sử — kỹ năng tiết kiệm thời gian đáng kể khi làm việc hàng ngày.

## Alias

Alias là cơ chế **thay thế văn bản đơn giản ở tầng shell**, không phải một chương trình hay script thật. `alias ll='ls -la'` khiến gõ `ll` tương đương gõ `ls -la` — hoàn toàn không có "chương trình ll" nào tồn tại, shell chỉ thay thế chuỗi trước khi thực thi. Alias tạo bằng lệnh `alias` chỉ tồn tại trong phiên hiện tại — muốn tồn tại lâu dài phải thêm vào file cấu hình shell (`~/.bashrc`), thực hành ở [[05-Labs]].

## Redirection: `>`, `>>`, `<`, `2>`

| Toán tử | Ý nghĩa |
|---|---|
| `>` | Ghi đè (overwrite) output vào file — **xóa sạch nội dung cũ** nếu file đã tồn tại |
| `>>` | Nối thêm (append) output vào cuối file, giữ nguyên nội dung cũ |
| `<` | Lấy input từ file thay vì từ bàn phím |
| `2>` | Chuyển hướng riêng luồng lỗi (stderr) vào file, tách biệt khỏi output bình thường (stdout) |
| `2>&1` | Gộp luồng lỗi vào cùng luồng output |

Mọi tiến trình Linux có 3 luồng dữ liệu chuẩn (file descriptor), gọi tắt theo số hiệu:

| File descriptor | Tên | Mặc định trỏ tới |
|---|---|---|
| `0` | stdin (input chuẩn) | Bàn phím |
| `1` | stdout (output chuẩn) | Màn hình |
| `2` | stderr (lỗi chuẩn) | Màn hình |

Redirection về bản chất là **thay đổi file descriptor này trỏ tới đâu** — ví dụ `command > file.txt` là đổi fd 1 từ trỏ tới màn hình sang trỏ tới `file.txt`.

## Pipe (`|`) — khác Redirection ở điểm nào

Redirection kết nối một luồng với **file**. Pipe kết nối **stdout của tiến trình này trực tiếp với stdin của tiến trình khác**, qua một vùng đệm (buffer) do kernel quản lý trong RAM — không hề ghi ra đĩa ở bước trung gian. Đây chính là cơ chế đứng sau triết lý "công cụ nhỏ kết hợp với nhau" đã học ở Module 00, thực hành sâu ở Module 07.

## Shell Startup Files

Khi shell khởi động, nó đọc một số file cấu hình theo thứ tự, tùy thuộc **login hay non-login**, **interactive hay non-interactive** — trình bày chi tiết kèm sơ đồ ở [[03-Architecture]].

## Ưu điểm và Nhược điểm: Redirection vs Pipe

| Tiêu chí | Redirection (`>`, `<`) | Pipe (`\|`) |
|---|---|---|
| Đích/nguồn dữ liệu | File trên đĩa (hoặc thiết bị) | Tiến trình khác đang chạy |
| Có lưu lại kết quả trung gian không | Có (file tồn tại sau khi lệnh chạy xong) | Không (dữ liệu chỉ tồn tại tạm trong buffer, mất sau khi lệnh chạy xong) |
| Phù hợp khi | Cần lưu kết quả để xem lại/dùng sau | Cần xử lý dữ liệu qua nhiều bước liên tiếp ngay lập tức |
| Hiệu năng với dữ liệu lớn | Có overhead ghi/đọc đĩa | Nhanh hơn (thuần RAM, không qua đĩa) trừ khi disk cache đã tối ưu redirection tương đương |

## FAQ

**Hỏi: Vì sao dùng `2>&1` phải đặt sau `>`, ví dụ `command > file.txt 2>&1` chứ không phải `command 2>&1 > file.txt`?**
Trả lời: Redirection được xử lý **tuần tự từ trái sang phải**. `command > file.txt 2>&1` nghĩa là: trước tiên trỏ fd 1 (stdout) sang `file.txt`, sau đó trỏ fd 2 (stderr) sang **nơi fd 1 đang trỏ tới lúc đó** (tức `file.txt`) — kết quả cả hai luồng vào file. Nếu viết ngược `2>&1 > file.txt`, fd 2 được trỏ sang nơi fd 1 đang trỏ **lúc đó** (màn hình), sau đó fd 1 mới đổi sang file — kết quả stderr vẫn ra màn hình, chỉ stdout vào file. Thứ tự quyết định kết quả hoàn toàn khác nhau.

**Hỏi: `.bashrc` và `.bash_profile` khác nhau thế nào, dùng cái nào để thêm alias?**
Trả lời: Trình bày đầy đủ ở [[03-Architecture]] — tóm tắt nhanh: `.bashrc` nạp cho mọi shell tương tác không phải login shell (ví dụ mở thêm terminal), `.bash_profile` chỉ nạp cho login shell. Vì alias cần có ở mọi terminal mở thêm, quy ước phổ biến là đặt trong `.bashrc`.

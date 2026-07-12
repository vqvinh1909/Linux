---
title: "04 - Commands"
module: 05
tags: [linux, sysadmin, module-05, commands, type, alias, export, history]
---

# 04 — Command: Khám phá Shell

## `type` — Xác định loại lệnh

### Nguyên lý

Cho biết một tên lệnh sẽ được shell xử lý như thế nào: builtin, alias, function, hay external command (và nếu là external, chỉ rõ đường dẫn tìm thấy qua PATH) — công cụ chẩn đoán trực tiếp áp dụng kiến thức đã học ở [[02-Theory]] và [[03-Architecture]].

### Examples

```bash
type cd
# cd is a shell builtin

type ls
# ls is /usr/bin/ls

type ll
# ll is aliased to `ls -la`
```

### Best Practice

- Khi không chắc một lệnh có thực sự tồn tại trên hệ thống hay chỉ là alias/hàm tự định nghĩa (dễ gây nhầm lẫn khi debug script người khác viết), luôn `type <tên lệnh>` trước.

## `which` — Tìm đường dẫn external command qua PATH

### Nguyên lý

Chỉ tìm trong PATH cho **external command**, không nhận diện được builtin/alias (khác `type` ở điểm này) — vì `which` bản thân nó cũng là một external command riêng biệt, không có quyền truy cập nội bộ danh sách builtin của shell đang chạy nó.

### Examples

```bash
which python3
# /usr/bin/python3

which cd
# (không có output, vì cd là builtin, "which" không nhìn thấy)
```

> [!tip] Vì sao `type` đáng tin cậy hơn `which`
> `which` là một chương trình riêng, chạy trong tiến trình con — không biết gì về alias hay builtin của shell cha. `type` là builtin, chạy ngay trong shell hiện tại nên biết đầy đủ mọi loại (builtin, alias, function, external). Khuyến nghị dùng `type` khi cần chẩn đoán chính xác.

## `alias` / `unalias` — Quản lý Alias

### Examples

```bash
# Tạo alias tạm thời (mất khi đóng phiên shell)
alias ll='ls -la'
alias gs='git status'

# Xem toàn bộ alias hiện có
alias

# Gỡ một alias
unalias ll
```

### Best Practice

- Alias tạo trực tiếp trên dòng lệnh chỉ tồn tại trong phiên hiện tại — muốn tồn tại lâu dài, thêm dòng `alias ...` vào `~/.bashrc` (thực hành ở [[05-Labs]]).

## `export` — Biến biến shell thành biến môi trường

### Examples

```bash
# Biến shell thường - KHÔNG truyền được cho tiến trình con
MYVAR=hello
bash -c 'echo $MYVAR'   # Output: rỗng

# Biến môi trường - truyền được cho tiến trình con
export MYVAR=hello
bash -c 'echo $MYVAR'   # Output: hello
```

### Enterprise Usage

Biến môi trường là cơ chế phổ biến để truyền cấu hình cho ứng dụng trong môi trường container/CI-CD (ví dụ `DATABASE_URL`, `API_KEY`) — hiểu rõ cơ chế `export` ở đây là nền tảng trực tiếp cho việc làm việc với Docker/CI pipeline sau này (ngoài phạm vi giáo trình Linux thuần, nhưng kiến thức nền là chung).

## `history` — Xem và thao tác lịch sử lệnh

### Examples

```bash
# Xem toàn bộ lịch sử
history

# Chạy lại lệnh gần nhất
!!

# Chạy lại lệnh số 42 trong lịch sử
!42

# Xóa toàn bộ lịch sử phiên hiện tại
history -c
```

### Security Notes

- Lệnh gõ có chứa mật khẩu/token trên dòng lệnh (ví dụ `mysql -u root -pMatKhau123`) sẽ bị lưu nguyên văn vào `~/.bash_history` — đây là một trong những nguyên nhân rò rỉ thông tin nhạy cảm phổ biến nhất trong thực tế. Luôn ưu tiên nhập mật khẩu qua prompt tương tác (không truyền trực tiếp trên dòng lệnh) khi công cụ hỗ trợ.

## `env` — Xem toàn bộ biến môi trường hiện tại

### Examples

```bash
# Liệt kê toàn bộ biến môi trường
env

# Chạy một lệnh với environment hoàn toàn sạch (không kế thừa biến hiện tại)
env -i bash
```

### Troubleshooting

- **Triệu chứng:** Một script chạy đúng khi gõ tay nhưng lỗi khi chạy qua cron (đã nhắc sơ, học đầy đủ ở Module 05 phần Job Control tại Module 11).
  - **Nguyên nhân:** Cron chạy với environment tối giản, không kế thừa đầy đủ biến môi trường (bao gồm PATH) như shell interactive của bạn.
  - **Kiểm tra:** So sánh `env` khi chạy tay với environment thực tế mà cron dùng (có thể log ra file trong script để so sánh).
  - **Khắc phục:** Khai báo tường minh PATH hoặc dùng đường dẫn tuyệt đối trong script chạy qua cron, không phụ thuộc vào PATH kế thừa từ shell interactive.

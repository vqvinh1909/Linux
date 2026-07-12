---
title: "06 - Troubleshooting"
module: 22
tags: [linux, sysadmin, module-22, troubleshooting]
---

# 06 — Troubleshooting

## Sự cố 1: Script chạy được khi gõ tay nhưng lỗi khi chạy qua cron

**Nguyên nhân gốc:** cron chạy với `PATH` và môi trường tối giản, khác với shell tương tác của user — script dùng lệnh không có đường dẫn tuyệt đối hoặc phụ thuộc biến môi trường (như `$HOME`) không có sẵn trong cron.

**Khắc phục:** dùng đường dẫn tuyệt đối cho mọi lệnh quan trọng, hoặc khai báo `PATH` tường minh đầu script; test script bằng `env -i bash script.sh` để mô phỏng môi trường tối giản của cron trước khi deploy.

## Sự cố 2: Script chứa lỗi nhưng vẫn "chạy xong" như không có gì xảy ra

**Nguyên nhân gốc:** thiếu `set -e` — Bash mặc định tiếp tục chạy lệnh tiếp theo dù lệnh trước thất bại.

**Khắc phục:** luôn bắt đầu script bằng `set -euo pipefail`; kiểm tra exit code tường minh (`if ! cmd; then ...`) ở những chỗ cố ý muốn xử lý lỗi thay vì để `set -e` tự dừng.

## Sự cố 3: Biến chứa khoảng trắng làm lệnh chạy sai/lỗi lạ

**Triệu chứng:** `rm: cannot remove 'my': No such file or directory` khi biến là `"my file.txt"`.

**Nguyên nhân gốc:** thiếu dấu ngoặc kép quanh biến — Bash word-split biến thành nhiều tham số riêng biệt.

**Khắc phục:** luôn dùng `"$var"`, chạy `shellcheck` để tự động phát hiện các trường hợp thiếu quoting (mã cảnh báo SC2086).

## Sự cố 4: File tạm/lock không được dọn khi script bị `Ctrl+C` giữa chừng

**Nguyên nhân gốc:** logic dọn dẹp chỉ được viết ở cuối script (theo luồng bình thường), không chạy khi script bị ngắt bởi tín hiệu (SIGINT).

**Khắc phục:** dùng `trap cleanup EXIT` đăng ký ngay từ đầu script — đảm bảo `cleanup()` chạy dù script kết thúc theo bất kỳ cách nào (bình thường, lỗi, hay bị ngắt).

## Common Mistakes

- Quên `chmod +x` trước khi chạy script trực tiếp (`./script.sh`).
- Dùng `[ ]` thay vì `[[ ]]` rồi gặp lỗi word-splitting không mong muốn.
- Không kiểm tra script bằng `shellcheck` trước khi đưa vào cron/production.
- Viết script không idempotent — chạy lại lần 2 gây lỗi hoặc tác dụng phụ (ví dụ `useradd` báo lỗi user đã tồn tại).

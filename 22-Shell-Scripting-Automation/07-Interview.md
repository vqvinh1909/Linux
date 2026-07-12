---
title: "07 - Interview Questions"
module: 22
tags: [linux, sysadmin, module-22, interview]
---

# 07 — Câu hỏi phỏng vấn

1. Giải thích ý nghĩa của `set -euo pipefail`. Vì sao nên dùng cả 3 flag cùng lúc?
2. `set -e` có bắt được mọi lỗi không? Trường hợp nào nó KHÔNG dừng script dù lệnh lỗi?
3. `trap` dùng để làm gì? Cho ví dụ tình huống thực tế cần dùng.
4. Vì sao phải đặt biến trong dấu ngoặc kép (`"$var"`)? Điều gì xảy ra nếu không?
5. Phân biệt `[ ]` và `[[ ]]`.
6. Script "idempotent" nghĩa là gì? Vì sao nó quan trọng trong automation?
7. Vì sao một script chạy tốt khi gõ tay nhưng lại lỗi khi chạy qua cron?
8. `shellcheck` giải quyết vấn đề gì mà Bash interpreter không tự phát hiện được?
9. Khi nào nên dùng Python thay vì Bash cho một tác vụ automation?
10. Viết đoạn script kiểm tra một service có đang chạy không, nếu không thì restart và ghi log — không dùng `if` lồng nhau quá 1 cấp.

## Đáp án gợi ý (tự chấm)

1. `-e`: dừng ngay khi lệnh trả về exit code khác 0. `-u`: coi biến chưa khai báo là lỗi. `-o pipefail`: khiến pipeline thất bại nếu bất kỳ lệnh nào trong đó thất bại, không chỉ lệnh cuối. Kết hợp cả 3 tạo baseline an toàn — thiếu 1 trong 3 có thể để lỗi âm thầm trôi qua.
2. Không — `set -e` không dừng script nếu lệnh lỗi nằm trong điều kiện `if`/`while`, sau `&&`/`||`, hoặc là một phần của pipeline mà chưa bật `pipefail`.
3. `trap` đăng ký lệnh chạy khi script nhận tín hiệu thoát (EXIT) hoặc tín hiệu cụ thể (SIGINT, SIGTERM). Ví dụ: đảm bảo file tạm luôn được xóa, lock luôn được giải phóng, dù script kết thúc bình thường, lỗi, hay bị người dùng nhấn Ctrl+C.
4. Vì biến không đặt trong ngoặc kép sẽ bị word-split (tách thành nhiều tham số nếu chứa khoảng trắng) và glob-expand (mở rộng thành danh sách file nếu chứa `*`) — gây lỗi khó lường, đặc biệt với tên file có khoảng trắng.
5. `[ ]` là lệnh test truyền thống POSIX, có word-splitting/glob-expansion trên biến bên trong. `[[ ]]` là builtin của Bash, an toàn hơn, hỗ trợ pattern matching và toán tử logic trực tiếp, không word-split biến.
6. Idempotent nghĩa là chạy script nhiều lần cho kết quả giống hệt lần đầu, không gây lỗi hay tác dụng phụ tích lũy. Quan trọng vì automation thường chạy lặp lại (cron, CI/CD) — script không idempotent sẽ lỗi hoặc gây hậu quả không mong muốn ở lần chạy thứ 2 trở đi.
7. Vì cron chạy với môi trường tối giản (PATH, biến môi trường khác với shell tương tác của user) — script dùng lệnh không có đường dẫn tuyệt đối hoặc phụ thuộc biến môi trường không có trong cron sẽ lỗi.
8. `shellcheck` phát hiện các lỗi **cú pháp hợp lệ nhưng hành vi sai** (thiếu quoting, word-splitting, biến chưa khai báo, dùng sai toán tử) — những lỗi Bash không báo khi parse cú pháp, chỉ gây sự cố khi chạy với input cụ thể.
9. Khi tác vụ cần xử lý dữ liệu có cấu trúc (JSON, CSV), gọi API, logic phức tạp với xử lý lỗi tường minh, hoặc cần thư viện phong phú — Bash phù hợp hơn cho glue script ngắn, thao tác hệ thống trực tiếp.
10. Ví dụ đáp án:
```bash
#!/usr/bin/env bash
set -euo pipefail
svc="nginx"
systemctl is-active --quiet "$svc" && exit 0
systemctl restart "$svc" && echo "$(date): restarted $svc" >> /var/log/svc_restart.log
```

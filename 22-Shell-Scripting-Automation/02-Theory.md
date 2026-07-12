---
title: "02 - Theory"
module: 22
tags: [linux, sysadmin, module-22, theory]
---

# 02 — Lý thuyết

## Cấu trúc cơ bản của một script Bash

Mọi script nên bắt đầu bằng **shebang** (`#!/usr/bin/env bash`) — dòng đầu tiên báo cho kernel biết dùng interpreter nào để thực thi file. `#!/usr/bin/env bash` được ưu tiên hơn `#!/bin/bash` cứng vì nó tìm `bash` qua `PATH`, linh hoạt hơn giữa các hệ thống có bash cài ở vị trí khác nhau.

## Biến và Quoting — nguồn lỗi phổ biến nhất

Biến trong Bash không có kiểu dữ liệu tường minh, mọi giá trị về cơ bản là chuỗi. Vấn đề lớn nhất khi làm việc với biến là **word splitting** và **glob expansion**: nếu một biến chứa khoảng trắng hoặc ký tự đại diện (`*`, `?`) mà không được đặt trong dấu ngoặc kép, Bash có thể tách nó thành nhiều "từ" riêng biệt hoặc mở rộng thành danh sách file — gây lỗi khó lường.

```bash
file="my document.txt"
rm $file        # SAI: Bash hieu la "rm my document.txt" -> 2 tham so rieng biet
rm "$file"      # DUNG: "$file" duoc giu nguyen la 1 chuoi
```

> [!warning] Luôn đặt biến trong dấu ngoặc kép
> Trừ khi có lý do rõ ràng để word-split (hiếm gặp), luôn dùng `"$var"` thay vì `$var`. Đây là quy tắc số 1 mà `shellcheck` kiểm tra.

## `set -euo pipefail` — baseline an toàn bắt buộc

| Flag | Ý nghĩa | Không có flag này thì sao |
|---|---|---|
| `set -e` | Thoát ngay khi bất kỳ lệnh nào trả về exit code khác 0 | Script tiếp tục chạy sau lỗi, có thể để lại hệ thống ở trạng thái hỏng dở mà không ai biết |
| `set -u` | Coi việc tham chiếu biến chưa khai báo là lỗi, thoát ngay | Lỗi gõ nhầm tên biến (`$ENVIRNOMENT` thay vì `$ENVIRONMENT`) âm thầm mở rộng thành chuỗi rỗng, gây lỗi khó debug |
| `set -o pipefail` | Nếu bất kỳ lệnh nào trong pipeline thất bại, toàn bộ pipeline được coi là thất bại | Mặc định Bash chỉ lấy exit code của lệnh **cuối cùng** trong pipeline — lệnh đầu lỗi mà lệnh sau (như `grep`) vẫn chạy "thành công" thì `$?` vẫn là 0 |

```bash
#!/usr/bin/env bash
set -euo pipefail
```

> [!note] `set -e` không bắt được mọi lỗi
> `set -e` không dừng script khi lệnh nằm trong điều kiện `if`, `&&`/`||`, hoặc là một phần của pipeline (trừ khi có `pipefail`). Đây là lý do luôn kết hợp cả 3 flag, không dùng riêng lẻ `set -e`.

## `trap` — dọn dẹp dù script thoát kiểu gì

`set -e` khiến script dừng khi lỗi, nhưng **không tự động dọn dẹp** (xóa file tạm, đóng kết nối, giải phóng lock). `trap` đăng ký một lệnh chạy khi script nhận tín hiệu thoát (`EXIT`) hoặc tín hiệu cụ thể (`SIGINT`, `SIGTERM` — xem lại Module 11).

```bash
tmpfile=$(mktemp)
trap 'rm -f "$tmpfile"' EXIT     # tmpfile LUON duoc xoa, du script thanh cong hay loi
```

## Tham số dòng lệnh

| Cú pháp | Ý nghĩa |
|---|---|
| `$0` | Tên script |
| `$1`, `$2`, ... | Tham số vị trí thứ 1, 2, ... |
| `$@` | Toàn bộ tham số, mỗi tham số là 1 từ riêng (nên dùng `"$@"`) |
| `$#` | Số lượng tham số |
| `getopts` | Parse các flag kiểu `-a`, `-b value` theo chuẩn Unix |

## Hàm (function)

```bash
log_error() {
    echo "[ERROR] $1" >&2      # xuat ra stderr, khong phai stdout
}
```

Quy ước tốt: hàm log lỗi nên ghi ra **stderr** (`>&2`), không phải stdout — giúp phân biệt output thật (có thể bị pipe/redirect) với thông báo chẩn đoán.

## Idempotency — script tự động hóa phải chạy lại được an toàn

Một script tự động hóa tốt phải **idempotent**: chạy lại nhiều lần cho kết quả giống hệt lần đầu, không gây lỗi hay tác dụng phụ tích lũy. Ví dụ: script tạo user nên kiểm tra user đã tồn tại chưa trước khi `useradd`, thay vì giả định luôn chạy trên hệ thống "sạch".

```bash
if ! id "deploy" &>/dev/null; then
    useradd -m deploy
fi
```

## Ưu điểm / Nhược điểm: Bash vs Python cho automation

| Tiêu chí | Bash | Python |
|---|---|---|
| Có sẵn trên mọi hệ thống | Có | Thường có, nhưng phiên bản có thể khác nhau |
| Tương tác lệnh hệ thống | Trực tiếp, tự nhiên | Cần gọi qua `subprocess`, dài dòng hơn |
| Xử lý dữ liệu có cấu trúc (JSON, CSV) | Yếu, cần công cụ ngoài (`jq`) | Mạnh, có thư viện chuẩn |
| Xử lý lỗi, kiểu dữ liệu | Yếu, dễ lỗi ngầm | Tường minh, có exception |
| Phù hợp cho | Glue script ngắn, cron job, thao tác hệ thống trực tiếp | Logic phức tạp, gọi API, xử lý dữ liệu lớn |

## FAQ

**Vì sao `shellcheck` quan trọng đến mức được xem là bắt buộc trong CI/CD?**
Vì phần lớn lỗi Bash (quoting sai, word splitting, biến chưa khai báo) là lỗi **cú pháp hợp lệ nhưng hành vi sai** — Bash không báo lỗi khi parse, chỉ gây sự cố khi chạy với input cụ thể. `shellcheck` phát hiện các pattern rủi ro này ngay lúc viết code, trước khi chúng gây sự cố thật trên production.

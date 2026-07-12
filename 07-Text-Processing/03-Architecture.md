---
title: "03 - Architecture"
module: 07
tags: [linux, sysadmin, module-07, architecture, diagram]
---

# 03 — Kiến trúc & Sơ đồ

## Sơ đồ 1: Pipeline xử lý văn bản điển hình

```
+-------------------------+
|  access.log (raw text)  |
+-------------------------+
            |
            v
+-------------------------+
| grep "loc theo pattern" |
+-------------------------+
            |
            v
+-------------------------+
|   awk "trich xuat cot"  |
+-------------------------+
            |
            v
+-------------------------+
|      sort "sap xep"     |
+-------------------------+
            |
            v
+-------------------------+
|   uniq -c "dem so lan"  |
+-------------------------+
            |
            v
+-------------------------+
|     Ket qua thong ke    |
+-------------------------+
```

Đọc sơ đồ: mỗi lệnh trong pipeline chỉ làm **một việc duy nhất** (triết lý Unix "do one thing well" đã học ở Module 00) — `grep` chỉ lọc dòng, `awk` chỉ trích cột, `sort` chỉ sắp xếp, `uniq -c` chỉ đếm số lần xuất hiện liên tiếp. Ghép lại qua `|`, mỗi lệnh nhận stdout của lệnh trước làm stdin (đúng cơ chế pipe đã học ở Module 05), tạo thành một pipeline mạnh hơn tổng các phần riêng lẻ.

## Sơ đồ 2: Chu trình Pattern Space của `sed`

```
+----------------------------------------+
|        Doc 1 dong moi tu input         |
+----------------------------------------+
                    |
                    v
+----------------------------------------+
|         Nap vao Pattern Space          |
+----------------------------------------+
                    |
                    v
+----------------------------------------+
| Ap dung cac lenh sed (vd: s/tim/thay/) |
+----------------------------------------+
                    |
                    v
+----------------------------------------+
|  In Pattern Space ra stdout (tru -n)   |
+----------------------------------------+
                    |
                    v
                Con dong nao trong input khong?
                     /                    \
                   Co                    Khong
                    |                      |
                    v                      v
         (quay lai: doc dong ke tiep)    Ket thuc
```

Đọc sơ đồ: `sed` không nạp toàn bộ file vào bộ nhớ — nó lặp lại đúng 4 bước này cho **từng dòng một**, nên xử lý được file dung lượng rất lớn với bộ nhớ gần như không đổi. Cờ `-n` (ví dụ dùng với lệnh `p` để in có chọn lọc) tắt bước in mặc định ở cuối chu trình.

## So sánh mô hình xử lý: dòng-làm-đơn-vị (`grep`/`sed`) vs field-làm-đơn-vị (`awk`)

`grep` và `sed` coi mỗi dòng là một chuỗi nguyên khối để so khớp/thay thế. `awk` thêm một bước tách field ngay sau khi đọc dòng (dựa trên `FS` — Field Separator, mặc định là khoảng trắng), biến mỗi dòng thành một mảng `$1...$NF` trước khi logic xử lý chạy — đây là lý do `awk` phù hợp hơn cho dữ liệu dạng bảng (log theo cột, `/etc/passwd` phân tách `:`), còn `grep`/`sed` phù hợp hơn cho lọc/thay thế theo mẫu văn bản tự do.

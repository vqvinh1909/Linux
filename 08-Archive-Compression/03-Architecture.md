---
title: "03 - Architecture"
module: 08
tags: [linux, sysadmin, module-08, architecture, diagram]
---

# 03 — Kiến trúc & Sơ đồ

## Sơ đồ 1: Quy trình `tar` + nén

```
+----------------------------------------------+
|         Nhieu file/thu muc rieng le          |
+----------------------------------------------+
                       |
                       v
+----------------------------------------------+
| tar -cf archive.tar  (dong goi - archiving)  |
+----------------------------------------------+
                       |
                       v
+----------------------------------------------+
|  archive.tar (chua duoc nen, giu cau truc)   |
+----------------------------------------------+
                       |
                       v
+----------------------------------------------+
|      gzip/xz/zstd  (nen - compression)       |
+----------------------------------------------+
                       |
                       v
+----------------------------------------------+
| archive.tar.gz / .tar.xz / .tar.zst (da nen) |
+----------------------------------------------+
```

Đọc sơ đồ: `tar` và thuật toán nén là **hai bước riêng biệt** dù thường được gộp trong một lệnh (`tar -czf` = tar rồi gzip trong một lần gọi). `tar` giữ nguyên cấu trúc thư mục/permission/owner; bước nén chỉ giảm dung lượng của khối dữ liệu đã đóng gói, không quan tâm tới cấu trúc bên trong.

## Sơ đồ 2: Cấu trúc các lớp của một file `.tar.gz`

```
+----------------------------------------------------+
|    Nen: gzip / xz / zstd (compression envelope)    |
|----------------------------------------------------|
| +------------------------------------------------+ |
| |       TAR archive (dong goi nhieu file)        | |
| |------------------------------------------------| |
| | +--------------------+  +--------------------+ | |
| | | Header: file1.txt  |  | Header: file2.txt  | | |
| | | (quyen, chu, size) |  | (quyen, chu, size) | | |
| | +--------------------+  +--------------------+ | |
| +------------------------------------------------+ |
+----------------------------------------------------+
```

Đọc sơ đồ: khi giải nén một file `.tar.gz`, thao tác diễn ra theo đúng thứ tự ngược lại — trước tiên gỡ lớp nén ngoài cùng (gzip decompress) để lấy lại file `.tar` gốc, sau đó `tar` mới đọc header của từng file bên trong để khôi phục đúng tên, quyền, chủ sở hữu. Đây là lý do lệnh giải nén một bước như `tar -xzf` thực chất đang thực hiện tuần tự hai thao tác (giải nén rồi giải archive), không phải một thao tác duy nhất.

## So sánh: nén archive tổng thể vs nén từng file riêng lẻ (`.zip`)

`tar.gz`/`tar.xz`/`tar.zst` nén **toàn bộ archive như một khối dữ liệu liên tục** — tỉ lệ nén thường tốt hơn vì thuật toán có thể tận dụng độ dư thừa xuyên suốt nhiều file. Định dạng `.zip` nén **từng file riêng lẻ** bên trong archive — cho phép trích xuất một file đơn lẻ mà không cần giải nén toàn bộ, nhưng tỉ lệ nén tổng thể thường kém hơn `tar.gz` với cùng dữ liệu.

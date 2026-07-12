---
title: "07 - Interview Questions"
module: 08
tags: [linux, sysadmin, module-08, interview]
---

# 07 — Câu hỏi phỏng vấn

1. Phân biệt "archiving" và "compression". `tar` tự thân làm được việc nào?
2. So sánh gzip, bzip2, xz, zstd về tốc độ và tỉ lệ nén. Khi nào chọn thuật toán nào?
3. Vì sao `tar.gz` thường nén tốt hơn `.zip` với cùng một tập dữ liệu?
4. Giải thích thứ tự các bước khi giải nén một file `.tar.gz`.
5. Làm sao kiểm tra nội dung một archive mà không giải nén ra đĩa?
6. Làm sao ước lượng dung lượng cần thiết trước khi giải nén một archive lớn?
7. Cờ `-a` trong `tar` (ví dụ `tar -xaf file.tar.xz`) có tác dụng gì?
8. Vì sao nén dữ liệu đã nén sẵn (như file `.jpg`, `.mp4`) thường không giảm thêm dung lượng đáng kể?
9. `gzip file.txt` mặc định có giữ lại file gốc không? Cờ nào để giữ?
10. Nêu một rủi ro bảo mật khi giải nén archive tải từ nguồn không tin cậy trực tiếp vào thư mục hệ thống.

## Đáp án gợi ý (tự chấm)

1. Archiving = gộp nhiều file thành một, giữ cấu trúc/metadata, không nhất thiết giảm dung lượng. Compression = giảm dung lượng dữ liệu. `tar` tự thân chỉ làm archiving; nén là do gọi thêm gzip/bzip2/xz/zstd (qua cờ `-z`/`-j`/`-J`/`--zstd`).
2. gzip: nhanh, tỉ lệ nén trung bình, tương thích rộng nhất. bzip2: chậm hơn, tỉ lệ tốt hơn gzip, nay ít ưu tiên. xz: chậm nhất, tỉ lệ nén tốt nhất. zstd: rất nhanh (đa luồng), tỉ lệ gần bằng xz — lựa chọn cân bằng được khuyến nghị cho hầu hết trường hợp hiện nay.
3. Vì `tar.gz` nén toàn bộ archive như một khối liên tục, tận dụng độ dư thừa xuyên suốt nhiều file; `.zip` nén từng file riêng lẻ nên bỏ lỡ độ dư thừa giữa các file với nhau.
4. Trước tiên gỡ lớp nén ngoài (giải nén gzip/xz/zstd) để lấy lại file `.tar` thuần, sau đó `tar` đọc header từng file bên trong để khôi phục tên/quyền/chủ sở hữu.
5. Dùng `tar -tvf archive.tar.gz` (liệt kê, không giải nén) hoặc `unzip -l archive.zip`.
6. Dùng `gzip -l` để xem kích thước sau giải nén (với gzip), hoặc `tar -tzvf | awk` cộng tổng kích thước các file bên trong, rồi so với `df -h` dung lượng còn trống.
7. `-a` yêu cầu `tar` tự động nhận diện thuật toán nén dựa theo phần mở rộng file, tránh phải nhớ chính xác cờ `-z`/`-J`/`--zstd` tương ứng.
8. Vì dữ liệu đã nén gần như không còn độ dư thừa (tính ngẫu nhiên cao) — thuật toán nén dựa trên tìm và loại bỏ dư thừa nên không còn gì để nén thêm, thậm chí có thể tăng nhẹ dung lượng do overhead header.
9. Không giữ mặc định — `gzip` xóa file gốc sau khi nén xong. Dùng cờ `-k` (keep) để giữ cả file gốc và file `.gz`.
10. Rủi ro path traversal: archive có thể chứa entry với đường dẫn dạng `../../etc/passwd`, nếu giải nén không kiểm tra trước (`-tvf`) có thể ghi đè file hệ thống nằm ngoài thư mục đích dự kiến.

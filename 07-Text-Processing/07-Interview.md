---
title: "07 - Interview Questions"
module: 07
tags: [linux, sysadmin, module-07, interview]
---

# 07 — Câu hỏi phỏng vấn

1. Phân biệt BRE và ERE. Cho ví dụ một pattern chạy khác nhau giữa hai chế độ.
2. `grep`, `sed`, `awk` khác nhau cơ bản ở điểm nào? Khi nào chọn công cụ nào?
3. Giải thích chu trình "pattern space" của `sed`. Vì sao `sed` xử lý được file rất lớn mà tốn ít RAM?
4. Vì sao phải `sort` trước khi dùng `uniq -c`?
5. Field separator trong `awk` là gì? Làm sao đổi nó?
6. Viết một lệnh `awk` in ra 10 IP truy cập nhiều nhất từ file log Nginx.
7. `sed -i` và `sed -i.bak` khác nhau thế nào? Vì sao nên ưu tiên dùng loại nào trên production?
8. `xargs` dùng để làm gì? Vì sao nên kết hợp `find -print0` với `xargs -0`?
9. Sự khác nhau giữa `cut` và `awk` khi cần trích xuất một cột dữ liệu là gì?
10. Cho log `/etc/passwd`, viết lệnh liệt kê username và shell mặc định của từng user.

## Đáp án gợi ý (tự chấm)

1. BRE: `+ ? | ( ) {}` là ký tự thường, cần escape `\` để có ý nghĩa đặc biệt. ERE: các ký tự đó có ý nghĩa đặc biệt trực tiếp. Ví dụ `a+` khớp "một hoặc nhiều a" trong ERE (`grep -E`), nhưng trong BRE (`grep` thường) chỉ khớp ký tự `+` theo nghĩa đen.
2. `grep` lọc dòng khớp pattern; `sed` tìm-thay-thế theo dòng (stream editor); `awk` xử lý dữ liệu theo field, hỗ trợ tính toán/biến/điều kiện. Dùng `grep` khi chỉ cần lọc, `sed` khi cần thay thế/xóa, `awk` khi cần trích cột hoặc tính toán.
3. `sed` đọc từng dòng vào pattern space, áp dụng lệnh, in ra, rồi lặp lại cho dòng kế tiếp — không nạp toàn bộ file vào bộ nhớ cùng lúc, nên bộ nhớ dùng gần như không đổi bất kể file lớn cỡ nào.
4. Vì `uniq` chỉ gom/đếm các dòng **trùng liên tiếp nhau**, không tự động gom dòng giống nhau nằm rải rác; phải `sort` để đưa các dòng giống nhau về cạnh nhau trước.
5. `FS` (Field Separator), mặc định là khoảng trắng/tab. Đổi bằng `-F` trên dòng lệnh (`awk -F:`) hoặc gán `FS=":"` trong khối `BEGIN{}`.
6. `awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -10`.
7. `sed -i` sửa trực tiếp, không giữ bản gốc — không thể hoàn tác. `sed -i.bak` sửa trực tiếp nhưng tự động lưu bản gốc thành `.bak`. Trên production nên luôn dùng `-i.bak` hoặc backup thủ công trước.
8. `xargs` chuyển dữ liệu từ stdin thành tham số dòng lệnh cho lệnh khác (nhiều lệnh như `rm`, `cp` không đọc trực tiếp từ stdin). Kết hợp `-print0`/`-0` để dùng ký tự null làm dấu phân tách, tránh lỗi khi tên file chứa khoảng trắng hoặc ký tự đặc biệt.
9. `cut` chỉ cắt cột theo delimiter cố định, không xử lý điều kiện/tính toán. `awk` làm được mọi việc `cut` làm được và hơn thế (điều kiện, biến, hàm) nhưng cú pháp phức tạp hơn — dùng `cut` khi chỉ cần trích cột đơn giản.
10. `awk -F: '{print $1, $7}' /etc/passwd`.

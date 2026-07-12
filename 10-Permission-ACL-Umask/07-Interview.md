---
title: "07 - Interview Questions"
module: 10
tags: [linux, sysadmin, module-10, interview]
---

# 07 — Câu hỏi phỏng vấn

1. Giải thích ý nghĩa của `r`, `w`, `x` trên thư mục — khác gì so với trên file thường?
2. Xóa một file cần quyền gì, trên đối tượng nào (file hay thư mục chứa nó)?
3. Giải thích SUID, SGID, Sticky bit. Cho một ví dụ thực tế của mỗi loại trên hệ thống thật.
4. `umask 022` cho ra quyền mặc định gì với file mới và thư mục mới? Giải thích công thức tính.
5. Vì sao cần ACL khi đã có mô hình owner/group/other?
6. Kernel kiểm tra quyền truy cập theo thứ tự nào? Điều gì xảy ra nếu owner có quyền hẹp hơn group?
7. Vì sao chỉ root mới được `chown` file sang owner khác?
8. `chmod` có thể vô tình phá vỡ ACL đã cấu hình như thế nào?
9. Nêu một rủi ro bảo mật cụ thể của việc đặt SUID sai chỗ.
10. Làm sao biết một file có ACL hay không chỉ bằng `ls -l`?

## Đáp án gợi ý (tự chấm)

1. Trên thư mục: `r` = liệt kê tên file bên trong (`ls`), `w` = tạo/xóa/đổi tên file bên trong, `x` = "đi vào" thư mục (`cd`)/truy cập file theo đường dẫn. Khác hoàn toàn ý nghĩa trên file thường (đọc nội dung/ghi nội dung/thực thi chương trình).
2. Cần quyền `w` trên **thư mục chứa file**, không phải quyền trên chính file đó — vì xóa là thao tác xóa entry trong bảng ánh xạ của thư mục.
3. SUID: tiến trình chạy với quyền owner file (ví dụ `passwd` chạy với quyền root dù user thường gọi). SGID trên thư mục: file mới tạo bên trong tự động thuộc group của thư mục (dùng cho thư mục chia sẻ team). Sticky bit: chỉ owner file mới xóa được file đó dù thư mục cho phép mọi người ghi (ví dụ `/tmp`).
4. File mới: `666-022=644` (rw-r--r--). Thư mục mới: `777-022=755` (rwxr-xr-x). `umask` là mặt nạ trừ bớt quyền khỏi giá trị mặc định tối đa của hệ thống (666 cho file, 777 cho thư mục).
5. Vì owner/group/other chỉ cho phép cấp quyền cho đúng một owner và một group; khi cần cấp quyền khác nhau cho nhiều user/group cụ thể trên cùng một file (ví dụ 3 team khác nhau với 3 mức quyền khác nhau), phải dùng ACL.
6. Theo thứ tự: root (bỏ qua kiểm tra) → owner → group → other, và **dừng ở bước đầu tiên khớp**. Nếu owner khớp nhưng quyền owner hẹp hơn group, user đó vẫn chỉ được áp dụng quyền owner, không "rơi xuống" dùng quyền group rộng hơn.
7. Để tránh user thường lách giới hạn quota đĩa bằng cách gán file của mình cho user khác sở hữu — đây là quyết định thiết kế bảo mật có chủ đích của Unix.
8. Vì `chmod` trên group bit thực chất sửa ACL mask (giới hạn quyền tối đa áp dụng cho mọi ACL entry ngoài owner/other), có thể vô tình giới hạn lại các quyền đã cấp riêng qua `setfacl` trước đó.
9. Nếu đặt SUID lên một binary tự viết hoặc binary có lỗ hổng (ví dụ buffer overflow), kẻ tấn công khai thác lỗ hổng đó có thể chạy mã tùy ý với quyền của owner file (thường là root) — dẫn tới leo thang đặc quyền toàn hệ thống.
10. Nếu cuối chuỗi quyền trong `ls -l` có thêm dấu `+` (ví dụ `-rw-rwx---+`), file đó đang có ACL entry bổ sung ngoài owner/group/other thông thường.

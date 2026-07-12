---
title: "07 - Interview Questions"
module: 05
tags: [linux, sysadmin, module-05, interview]
---

# 07 — Câu hỏi phỏng vấn

## Câu hỏi Junior

1. **Shell là gì?**
   *Đáp án tham khảo:* Chương trình user space đọc lệnh người dùng gõ, phân tích cú pháp, và yêu cầu kernel tạo tiến trình mới để thực thi lệnh đó.

2. **Biến shell và biến môi trường khác nhau ở điểm nào?**
   *Đáp án tham khảo:* Biến shell chỉ tồn tại trong phiên hiện tại, không truyền cho tiến trình con. Biến môi trường (tạo qua `export`) được kế thừa bởi mọi tiến trình con.

3. **PATH dùng để làm gì?**
   *Đáp án tham khảo:* Danh sách thư mục shell tra cứu tuần tự để tìm file thực thi khi gõ tên lệnh không kèm đường dẫn.

4. **`>` và `>>` khác nhau thế nào?**
   *Đáp án tham khảo:* `>` ghi đè, xóa nội dung cũ. `>>` nối thêm vào cuối file, giữ nguyên nội dung cũ.

5. **Vì sao gõ `myscript.sh` trong thư mục hiện tại thường báo "command not found" nhưng `./myscript.sh` lại chạy được?**
   *Đáp án tham khảo:* Thư mục hiện tại không nằm trong PATH mặc định (chủ đích thiết kế bảo mật), nên phải chỉ định rõ đường dẫn tương đối bằng `./`.

## Câu hỏi Mid-level

6. **`cd` là builtin hay external command, và vì sao nó bắt buộc phải như vậy?**
   *Đáp án tham khảo:* `cd` là builtin. Nếu là external command, nó sẽ chạy trong tiến trình con riêng — đổi thư mục làm việc trong tiến trình con đó không ảnh hưởng gì tới thư mục làm việc của shell cha sau khi lệnh kết thúc.

7. **Pipe khác redirection ở điểm nào về mặt cơ chế?**
   *Đáp án tham khảo:* Redirection kết nối một luồng với file trên đĩa. Pipe kết nối trực tiếp stdout của tiến trình này với stdin của tiến trình khác qua buffer trong RAM do kernel quản lý, không qua đĩa.

8. **Giải thích vì sao `command 2>&1 > file.txt` và `command > file.txt 2>&1` cho kết quả khác nhau.**
   *Đáp án tham khảo:* Redirection xử lý tuần tự trái sang phải. Trường hợp đầu: fd 2 trỏ theo fd 1 lúc đó (màn hình) trước, rồi fd 1 mới đổi sang file — kết quả stderr vẫn ra màn hình. Trường hợp sau: fd 1 đổi sang file trước, rồi fd 2 trỏ theo fd 1 lúc đó (đã là file) — kết quả cả hai vào file.

## Câu hỏi thực chiến

9. **Một script tự viết chạy đúng khi gõ tay nhưng lỗi "command not found" khi chạy qua cron. Nguyên nhân khả dĩ và cách khắc phục?**
   *Đáp án tham khảo:* Cron chạy với PATH tối giản, khác PATH đầy đủ của shell interactive (đã nạp qua `.bashrc`). Khắc phục bằng cách dùng đường dẫn tuyệt đối cho lệnh trong script hoặc khai báo tường minh PATH đầu script/crontab.

10. **Đồng nghiệp đề xuất thêm `.` vào PATH để tiện chạy script trong thư mục hiện tại mà không cần gõ `./`. Bạn phản hồi thế nào?**
    *Đáp án tham khảo:* Không nên — đây là rủi ro bảo mật cổ điển: kẻ tấn công có thể đặt file độc hại trùng tên lệnh phổ biến (ví dụ `ls`) vào thư mục bạn hay `cd` vào, khiến bạn vô tình chạy mã độc thay vì lệnh hệ thống thật. Nên giữ thói quen gõ `./` hoặc đặt script cần dùng thường xuyên vào một thư mục cố định trong PATH cá nhân như `~/.local/bin`.

11. **Alias hoạt động khi mở terminal cục bộ nhưng biến mất khi SSH vào cùng máy. Giải thích nguyên nhân.**
    *Đáp án tham khảo:* SSH tạo login shell (đọc `.bash_profile`), mở terminal cục bộ thường tạo non-login shell (đọc `.bashrc`). Nếu `.bash_profile` không gọi `source ~/.bashrc`, hai loại phiên nạp cấu hình khác nhau, khiến alias chỉ có ở một trong hai trường hợp.

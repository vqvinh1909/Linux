---
title: "07 - Interview Questions"
module: 11
tags: [linux, sysadmin, module-11, interview]
---

# 07 — Câu hỏi phỏng vấn

1. Giải thích `fork()` và `exec()`. Vì sao cần cả hai bước thay vì tạo tiến trình mới trực tiếp?
2. Zombie process là gì? Vì sao `kill -9` không "giết" được nó?
3. Process ở D-state là gì? Vì sao đây là trường hợp `kill -9` cũng bất lực?
4. Phân biệt `SIGTERM` và `SIGKILL`. Khi nào nên dùng cái nào?
5. Vì sao một job chạy nền bằng `&` vẫn có thể bị dừng khi đóng phiên SSH? Cách khắc phục?
6. `nice` và `renice` khác nhau ở điểm nào?
7. Giải thích cú pháp 5 trường thời gian trong một dòng crontab.
8. Vì sao script chạy tay được nhưng khi đặt vào cron lại báo lỗi "command not found"?
9. `ps aux` và `ps -ef` khác nhau gì? Vì sao cả hai đều tồn tại?
10. Signal nào không thể bị bắt (trap) hay bỏ qua bởi tiến trình? Vì sao thiết kế như vậy?

## Đáp án gợi ý (tự chấm)

1. `fork()` tạo bản sao của tiến trình cha (copy-on-write); `exec()` thay thế hình ảnh bộ nhớ của tiến trình con bằng chương trình mới. Tách hai bước cho phép làm việc trung gian giữa fork và exec (ví dụ redirect I/O, đổi UID) trước khi chương trình mới thực sự chạy — đây là nền tảng của cách shell thực thi lệnh.
2. Zombie là tiến trình đã kết thúc nhưng cha chưa gọi `wait()` để nhận exit code — nó đã chết thật sự, không có gì để "giết"; vấn đề nằm ở tiến trình cha chưa dọn dẹp, không phải ở bản thân zombie.
3. D-state là tiến trình đang chờ I/O ở mức kernel, không nhận bất kỳ signal nào (kể cả SIGKILL) cho tới khi I/O hoàn tất — đây là cơ chế bảo vệ tính toàn vẹn của thao tác I/O đang dang dở.
4. `SIGTERM` yêu cầu kết thúc "lịch sự", tiến trình có cơ hội dọn dẹp trước khi thoát và có thể tự định nghĩa xử lý riêng. `SIGKILL` buộc kết thúc ngay lập tức, không thể bắt/chặn. Luôn thử `SIGTERM` trước, chỉ dùng `SIGKILL` khi cần thiết.
5. Vì tiến trình background bằng `&` vẫn là con của shell hiện tại; khi shell thoát (đóng SSH), `SIGHUP` được gửi tới các tiến trình con, thường khiến chúng kết thúc theo. Khắc phục bằng `nohup`, `disown`, hoặc chạy trong `tmux`/`screen`.
6. `nice` đặt độ ưu tiên CPU **khi khởi động** một tiến trình mới; `renice` đổi độ ưu tiên của một tiến trình **đang chạy**.
7. `phút giờ ngày-trong-tháng tháng ngày-trong-tuần lệnh` — mỗi trường có thể là số cụ thể, `*` (mọi giá trị), hoặc biểu thức như `*/15` (mỗi 15 đơn vị).
8. Vì `cron` chạy với `PATH` môi trường tối giản, khác hẳn shell tương tác (không nạp `.bashrc`); lệnh dùng đường dẫn tương đối hoặc dựa vào `PATH` mở rộng của shell tương tác sẽ không tìm thấy khi chạy qua cron.
9. Chỉ khác cú pháp hiển thị (BSD-style không dấu gạch ngang vs UNIX/System V-style có dấu gạch ngang) — về cơ bản cho cùng loại thông tin, tồn tại song song vì lịch sử kế thừa từ hai dòng Unix khác nhau (BSD và System V).
10. `SIGKILL` (9) và `SIGSTOP` (19) — thiết kế có chủ đích để đảm bảo admin/kernel luôn có cách chắc chắn dừng được một tiến trình bất kể tiến trình đó có cố tình bỏ qua mọi signal khác hay không (ví dụ để tránh bị dừng).

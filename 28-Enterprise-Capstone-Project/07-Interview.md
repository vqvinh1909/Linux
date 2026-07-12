---
title: "07 - Interview Questions (Case Study)"
module: 28
tags: [linux, sysadmin, module-28, interview, case-study]
---

# 07 — Câu hỏi phỏng vấn dạng tình huống/case study

> 15 câu hỏi dạng tình huống tổng hợp, mô phỏng đúng phong cách phỏng vấn Sysadmin Mid-level thực tế — không có câu trả lời "học thuộc", đòi hỏi kết hợp kiến thức nhiều module.

1. Bạn được giao thiết kế hạ tầng cho một ứng dụng web mới gồm web server, database, và backup server. Trình bày sơ bộ kiến trúc firewall giữa 3 thành phần này.
2. Web server báo lỗi 502 Bad Gateway ngắt quãng. Trình bày quy trình bạn sẽ áp dụng để tìm nguyên nhân gốc.
3. Sếp yêu cầu "đảm bảo dữ liệu database không bao giờ mất". Bạn sẽ đề xuất những biện pháp nào, theo thứ tự ưu tiên?
4. Một database server đột nhiên hết dung lượng đĩa vào lúc 3 giờ sáng. Không ai trực tiếp quan sát. Bạn điều tra như thế nào?
5. Team yêu cầu bạn thiết lập để mọi log của 5 server được xem tại một nơi duy nhất. Bạn triển khai như thế nào và vì sao điều này quan trọng?
6. Một nhân viên vừa nghỉ việc, họ có quyền SSH vào toàn bộ server bằng một tài khoản chung với cả team. Bạn xử lý tình huống này như thế nào, cả trước mắt và về lâu dài?
7. Bạn cần mở rộng dung lượng cho một database production đang chạy, không được phép downtime. Trình bày các bước cụ thể.
8. Một ổ đĩa trong mảng RAID 5 bị hỏng. Trình bày thứ tự ưu tiên xử lý và vì sao mỗi bước lại quan trọng.
9. Đội bảo mật báo cáo có dấu hiệu brute-force SSH vào server production. Bạn triển khai những biện pháp nào ngay lập tức và về lâu dài?
10. Bạn được giao viết một script tự động backup chạy hàng đêm. Liệt kê các yếu tố bắt buộc phải có trong script đó để nó an toàn cho production.
11. Một service không khởi động được sau khi deploy bản cập nhật, log ứng dụng không rõ ràng. Bạn dùng công cụ gì để chẩn đoán sâu hơn?
12. So sánh việc build "golden image" và cấu hình thủ công từng server mới. Vì sao doanh nghiệp nên chọn golden image?
13. Bạn nhận thấy `%iowait` trên một server luôn ở mức cao. Trình bày các bước điều tra và các nguyên nhân có thể.
14. Một junior sysadmin đề xuất tắt SELinux "cho ứng dụng chạy được nhanh hơn, đỡ lỗi vặt". Bạn phản hồi thế nào?
15. Nhìn lại toàn bộ hệ thống Web-DB-Backup đã xây dựng trong module này, nếu phải chọn MỘT cải tiến quan trọng nhất để nâng cấp tiếp theo, bạn sẽ chọn gì và vì sao?

## Đáp án gợi ý (tự chấm)

1. Internet chỉ vào được web server (80/443); web server gọi database qua đúng 1 cổng cụ thể, chỉ từ IP web server; cả hai gửi backup/log tới backup server qua SSH/rsyslog; không có kết nối ngược từ database về web server, không có kết nối ngược từ backup server vào 2 máy kia — nguyên tắc least privilege ở mức mạng.
2. Bắt đầu từ điểm gần người dùng nhất (web server): kiểm tra tài nguyên (`vmstat`), log ứng dụng. Nếu bình thường, kiểm tra kết nối đến database (`strace -e trace=network`, `ss -tlnp`). Nếu kết nối bình thường, kiểm tra tài nguyên database. Đối chiếu log tập trung theo đúng khung giờ lỗi xảy ra để xác nhận.
3. Theo thứ tự: (1) backup theo 3-2-1-1-0 với kiểm thử restore định kỳ; (2) RAID để chịu lỗi phần cứng ổ đĩa (không thay thế backup); (3) replication nếu cần RPO gần 0; (4) giám sát dung lượng/hiệu năng để phát hiện sớm vấn đề trước khi thành sự cố.
4. Dùng `sar` (đã bật sẵn từ trước) xem lại dữ liệu lịch sử tại khung giờ 3h sáng, đối chiếu với log tập trung (`journalctl`/rsyslog) trong cùng khung giờ để tìm sự kiện liên quan (ví dụ log bùng nổ, backup job chạy trùng giờ dọn log).
5. Triển khai rsyslog tập trung: các server client gửi log qua `@@server:514`, server trung tâm nhận và lưu trữ. Quan trọng vì cho phép đối chiếu thời gian sự kiện giữa nhiều máy trong cùng một sự cố mà không cần SSH riêng lẻ vào từng máy.
6. Trước mắt: thu hồi/đổi ngay thông tin xác thực dùng chung (mật khẩu, khóa SSH chung). Lâu dài: chuyển sang mô hình mỗi người một tài khoản riêng (Module 09), phân quyền theo vai trò (role separation — Module 27), có audit trail rõ ràng ai làm gì, để việc thu hồi quyền một cá nhân không ảnh hưởng người khác.
7. Xác nhận VG còn đủ dung lượng trống (`vgs`), nếu không thì `vgextend` thêm PV mới; `lvextend` mở rộng LV; `resize2fs`/`xfs_growfs` mở rộng filesystem — toàn bộ thực hiện được trong khi filesystem đang mount và ứng dụng đang ghi dữ liệu, không cần downtime.
8. Xác nhận mảng đang degraded (`/proc/mdstat`), xác định chính xác ổ hỏng, thay ổ vật lý, `mdadm --add` ổ mới, giám sát quá trình rebuild. Ưu tiên xử lý nhanh vì mảng degraded không còn dự phòng — rủi ro mất dữ liệu tăng nếu có thêm ổ hỏng trong lúc chờ.
9. Ngay lập tức: xác nhận `fail2ban` đang hoạt động và ban đúng IP tấn công, kiểm tra `PasswordAuthentication no` đã bật chưa. Lâu dài: đảm bảo chỉ dùng xác thực khóa, giới hạn SSH theo IP quản trị qua firewall, xem xét thêm MFA nếu hệ thống hỗ trợ, rà soát log để xác nhận không có đăng nhập thành công bất thường.
10. `set -euo pipefail`, `trap` dọn dẹp, kiểm tra idempotent (không backup trùng nếu đã chạy), ghi log kết quả, kiểm tra không gian đĩa đích trước khi backup, xác thực/mã hóa nếu backup đi qua mạng công khai, và cơ chế cảnh báo khi backup thất bại thay vì âm thầm bỏ qua lỗi.
11. `strace -f -o trace.log` chạy trực tiếp service để xem system call thất bại ở đâu (file không tồn tại, thiếu quyền, cổng đã bị chiếm); nếu liên quan mạng thì kết hợp thêm `ss -tlnp` và `tcpdump`.
12. Golden image đảm bảo mọi server khởi tạo từ cùng một cấu hình đã kiểm thử sẵn, loại bỏ configuration drift, rollback đơn giản (deploy lại image cũ). Cấu hình thủ công dễ sai sót, khó lặp lại chính xác, và các server dần "trôi dạt" khỏi nhau theo thời gian — khó chẩn đoán khi có sự cố.
13. Xác nhận bằng `vmstat` (`wa` cao), đào sâu bằng `iostat -x` (tìm thiết bị `%util` cao), dùng `iotop` tìm tiến trình cụ thể gây I/O. Nguyên nhân có thể: ứng dụng ghi log quá nhiều, RAID đang rebuild, đĩa vật lý sắp hỏng, hoặc filesystem/LVM cấu hình sai.
14. Giải thích rằng SELinux là lớp phòng thủ MAC quan trọng, tắt hẳn là hành vi nguy hiểm trên production — nên dùng `audit2allow` để tạo policy exception có mục tiêu cho đúng hành vi bị chặn, giữ nguyên phần còn lại của hệ thống bảo vệ, thay vì tắt toàn bộ.
15. Câu trả lời mở, tùy góc nhìn cá nhân — ví dụ có thể đề xuất: chuyển sang mô hình Immutable Infrastructure cho `web01` (Module 27) để giảm configuration drift, hoặc triển khai giám sát tập trung/cảnh báo tự động (mở rộng từ Module 24) thay vì kiểm tra thủ công, hoặc thêm replica cho `db01` để giảm RPO. Điều quan trọng là lý giải được sự đánh đổi (trade-off) của lựa chọn, không chỉ nêu tên giải pháp.

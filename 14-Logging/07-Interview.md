---
title: "07 - Interview Questions"
module: 14
tags: [linux, sysadmin, module-14, interview]
---

# 07 — Câu hỏi phỏng vấn

1. Phân biệt journald và rsyslog. Vì sao cả hai thường chạy song song trên hệ thống hiện đại?
2. journald có persistent mặc định không? Giải thích cơ chế `Storage=auto`.
3. Giải thích chuẩn priority (severity) trong syslog. Mức nào nghiêm trọng nhất?
4. `facility` trong syslog dùng để làm gì?
5. Giải thích vì sao ứng dụng có thể "mất" log mới sau khi `logrotate` chạy nếu thiếu `postrotate`.
6. `compress` và `delaycompress` trong logrotate khác nhau thế nào? Vì sao cần `delaycompress`?
7. Nêu lệnh kiểm tra dung lượng journal đang chiếm và cách giới hạn nó.
8. Vì sao doanh nghiệp cần log tập trung (centralized logging) thay vì chỉ lưu log tại từng máy?
9. Gửi log qua rsyslog bằng UDP và TCP khác nhau thế nào? Khi nào nên chọn loại nào?
10. `journalctl -b -1` dùng để làm gì?

## Đáp án gợi ý (tự chấm)

1. journald thu thập log dạng binary có cấu trúc, tích hợp chặt với systemd, truy vấn nhanh qua `journalctl`. rsyslog ghi log dạng text truyền thống ra `/var/log/`, dễ đọc trực tiếp, hỗ trợ forward tới log server tập trung tốt hơn. Chạy song song vì mỗi bên có ưu thế riêng: journald cho truy vấn nhanh/chi tiết, rsyslog cho tương thích công cụ cũ và log tập trung.
2. Không. Mặc định `Storage=auto` chỉ lưu vào `/run/log/journal/` (RAM, tmpfs) trừ khi thư mục `/var/log/journal/` đã tồn tại — log sẽ mất hoàn toàn khi reboot nếu không cấu hình `Storage=persistent`.
3. Priority từ 0 (`emerg`, nghiêm trọng nhất) đến 7 (`debug`, ít quan trọng nhất) — số càng thấp càng nghiêm trọng, ngược trực giác thông thường.
4. Facility phân loại log theo thành phần hệ thống phát sinh (`kern`, `auth`, `cron`, `local0-7`...), dùng kết hợp với priority để định tuyến log tới file/đích khác nhau trong cấu hình rsyslog.
5. Vì `logrotate` chỉ đổi tên file, không báo ứng dụng biết; ứng dụng vẫn giữ file descriptor cũ trỏ tới file đã đổi tên và tiếp tục ghi vào đó, không phải vào file mới cùng tên — cần `postrotate` gửi tín hiệu/reload để ứng dụng mở lại file mới.
6. `compress` nén ngay bản log vừa xoay vòng. `delaycompress` trì hoãn nén thêm một chu kỳ — cần thiết vì ứng dụng có thể vẫn đang ghi dở vào file vừa đổi tên (do chưa nhận postrotate signal); nén ngay có thể làm hỏng dữ liệu đang ghi dở.
7. `journalctl --disk-usage` xem dung lượng hiện tại; `SystemMaxUse=` trong `/etc/systemd/journald.conf` giới hạn tổng dung lượng cho phép, hoặc `journalctl --vacuum-size=`/`--vacuum-time=` để dọn ngay lập tức.
8. Vì nếu kẻ tấn công chiếm được quyền trên một máy, họ có thể xóa log local để xóa dấu vết; log tập trung trên server riêng (không dễ bị truy cập từ máy bị xâm nhập) đảm bảo bằng chứng điều tra sự cố vẫn còn nguyên vẹn.
9. UDP nhanh hơn nhưng có thể mất gói (không đảm bảo), phù hợp log khối lượng lớn không quá quan trọng từng dòng. TCP đảm bảo gửi tin cậy hơn (không mất gói) nhưng chậm hơn, phù hợp log cần toàn vẹn cao (audit, bảo mật).
10. Xem log của lần khởi động **trước đó** (boot -1), không phải lần hiện tại — hữu ích khi điều tra sự cố xảy ra ngay trước một lần reboot (ví dụ crash gây khởi động lại).

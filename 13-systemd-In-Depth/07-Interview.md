---
title: "07 - Interview Questions"
module: 13
tags: [linux, sysadmin, module-13, interview]
---

# 07 — Câu hỏi phỏng vấn

1. `systemctl enable` và `systemctl start` khác nhau thế nào? Vì sao thường cần cả hai?
2. Phân biệt `Wants=`, `Requires=`, `After=`. Vì sao `After=` một mình không đủ để đảm bảo dependency đã sẵn sàng?
3. Giải thích các giá trị `Type=` trong khối `[Service]`: `simple`, `forking`, `oneshot`, `notify`.
4. Vì sao phải chạy `daemon-reload` sau khi sửa unit file?
5. So sánh systemd timer và cron. Nêu một ưu thế cụ thể của timer.
6. Unit file tự viết nên đặt ở thư mục nào? Vì sao không nên đặt vào `/usr/lib/systemd/system/`?
7. `systemctl mask` khác `systemctl disable` ở điểm nào?
8. Giải thích cơ chế `StartLimitIntervalSec=`/`StartLimitBurst=` dùng để làm gì.
9. Làm sao chẩn đoán một service báo "failed" ngay sau khi start?
10. `target` trong systemd tương ứng khái niệm gì ở SysVinit? Vì sao target linh hoạt hơn?

## Đáp án gợi ý (tự chấm)

1. `enable` tạo symlink để service tự khởi động cùng hệ thống ở lần boot sau, không chạy ngay. `start` chạy ngay lập tức nhưng không ảnh hưởng việc tự khởi động sau này. Cần cả hai (`enable --now`) để vừa chạy ngay vừa tự khởi động khi reboot.
2. `Wants=` là dependency khuyến nghị (fail vẫn tiếp tục), `Requires=` là dependency bắt buộc (fail thì unit hiện tại cũng fail), `After=` chỉ quy định thứ tự khởi động, không tự kéo theo việc khởi động unit kia. Cần khai báo cả `Wants=`/`Requires=` **và** `After=` để vừa đảm bảo được khởi động vừa đúng thứ tự.
3. `simple`: coi active ngay khi exec. `forking`: tiến trình chính fork rồi thoát, con mới là service thật. `oneshot`: chạy một lần rồi thoát hẳn, không phải tiến trình nền liên tục. `notify`: service tự báo sẵn sàng qua `sd_notify()`, chính xác nhất.
4. Vì systemd cache nội dung unit file trong bộ nhớ; sửa file trên đĩa mà không `daemon-reload` khiến `restart` vẫn dùng cấu hình cũ đã cache.
5. systemd timer tích hợp sẵn log qua `journalctl`, hỗ trợ chạy bù (`Persistent=true`) nếu máy tắt đúng lúc lẽ ra chạy, tận dụng được cơ chế dependency/ordering như mọi unit khác — cron không có các khả năng này.
6. `/etc/systemd/system/` — thư mục ưu tiên cao nhất dành cho cấu hình admin, không bị ghi đè khi package nâng cấp (khác `/usr/lib/systemd/system/` do package quản lý).
7. `disable` chỉ ngăn tự khởi động cùng hệ thống, vẫn `start` thủ công được. `mask` chặn triệt để mọi cách khởi động (tạo symlink tới `/dev/null`), kể cả khi làm dependency của unit khác.
8. Giới hạn số lần restart trong một khoảng thời gian (ví dụ tối đa 3 lần trong 60 giây) — nếu vượt, systemd dừng hẳn việc restart (`start-limit-hit`) để tránh crash loop tiêu tốn tài nguyên vô ích.
9. Dùng `systemctl status ten.service` xem exit code và vài dòng log gần nhất, `journalctl -u ten.service -n 50` xem chi tiết log của riêng unit đó, `journalctl -xe` xem giải thích lỗi mở rộng.
10. Tương ứng "runlevel". Target linh hoạt hơn vì có thể kế thừa/kết hợp nhiều target khác thay vì chỉ là một số cố định (0-6) như runlevel, và mỗi target khai báo rõ ràng unit nào thuộc về nó qua `Wants=`/`Requires=` thay vì quy ước ngầm bằng thư mục `/etc/rcX.d/`.

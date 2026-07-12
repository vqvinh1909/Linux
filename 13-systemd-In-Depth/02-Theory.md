---
title: "02 - Theory"
module: 13
tags: [linux, sysadmin, module-13, theory, systemd, unit]
---

# 02 — Lý thuyết: Unit, Dependency, Target, Timer

## Unit — đơn vị quản lý cơ bản của systemd

Mọi thứ systemd quản lý (service, thiết bị, mount point, tác vụ định kỳ...) đều là một **unit**, mỗi loại có hậu tố riêng:

| Loại unit | Hậu tố | Vai trò |
|---|---|---|
| Service | `.service` | Một tiến trình/daemon (nginx, sshd, ứng dụng tự viết) |
| Socket | `.socket` | Một socket mạng/Unix — hỗ trợ "socket activation" (khởi động service khi có kết nối đến, không cần chạy sẵn) |
| Timer | `.timer` | Lên lịch chạy một unit khác theo thời gian — thay thế `cron` |
| Target | `.target` | Nhóm nhiều unit lại, tương đương "runlevel" kiểu cũ (đã học ở [[../04-Boot-Process/README|Module 04]]) |
| Mount | `.mount` | Một điểm mount filesystem |
| Path | `.path` | Kích hoạt unit khác khi một file/thư mục thay đổi |
| Device | `.device` | Đại diện cho một thiết bị phần cứng do udev quản lý |

## Cấu trúc unit file

Một file `.service` điển hình gồm 3 khối:

```ini
[Unit]
Description=My Custom Application
After=network.target

[Service]
Type=simple
ExecStart=/opt/myapp/bin/myapp
Restart=on-failure
User=myappuser

[Install]
WantedBy=multi-user.target
```

| Khối | Vai trò |
|---|---|
| `[Unit]` | Mô tả, dependency/ordering với unit khác |
| `[Service]` | Cấu hình cách chạy tiến trình (lệnh khởi động, restart policy, user chạy...) |
| `[Install]` | Unit này thuộc target nào khi `enable` (kích hoạt tự khởi động cùng hệ thống) |

### `Type=` — cách systemd nhận biết service đã "sẵn sàng"

| Giá trị | Ý nghĩa |
|---|---|
| `simple` (mặc định) | Coi service đã chạy ngay khi tiến trình được exec, không đợi thêm tín hiệu gì |
| `forking` | Tiến trình chính sẽ fork rồi thoát, tiến trình con mới là service thật (kiểu daemon truyền thống) |
| `oneshot` | Chạy một lần rồi thoát hẳn, không phải tiến trình chạy nền liên tục (thường dùng cho script khởi tạo) |
| `notify` | Service tự gửi tín hiệu "đã sẵn sàng" về systemd qua `sd_notify()` — chính xác nhất, cần ứng dụng hỗ trợ |

## Dependency vs Ordering — hai khái niệm hay bị nhầm lẫn

| Directive | Loại | Ý nghĩa |
|---|---|---|
| `Requires=` | Dependency (bắt buộc) | Nếu unit phụ thuộc fail, unit này cũng fail theo |
| `Wants=` | Dependency (khuyến nghị) | Cố gắng khởi động unit kia cùng, nhưng nếu nó fail, unit này **vẫn tiếp tục** |
| `After=` | Ordering (thứ tự) | Chỉ định unit này khởi động **sau** unit kia — **không** tự động kéo theo việc khởi động unit kia |
| `Before=` | Ordering (thứ tự) | Ngược lại với `After=` |
| `Conflicts=` | Dependency (loại trừ) | Hai unit không được chạy cùng lúc — kích hoạt cái này sẽ dừng cái kia |

> [!warning] `After=` không phải là dependency
> Đây là hiểu lầm phổ biến nhất khi viết unit file: khai báo `After=postgresql.service` **chỉ** quy định thứ tự (nếu cả hai đều được khởi động, service này sẽ đợi sau), **không** đảm bảo `postgresql.service` thực sự được khởi động. Muốn đảm bảo cả hai, cần khai báo **cả** `Wants=postgresql.service` (hoặc `Requires=`) **và** `After=postgresql.service` cùng nhau.

## Target — nhóm trạng thái hệ thống

Target tương đương khái niệm "runlevel" của SysVinit nhưng linh hoạt hơn nhiều (một target có thể kế thừa/kết hợp nhiều target khác). Các target quan trọng: `multi-user.target` (hệ thống đầy đủ, không GUI — tương đương runlevel 3 cũ), `graphical.target` (thêm GUI — tương đương runlevel 5), `rescue.target`/`emergency.target` (chế độ khắc phục sự cố, đã thực hành ở Module 04).

## systemd timer — thay thế cron

Một timer luôn đi kèm một service cùng tên (trừ khi chỉ định khác qua `Unit=`):

```ini
# backup.timer
[Timer]
OnCalendar=*-*-* 02:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

```ini
# backup.service
[Unit]
Description=Backup /etc hang dem

[Service]
Type=oneshot
ExecStart=/usr/local/bin/backup-etc.sh
```

## Ưu điểm và Nhược điểm: systemd timer vs cron

| Tiêu chí | `cron` | systemd timer |
|---|---|---|
| Cú pháp lịch | Ngắn gọn (`0 2 * * *`) nhưng khó nhớ | Dài hơn nhưng dễ đọc (`OnCalendar=*-*-* 02:00:00`) |
| Log tích hợp | Không có sẵn, phải tự redirect | Tích hợp sẵn `journalctl -u ten.service` |
| Chạy bù nếu máy tắt lúc lẽ ra chạy | Không hỗ trợ | `Persistent=true` tự chạy bù ngay khi máy khởi động lại |
| Phụ thuộc/thứ tự với service khác | Không có cơ chế | Tận dụng đầy đủ `After=`/`Wants=` như mọi unit khác |
| Độ phổ biến/quen thuộc | Rất phổ biến, gần như mọi sysadmin đều biết | Ít phổ biến hơn, cần học thêm cú pháp `OnCalendar=` |
| Khi nào dùng | Script đơn giản, môi trường không dùng systemd (hiếm ở 2026) hoặc quen thuộc cũ | Môi trường đã dùng systemd toàn diện, cần log/dependency tích hợp |

## FAQ

**Hỏi: `systemctl enable` và `systemctl start` khác nhau thế nào?**
Trả lời: `enable` chỉ tạo symlink để service **tự khởi động cùng hệ thống ở lần boot tiếp theo**, không khởi động ngay. `start` khởi động service **ngay lập tức** nhưng không ảnh hưởng việc nó có tự chạy sau khi reboot hay không. Cần cả hai (`systemctl enable --now ten.service`) để vừa chạy ngay vừa tự khởi động sau này.

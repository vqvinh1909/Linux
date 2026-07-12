---
title: "02 - Theory"
module: 14
tags: [linux, sysadmin, module-14, theory, journald, syslog]
---

# 02 — Lý thuyết: journald, rsyslog, logrotate

## journald — nhật ký tích hợp systemd

journald (`systemd-journald`) thu thập log từ nhiều nguồn (stdout/stderr của mọi service systemd, kernel log qua `/dev/kmsg`, syslog truyền thống, audit log) và lưu vào một định dạng **binary có cấu trúc, đánh chỉ mục sẵn** — cho phép truy vấn nhanh theo nhiều tiêu chí (unit, thời gian, mức độ nghiêm trọng, PID...) mà không cần công cụ text-processing như `grep`/`awk`.

> [!warning] journald KHÔNG persistent theo mặc định
> Với `Storage=auto` (giá trị mặc định trong `/etc/systemd/journald.conf`), journald **chỉ lưu tạm trong RAM** (`/run/log/journal/`, dạng tmpfs) — **mất hoàn toàn khi reboot** — trừ khi thư mục `/var/log/journal/` đã tồn tại từ trước. Đây là hiểu lầm phổ biến: nhiều người tưởng journald luôn lưu bền vững mặc định. Cần chủ động cấu hình để có log lịch sử qua các lần khởi động lại (xem [[04-Commands]]).

## rsyslog — kiến trúc syslog truyền thống

rsyslog kế thừa giao thức syslog (RFC 5424) lâu đời, ghi log ra **file text thuần** tại `/var/log/` (`/var/log/syslog` trên Debian/Ubuntu, `/var/log/messages` trên RHEL-family), dễ đọc trực tiếp bằng `cat`/`grep`/`tail` mà không cần công cụ chuyên dụng. Trên hầu hết distro hiện đại, journald và rsyslog **chạy song song**: journald thu thập trước, rsyslog nhận chuyển tiếp qua socket và ghi ra file text truyền thống — không phải journald thay thế hoàn toàn rsyslog.

## Log Priority (Severity) — chuẩn syslog

| Mức (số) | Tên | Ý nghĩa |
|---|---|---|
| 0 | `emerg` | Hệ thống không dùng được |
| 1 | `alert` | Cần xử lý ngay lập tức |
| 2 | `crit` | Điều kiện nghiêm trọng |
| 3 | `err` | Lỗi |
| 4 | `warning` | Cảnh báo |
| 5 | `notice` | Bình thường nhưng đáng chú ý |
| 6 | `info` | Thông tin |
| 7 | `debug` | Chi tiết gỡ lỗi |

**Nguyên lý:** số càng **thấp** càng **nghiêm trọng** (ngược trực giác với nhiều người mới) — `emerg` (0) nghiêm trọng nhất, `debug` (7) ít quan trọng nhất.

## Log Facility — phân loại nguồn gốc log

Facility phân loại log theo **thành phần hệ thống** phát sinh (ví dụ `kern` cho kernel, `auth` cho xác thực, `cron` cho tác vụ định kỳ, `local0`-`local7` dành cho ứng dụng tùy chỉnh) — kết hợp cùng priority tạo thành một cặp `facility.priority` dùng để định tuyến log trong cấu hình rsyslog (ví dụ ghi mọi log `auth.*` vào file riêng `/var/log/auth.log`).

## `logrotate` — xoay vòng log tránh đầy đĩa

Log tích lũy không giới hạn sẽ sớm chiếm hết dung lượng đĩa. `logrotate` (chạy định kỳ qua cron hoặc systemd timer, tùy distro) thực hiện: đổi tên file log hiện tại (`app.log` → `app.log.1`), nén các bản cũ hơn, xóa bản quá cũ theo chính sách giữ lại (retention), và báo cho ứng dụng đang ghi log biết cần mở lại file mới (qua tín hiệu hoặc script `postrotate`).

## Ưu điểm và Nhược điểm: journald vs rsyslog

| Tiêu chí | journald | rsyslog |
|---|---|---|
| Định dạng lưu trữ | Binary, có cấu trúc, đánh chỉ mục | Text thuần, đọc trực tiếp được |
| Tốc độ truy vấn phức tạp | Nhanh (nhờ index) | Chậm hơn với file lớn (cần `grep`/`awk`) |
| Đọc bằng công cụ đơn giản | Không (cần `journalctl`) | Có (`cat`, `tail`, `grep`) |
| Persistent mặc định | Không (`Storage=auto`, cần cấu hình) | Có (luôn ghi file ngay) |
| Tích hợp với systemd unit | Rất chặt (tự động thu thập stdout/stderr mọi service) | Cần cấu hình chuyển tiếp từ journald |
| Gửi log tới server tập trung | Hỗ trợ qua `systemd-journal-remote` (ít phổ biến hơn) | Hỗ trợ tốt, lâu đời, phổ biến rộng rãi trong doanh nghiệp |

## FAQ

**Hỏi: Vì sao log của một service biến mất sau khi reboot dù service đó vẫn chạy bình thường trước đó?**
Trả lời: Rất có thể journal đang ở chế độ volatile (`Storage=auto` và `/var/log/journal/` chưa tồn tại) — log chỉ lưu trong RAM (`/run/log/journal/`) và bị xóa hoàn toàn mỗi lần khởi động lại. Cần cấu hình `Storage=persistent` để giữ log qua các lần reboot (xem [[04-Commands]]).

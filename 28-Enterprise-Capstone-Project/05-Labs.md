---
title: "05 - Labs (Dự án Capstone)"
module: 28
tags: [linux, sysadmin, module-28, labs, capstone]
---

# 05 — Dự án Capstone: Xây dựng hệ thống Web-DB-Backup hoàn chỉnh

> Đây là dự án lớn, chia thành 7 giai đoạn tuần tự — mỗi giai đoạn phải hoàn tất và xác minh trước khi chuyển sang giai đoạn tiếp theo. Không có "đáp án mẫu" chi tiết như các lab trước — hãy tự tổng hợp lệnh từ các module tương ứng (tham chiếu ở mỗi giai đoạn).

## Giai đoạn 1 (Beginner): Chuẩn bị hạ tầng và user tập trung

- [ ] Xác nhận 3 VM `web01`, `db01`, `backup01` đang chạy, cùng mạng nội bộ (Module 02, 15).
- [ ] Tạo user quản trị chung `deploy_user` với cùng UID/GID trên cả 3 VM (Module 09).
- [ ] Thiết lập SSH key-based login không mật khẩu giữa `deploy_user` trên cả 3 VM (Module 16).

**Xác minh:** `ssh deploy_user@db01 whoami` từ `web01` chạy thành công không cần nhập mật khẩu.

## Giai đoạn 2 (Intermediate): Storage nền tảng cho `db01`

- [ ] Thiết lập LVM trên `db01`: PV → VG → LV (Module 20), format XFS, mount vào `/var/lib/postgresql` (hoặc thư mục dữ liệu tương đương).
- [ ] Cài đặt PostgreSQL (hoặc MySQL/MariaDB), khởi tạo 1 database mẫu với dữ liệu test.

**Xác minh:** `df -h /var/lib/postgresql` hiển thị đúng dung lượng LV đã tạo; `systemctl is-active postgresql` trả về `active`.

## Giai đoạn 3 (Intermediate): Firewall giữa các VM

- [ ] Thiết lập firewall trên `web01`: chỉ mở 22 (giới hạn IP quản trị), 80, 443 (Module 18).
- [ ] Thiết lập firewall trên `db01`: chỉ mở 22 (giới hạn IP quản trị), cổng database chỉ từ IP của `web01`.
- [ ] Thiết lập firewall trên `backup01`: chỉ mở 22, cổng rsyslog (514/6514).

**Xác minh:** từ máy ngoài dải IP quản trị, `ssh` vào cả 3 VM đều bị từ chối; từ `web01`, kết nối tới `db01` đúng cổng database thành công.

## Giai đoạn 4 (Advanced): Security Hardening đồng bộ

- [ ] Áp dụng SSH hardening (khóa Ed25519, tắt password auth, tắt root login) trên cả 3 VM (Module 26).
- [ ] Xác nhận MAC (SELinux/AppArmor) đang ở chế độ `Enforcing`/`Enforce` trên cả 3 VM.
- [ ] Cài đặt và cấu hình `fail2ban` với jail `sshd` + `recidive` trên cả 3 VM.

**Xác minh:** đăng nhập bằng mật khẩu bị từ chối trên cả 3 VM; `sudo fail2ban-client status sshd` chạy được trên cả 3.

## Giai đoạn 5 (Advanced): Log tập trung

- [ ] Cấu hình `backup01` làm rsyslog server (Module 14).
- [ ] Cấu hình `web01` và `db01` gửi log về `backup01`.

**Xác minh:** tạo một sự kiện log test trên `web01` (ví dụ `logger "test message from web01"`), xác nhận xuất hiện trong log tập trung trên `backup01`.

## Giai đoạn 6 (Mini Project — Enterprise): Backup có kiểm thử

- [ ] Viết script backup tự động (Module 22) chạy `rsync --link-dest` từ `db01` sang `backup01` hàng ngày qua cron.
- [ ] Thực hiện kiểm thử restore: khôi phục 1 bản backup vào môi trường test riêng, xác minh bằng checksum (Module 23).
- [ ] Áp dụng quy tắc 3-2-1-1-0: xác nhận có bản off-site (đã có qua `backup01` khác VM vật lý/logic) và cân nhắc bản immutable.

**Xác minh:** checksum dữ liệu gốc và dữ liệu sau restore khớp nhau hoàn toàn.

## Giai đoạn 7 (Enterprise Capstone chính thức): Bài Troubleshooting mô phỏng

Xem chi tiết kịch bản đầy đủ tại [[06-Troubleshooting]] — đây là bài kiểm tra năng lực thực chiến cuối cùng của toàn khóa, **không có hướng dẫn từng bước**.

## Checklist tổng kết hoàn thành Capstone

- [ ] Quản trị user tập trung: user nhất quán trên 3 VM
- [ ] Giám sát hiệu năng: `sysstat` hoạt động trên cả 3 VM
- [ ] Log tập trung: mọi log gửi về `backup01` thành công
- [ ] Firewall giữa các VM: đúng nguyên tắc least privilege, đã kiểm thử
- [ ] Backup/restore: đã kiểm thử restore thành công, checksum khớp
- [ ] Hardening bảo mật: SSH key-only, MAC enforcing, fail2ban hoạt động trên cả 3 VM
- [ ] Đã hoàn thành bài troubleshooting mô phỏng ở Giai đoạn 7

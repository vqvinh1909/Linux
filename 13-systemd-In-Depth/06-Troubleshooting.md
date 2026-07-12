---
title: "06 - Troubleshooting"
module: 13
tags: [linux, sysadmin, module-13, troubleshooting]
---

# 06 — Troubleshooting

## Sự cố 1: Service báo "failed" ngay sau khi start

**Chẩn đoán theo thứ tự:**
```bash
systemctl status ten.service        # xem exit code, dong log gan nhat
journalctl -u ten.service -n 50       # xem 50 dong log gan nhat cua rieng unit nay
journalctl -xe                          # xem giai thich chi tiet loi
```

**Nguyên nhân thường gặp:** đường dẫn trong `ExecStart=` sai hoặc file không có quyền thực thi, biến môi trường cần thiết chưa khai báo (`Environment=` trong `[Service]`), user chỉ định trong `User=` không có quyền truy cập tài nguyên cần thiết.

## Sự cố 2: Sửa unit file nhưng `restart` vẫn dùng cấu hình cũ

**Nguyên nhân gốc:** quên `sudo systemctl daemon-reload` sau khi sửa file `.service` trên đĩa — systemd vẫn giữ bản cache trong bộ nhớ.

**Khắc phục:** luôn chạy `daemon-reload` ngay sau khi sửa bất kỳ unit file nào, trước khi `restart`.

## Sự cố 3: Service khởi động trước khi dependency thực sự sẵn sàng

**Triệu chứng:** ứng dụng crash lúc khởi động vì không kết nối được database, dù đã khai báo `After=postgresql.service`.

**Nguyên nhân gốc:** `After=` chỉ đảm bảo **thứ tự** tiến trình được exec, không đảm bảo PostgreSQL đã thực sự sẵn sàng nhận kết nối (nếu PostgreSQL dùng `Type=simple`, systemd coi nó "active" ngay khi tiến trình exec, không đợi database thực sự load xong dữ liệu).

**Khắc phục:** thêm cơ chế retry/wait trong chính ứng dụng (kết nối lại nếu thất bại lần đầu), hoặc dùng `Type=notify` nếu dependency hỗ trợ, hoặc thêm `ExecStartPre=` script kiểm tra sẵn sàng trước khi service chính thực sự chạy.

## Sự cố 4: Crash loop — service liên tục restart rồi fail

**Chẩn đoán:**
```bash
systemctl status ten.service    # neu thay "start-limit-hit", da cham gioi han restart
```

**Nguyên nhân:** `Restart=on-failure` không có giới hạn (`StartLimitBurst=`/`StartLimitIntervalSec=`) khiến service restart liên tục vô hạn khi lỗi gốc chưa được sửa, tốn tài nguyên CPU không cần thiết.

**Khắc phục:** luôn cấu hình `StartLimitIntervalSec=`/`StartLimitBurst=` cùng `Restart=on-failure` (xem Lab 5); khi gặp "start-limit-hit", sửa lỗi gốc rồi `systemctl reset-failed ten.service` trước khi start lại.

## Common Mistakes

- Đặt unit file tự viết vào `/usr/lib/systemd/system/` thay vì `/etc/systemd/system/` — bị ghi đè khi package nâng cấp.
- Nhầm `enable` (tự khởi động cùng hệ thống) với `start` (chạy ngay) — cần cả hai cho hầu hết trường hợp thực tế.
- Dùng `Type=simple` cho ứng dụng cần thời gian khởi tạo dài, khiến các service phụ thuộc (`After=`) khởi động quá sớm.
- Quên `daemon-reload` sau khi sửa unit file.

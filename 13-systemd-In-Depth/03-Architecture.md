---
title: "03 - Architecture"
module: 13
tags: [linux, sysadmin, module-13, architecture, diagram]
---

# 03 — Kiến trúc & Sơ đồ

## Sơ đồ 1: Quan hệ giữa Target và các Service

```
+-------------------+
| multi-user.target |
+-------------------+
         |
         v  (target 'muon' hoac 'yeu cau' cac service sau)
+-----------------------------+   +----------------------------+   +--------------------------------+
| nginx.service (Wants+After) |   | sshd.service (Wants+After) |   | myapp.service (Requires+After) |
+-----------------------------+   +----------------------------+   +--------------------------------+
```

Đọc sơ đồ: `multi-user.target` không tự thân "khởi động" 3 service này bằng lệnh trực tiếp — nó chỉ khai báo `Wants=`/`Requires=` các service này trong file target (hoặc ngược lại, mỗi service khai báo `WantedBy=multi-user.target` trong khối `[Install]` của chính nó). `nginx.service` và `sshd.service` dùng `Wants=` (khuyến nghị, không bắt buộc — nếu một trong hai fail, hệ thống vẫn tiếp tục boot). `myapp.service` dùng `Requires=` (bắt buộc — nếu fail, ảnh hưởng tới cả target). `After=` đi kèm ở cả ba chỉ quy định **thứ tự** khởi động, không thay thế được `Wants=`/`Requires=`.

## Sơ đồ 2: Quy trình khởi động một Service

```
+--------------------------------------------------------------------------+
|                       systemctl start ten.service                        |
+--------------------------------------------------------------------------+
                                     |
                                     v
+--------------------------------------------------------------------------+
|     systemd doc unit file, kiem tra After/Requires da san sang chua      |
+--------------------------------------------------------------------------+
                                     |
                                     v
+--------------------------------------------------------------------------+
|                  Fork + exec tien trinh theo ExecStart=                  |
+--------------------------------------------------------------------------+
                                     |
                                     v
+--------------------------------------------------------------------------+
| Kiem tra Type=: simple/oneshot/notify... de xac dinh khi nao la 'active' |
+--------------------------------------------------------------------------+
                                     |
                                     v
+--------------------------------------------------------------------------+
|               Service chuyen trang thai: active (running)                |
+--------------------------------------------------------------------------+
```

Đọc sơ đồ: bước "kiểm tra `Type=`" là điểm khác biệt quan trọng nhất giữa các service — với `Type=simple`, systemd coi service đã "active" ngay khi tiến trình được exec (không đợi gì thêm), có thể dẫn tới tình huống service khác `After=` nó khởi động trước khi nó thực sự sẵn sàng nhận kết nối. `Type=notify` chính xác nhất vì service tự báo cáo thời điểm thật sự sẵn sàng qua `sd_notify()`, nhưng đòi hỏi ứng dụng phải hỗ trợ cơ chế này.

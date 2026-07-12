---
title: "08 - Summary"
module: 13
tags: [linux, sysadmin, module-13, summary]
---

# 08 — Tóm tắt

Module này đào sâu systemd — không chỉ là "công cụ boot" mà là hệ thống quản lý toàn diện mọi loại unit (service, socket, timer, target, mount, path). Unit file gồm 3 khối `[Unit]`/`[Service]`/`[Install]`; `Wants=`/`Requires=` quyết định dependency thật sự, `After=`/`Before=` chỉ quy định thứ tự — cần cả hai loại directive để đảm bảo cả việc khởi động lẫn đúng trình tự. `Type=` xác định cách systemd nhận biết service "sẵn sàng". systemd timer thay thế `cron` với ưu thế log tích hợp và chạy bù khi máy tắt đúng lúc lẽ ra chạy.

**Điểm cần nhớ:**
- `enable` = tự khởi động cùng hệ thống; `start` = chạy ngay — thường cần cả hai.
- `After=` không phải dependency — cần kèm `Wants=`/`Requires=`.
- Luôn `daemon-reload` sau khi sửa unit file.
- Unit file tự viết đặt ở `/etc/systemd/system/`.
- Luôn cấu hình `StartLimitBurst=` cùng `Restart=on-failure` để tránh crash loop.

**Tiếp theo:** [[../14-Logging/README|Module 14 — Logging]] đào sâu vào `journalctl` và hệ thống log — công cụ chẩn đoán chính đã dùng xuyên suốt module này để debug service.

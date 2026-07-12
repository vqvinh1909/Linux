---
title: "01 - Introduction"
module: 17
tags: [linux, sysadmin, module-17, introduction]
---

# 01 — Giới thiệu

## Giới thiệu

`ssh web01` hoạt động được nhờ một hệ thống tra cứu tên nằm bên dưới — dù trong lab dùng `/etc/hosts`, tên miền thật lại cần cả một kiến trúc phân tán toàn cầu để phân giải. Module này giải thích DNS từ cấu trúc phân cấp gốc tới cách một máy Linux hiện đại thực sự phân giải tên: không còn đọc thẳng `/etc/resolv.conf` như trước, mà đi qua `systemd-resolved` — điều nhiều tài liệu cũ chưa cập nhật.

## Mục tiêu học tập

Xem [[README]]. Tóm tắt: DNS hierarchy, record type, `systemd-resolved`, `dig`/`nslookup`.

## Kiến thức nền cần có trước

- Đã hoàn thành [[../16-Remote-Access-File-Transfer/README|Module 16]].
- Hiểu UDP/TCP từ [[../15-Networking-Fundamentals/README|Module 15]] — DNS dùng cả hai tùy tình huống.

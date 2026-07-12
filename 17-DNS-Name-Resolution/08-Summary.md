---
title: "08 - Summary"
module: 17
tags: [linux, sysadmin, module-17, summary]
---

# 08 — Tóm tắt

Module này giải thích DNS từ kiến trúc phân cấp (root → TLD → authoritative) tới cách một máy Linux hiện đại thực sự phân giải tên: ứng dụng gửi truy vấn recursive tới stub resolver `127.0.0.53` do `systemd-resolved` quản lý, resolver này (hoặc DNS server tiếp theo) mới thực hiện các truy vấn iterative đi qua toàn bộ hệ thống phân cấp. `/etc/hosts` luôn được kiểm tra trước DNS theo `nsswitch.conf`, có thể "che" mất record thật nếu chứa dữ liệu cũ. `systemd-resolved` là kiến trúc 2 lớp — `/etc/resolv.conf` chỉ là symlink, sửa trực tiếp không có tác dụng lâu dài.

**Điểm cần nhớ:**
- `/etc/resolv.conf` hiện đại chỉ chứa `127.0.0.53` — đây là thiết kế có chủ đích, không phải lỗi.
- `hosts: files dns` — `/etc/hosts` luôn được kiểm tra trước DNS.
- Cache tồn tại ở nhiều tầng, mỗi tầng có TTL riêng — thay đổi DNS không có hiệu lực tức thì toàn cầu.
- `dig +trace` là công cụ tốt nhất để quan sát trực tiếp quy trình iterative.

**Tiếp theo:** [[../18-Firewall/README|Module 18 — Firewall]] hoàn thiện Part II với kiến thức kiểm soát traffic mạng — bước cuối cùng trước khi chuyển sang Part III với các chủ đề nâng cao hơn.

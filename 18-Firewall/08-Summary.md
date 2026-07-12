---
title: "08 - Summary"
module: 18
tags: [linux, sysadmin, module-18, summary]
---

# 08 — Tóm tắt

Module này khép lại Part II với kiến trúc firewall Linux hiện đại: `nftables` là công nghệ lọc gói tin chuẩn ở kernel từ ~2019-2020, `iptables` cũ giờ chỉ là lớp tương thích (`iptables-nft`) dịch sang nftables, còn `firewalld`/`ufw` là frontend sysadmin thao tác hàng ngày — tất cả hội tụ về cùng một backend. Firewall hiện đại mặc định stateful (theo dõi connection tracking), giúp chỉ cần cho phép traffic đi ra là đủ. Nguyên tắc default-deny (chặn mặc định, mở tường minh) là chuẩn bảo mật, áp dụng theo host-based firewall cho từng máy theo đúng vai trò của nó (defense in depth).

**Điểm cần nhớ:**
- Luôn mở port SSH **trước** khi bật firewall trên server truy cập từ xa.
- `--permanent` trên `firewalld` cần `--reload` mới có hiệu lực.
- Timeout = drop/service không chạy; refused = reject/không lắng nghe.
- Chỉ dùng một frontend firewall (`ufw` hoặc `firewalld`) trên mỗi máy, không dùng cả hai.

**Tiếp theo:** kết thúc Part II — Intermediate. [[../19-Storage-Fundamentals/README|Module 19 — Storage Fundamentals]] mở đầu Part III — Advanced, đào sâu vào partitioning và filesystem ở mức chi tiết hơn nhiều so với Module 03.

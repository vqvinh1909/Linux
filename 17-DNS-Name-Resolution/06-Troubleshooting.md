---
title: "06 - Troubleshooting"
module: 17
tags: [linux, sysadmin, module-17, troubleshooting]
---

# 06 — Troubleshooting

## Sự cố 1: Không phân giải được bất kỳ tên miền nào

**Chẩn đoán theo thứ tự:**
```bash
resolvectl status                   # co DNS server nao duoc cau hinh khong
ping -c 2 8.8.8.8                     # test bang IP truoc, loai tru van de DNS khoi van de mang chung
dig @8.8.8.8 example.com +short         # hoi thang mot DNS server cong khai, bo qua cau hinh he thong
```

**Nguyên nhân thường gặp:** chưa cấu hình DNS server (thiếu `nameservers:` trong Netplan), firewall chặn port 53, hoặc `systemd-resolved` không chạy.

## Sự cố 2: Ứng dụng thấy IP cũ dù DNS đã cập nhật

**Nguyên nhân gốc:** cache tồn tại ở nhiều tầng (`systemd-resolved` local, recursive resolver ISP, thậm chí cache trong chính ứng dụng như trình duyệt) — mỗi tầng có TTL riêng, không đồng bộ ngay lập tức.

**Chẩn đoán và khắc phục:** dùng phương pháp phân tầng ở Lab 5 — kiểm tra `/etc/hosts` trước, `resolvectl query` (cache local), `resolvectl flush-caches`, rồi `dig @dns-server` (bỏ qua mọi cache) để xác định chính xác tầng nào đang giữ dữ liệu cũ.

## Sự cố 3: `/etc/hosts` "che" mất DNS record thật

**Triệu chứng:** DNS server đã trả về đúng IP mới (xác nhận bằng `dig`), nhưng `ping`/ứng dụng vẫn dùng IP cũ.

**Nguyên nhân gốc:** một dòng cũ trong `/etc/hosts` khớp đúng tên miền, và theo `nsswitch.conf` (`hosts: files dns`), `files` được kiểm tra **trước** `dns` — tìm thấy trong `/etc/hosts` là dừng lại, không bao giờ hỏi tới DNS.

**Khắc phục:** `grep <ten_mien> /etc/hosts`, xóa hoặc sửa dòng cũ.

## Sự cố 4: Sửa `/etc/resolv.conf` trực tiếp không có tác dụng

**Nguyên nhân gốc:** trên hệ thống dùng `systemd-resolved`, `/etc/resolv.conf` là symlink tới `stub-resolv.conf` do `systemd-resolved` quản lý — sửa trực tiếp bị ghi đè lại ở lần cập nhật kế tiếp (DHCP renew, Netplan apply).

**Khắc phục:** cấu hình DNS qua Netplan (`nameservers:`) hoặc `resolvectl dns <interface> <IP>`, không sửa `resolv.conf` trực tiếp.

## Common Mistakes

- Debug DNS bằng cách chỉ chạy `dig` (hỏi thẳng DNS server) mà quên rằng ứng dụng thực tế đi qua `systemd-resolved` — hai kết quả có thể khác nhau nếu cache local khác biệt.
- Quên kiểm tra `/etc/hosts` trước khi nghi ngờ DNS server bị lỗi.
- Sửa `/etc/resolv.conf` trực tiếp trên hệ thống dùng `systemd-resolved`, rồi thắc mắc vì sao thay đổi "tự nhiên mất".
- Không hiểu TTL — mong đợi thay đổi DNS có hiệu lực tức thì trên mọi máy trên thế giới.

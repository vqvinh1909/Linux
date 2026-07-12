---
title: "07 - Interview Questions"
module: 17
tags: [linux, sysadmin, module-17, interview]
---

# 07 — Câu hỏi phỏng vấn

1. Giải thích kiến trúc phân cấp DNS: root, TLD, authoritative.
2. Phân biệt truy vấn recursive và iterative. Ai thực hiện loại nào trong một lần phân giải điển hình?
3. Nêu 4 loại DNS record phổ biến và vai trò của chúng.
4. Vì sao `/etc/resolv.conf` trên hệ thống hiện đại chỉ chứa `127.0.0.53`?
5. Giải thích thứ tự tra cứu trong `nsswitch.conf` với dòng `hosts: files dns`.
6. Vì sao một tên miền vừa đổi IP có thể chưa có hiệu lực ngay trên máy người dùng?
7. `dig` và `resolvectl query` có thể cho kết quả khác nhau — vì sao?
8. Sửa trực tiếp `/etc/resolv.conf` trên hệ thống dùng `systemd-resolved` có tác dụng lâu dài không? Vì sao?
9. `dig +trace` dùng để làm gì? Nó minh họa khái niệm nào đã học ở lý thuyết?
10. PTR record khác gì so với A record?

## Đáp án gợi ý (tự chấm)

1. Root (13 cụm server toàn cầu, biết TLD server ở đâu) → TLD (ví dụ `.com`, biết authoritative server của từng domain) → Authoritative (lưu trữ record thật của tên miền cụ thể). Không server nào biết toàn bộ, mỗi tầng chỉ biết chỉ đường tới tầng tiếp theo.
2. Recursive: bên nhận truy vấn tự đi lấy toàn bộ kết quả, chỉ trả về câu trả lời cuối. Iterative: bên nhận chỉ trả lời "không biết, hỏi X". Trong một lần phân giải điển hình, ứng dụng thực hiện truy vấn recursive tới resolver; resolver đó lại thực hiện các truy vấn iterative đi qua root/TLD/authoritative.
3. A (tên miền → IPv4), AAAA (tên miền → IPv6), CNAME (bí danh trỏ tên miền khác), MX (mail server), TXT (dữ liệu text, thường xác minh/SPF/DKIM), NS (chỉ định name server), PTR (IP → tên miền, reverse).
4. Vì `/etc/resolv.conf` là symlink trỏ tới `stub-resolv.conf` do `systemd-resolved` quản lý; `127.0.0.53` là stub resolver local — mọi ứng dụng gửi truy vấn qua đây, `systemd-resolved` mới thực sự chuyển tiếp ra DNS server thật, có cache riêng và hỗ trợ nhiều interface/DNS khác nhau.
5. `files` (kiểm tra `/etc/hosts`) được tra cứu **trước**, chỉ hỏi `dns` nếu không tìm thấy trong đó — một entry sai/cũ trong `/etc/hosts` sẽ che mất DNS record thật.
6. Vì cache tồn tại ở nhiều tầng (local resolver, recursive resolver ISP, ứng dụng) với TTL riêng — thay đổi DNS chỉ lan tỏa hoàn toàn sau khi TTL của mọi tầng cache hết hạn.
7. `dig` mặc định hỏi thẳng DNS server cấu hình, bỏ qua `systemd-resolved`; `resolvectl query` đi đúng luồng mà ứng dụng thực tế trên hệ thống sử dụng (bao gồm cache local của `systemd-resolved`) — hai kết quả có thể khác nhau nếu cache local chưa cập nhật.
8. Không lâu dài — `systemd-resolved` sẽ ghi đè lại file này ở lần cập nhật tiếp theo (DHCP renew, Netplan apply). Cần cấu hình đúng qua Netplan hoặc `resolvectl` để thay đổi bền vững.
9. Mô phỏng từng bước truy vấn iterative thực tế: root → TLD → authoritative, hiển thị chính xác server nào trả lời ở mỗi bước — minh họa trực quan khái niệm iterative resolution đã học.
10. A record ánh xạ tên miền → IP (forward lookup). PTR record ánh xạ ngược IP → tên miền (reverse lookup), thường dùng để xác minh danh tính server (ví dụ chống spam email).

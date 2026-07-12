---
title: "06 - Troubleshooting"
module: 18
tags: [linux, sysadmin, module-18, troubleshooting]
---

# 06 — Troubleshooting

## Sự cố 1: Tự khóa mình ngoài server sau khi bật firewall

**Triệu chứng:** vừa `ufw enable`/`firewall-cmd --reload` xong, mất kết nối SSH ngay lập tức, không thể kết nối lại.

**Nguyên nhân gốc:** chưa có rule cho phép port SSH trước khi bật chính sách deny-incoming mặc định.

**Khắc phục:** cần truy cập console vật lý/hypervisor (Module 02/04) để `ufw disable` hoặc sửa lại rule. **Phòng ngừa** là quan trọng nhất: luôn `allow 22/tcp` (hoặc port SSH tùy chỉnh) **trước** khi enable firewall.

## Sự cố 2: Rule đã thêm nhưng không có hiệu lực

**Chẩn đoán (RHEL-family):**
```bash
sudo firewall-cmd --zone=public --list-ports    # rule co trong danh sach RUNTIME khong
sudo firewall-cmd --permanent --zone=public --list-ports    # rule co trong PERMANENT khong
```

**Nguyên nhân thường gặp:** thêm rule với `--permanent` nhưng quên `--reload` — rule chỉ nằm trong cấu hình lưu trữ, chưa áp dụng vào runtime đang chạy.

**Khắc phục:** `sudo firewall-cmd --reload` sau mọi thay đổi `--permanent`.

## Sự cố 3: Kết nối bị "connection refused" thay vì "timeout" — hoặc ngược lại

**Phân biệt:**
- **Timeout** (không phản hồi gì): thường do rule `drop` (im lặng loại bỏ gói tin) hoặc do dịch vụ không chạy.
- **Connection refused** (phản hồi ngay lập tức, báo từ chối): thường do `reject` (chủ động gửi phản hồi từ chối) hoặc do **không có firewall chặn** nhưng dịch vụ đích thực sự không lắng nghe ở port đó.

**Chẩn đoán:**
```bash
ss -tulnp | grep <port>       # dich vu co dang lang nghe port nay khong
sudo nft list ruleset            # xem rule that su dang ap dung
```

## Sự cố 4: Cả `ufw` và `firewalld` cùng cài, xung đột rule

**Triệu chứng:** rule tưởng đã áp dụng nhưng hành vi thực tế không như mong đợi, khó dự đoán.

**Nguyên nhân gốc:** hai frontend (`ufw` và `firewalld`) độc lập, không biết về nhau, cùng ghi rule vào `nftables` — thứ tự và tương tác giữa chúng khó kiểm soát.

**Khắc phục:** chỉ cài đặt và kích hoạt **một** frontend duy nhất trên mỗi server; gỡ hoặc tắt hẳn frontend còn lại.

## Common Mistakes

- Bật firewall mà quên mở port SSH trước — lỗi phổ biến và gây hậu quả nghiêm trọng nhất trong module này.
- Quên `--reload` sau khi thêm rule `--permanent` trên `firewalld`.
- Cài cả `ufw` lẫn `firewalld` trên cùng một máy.
- Chỉ dựa vào firewall trung tâm, không cấu hình host-based firewall cho từng máy (bỏ qua nguyên tắc defense in depth).

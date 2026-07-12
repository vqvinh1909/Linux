---
title: "06 - Troubleshooting"
module: 07
tags: [linux, sysadmin, module-07, troubleshooting]
---

# 06 — Troubleshooting

## Sự cố 1: Regex "không khớp gì cả" dù pattern trông đúng

**Nguyên nhân thường gặp:**
- Nhầm BRE/ERE: dùng `grep 'a+b'` (BRE, `+` là ký tự thường) thay vì `grep -E 'a+b'` hoặc `grep 'a\+b'`.
- Ký tự đặc biệt của shell bị hiểu nhầm trước khi tới `grep` (ví dụ `$` trong regex bị shell double-quote xử lý khác single-quote).
- Quên rằng `grep` mặc định phân biệt hoa/thường.

**Chẩn đoán:** luôn dùng **single quote** `'...'` bao quanh pattern (tránh shell mở rộng biến `$`), thử pattern đơn giản trước rồi phức tạp dần, thêm `-i` để loại trừ khả năng do hoa/thường.

## Sự cố 2: `sed -i` sửa nhầm, không có bản backup

**Triệu chứng:** file cấu hình bị thay đổi sai, không có cách hoàn tác.

**Nguyên nhân gốc:** dùng `sed -i` (không hậu tố) trực tiếp trên file production mà không kiểm tra trước.

**Khắc phục:** khôi phục từ backup hệ thống hoặc version control (nếu file nằm trong Git). Đây chính là lý do Best Practice ở [[04-Commands]] luôn nhấn mạnh `sed -i.bak` hoặc test bằng cách bỏ `-i` trước.

**Phòng ngừa:** với file cấu hình quan trọng, luôn `cp file.conf file.conf.bak` thủ công trước khi sửa bất kể dùng công cụ gì — không chỉ riêng `sed`.

## Sự cố 3: `awk` lấy sai cột do delimiter không đúng

**Triệu chứng:** `awk '{print $1}'` trả về kết quả kỳ lạ, hoặc trả về cả dòng.

**Nguyên nhân gốc:** dữ liệu đầu vào không phân tách bằng khoảng trắng (delimiter mặc định của `awk`) mà bằng dấu khác (ví dụ CSV dùng dấu phẩy, `/etc/passwd` dùng dấu `:`), nhưng quên chỉ định `-F`.

```bash
awk '{print $1}' /etc/passwd        # SAI: khong co dau cach, ca dong la $1
awk -F: '{print $1}' /etc/passwd    # DUNG: chi dinh delimiter la ":"
```

**Chẩn đoán:** in `NF` (số field đếm được) để kiểm tra `awk` có tách đúng số cột mong đợi không: `awk -F: '{print NF}' /etc/passwd`.

## Sự cố 4: `uniq -c` đếm sai, ra kết quả trùng lặp rải rác

**Nguyên nhân gốc:** `uniq` chỉ loại bỏ/đếm các dòng **trùng liên tiếp** — không tự động gom các dòng giống nhau nằm rải rác trong file. Quên `sort` trước `uniq` là lỗi phổ biến nhất khi mới học pipeline thống kê.

```bash
uniq -c access.log              # SAI neu file chua sap xep
sort access.log | uniq -c       # DUNG
```

## Common Mistakes

- Dùng double quote `"..."` cho pattern regex chứa `$`, khiến shell hiểu nhầm thành biến môi trường.
- Quên rằng `grep`/`sed` mặc định là BRE, viết `(a|b)` (cú pháp ERE) rồi thắc mắc vì sao không hoạt động.
- Chạy `sed -i` trên file cấu hình đang được service đọc mà không backup, không kiểm tra cú pháp (`nginx -t`, `sshd -t`...) trước khi reload service.
- Dùng `awk '{print $1}'` cho dữ liệu CSV mà quên `-F,`.

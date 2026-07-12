---
title: "04 - Commands"
module: 07
tags: [linux, sysadmin, module-07, commands]
---

# 04 — Lệnh: grep, sed, awk, cut, sort, uniq, tr, xargs

## `grep` — lọc dòng khớp pattern

| Tham số | Ý nghĩa |
|---|---|
| `-i` | Không phân biệt hoa/thường |
| `-v` | Đảo ngược: in dòng KHÔNG khớp |
| `-c` | Chỉ đếm số dòng khớp |
| `-n` | In kèm số thứ tự dòng |
| `-r`, `-R` | Đệ quy vào thư mục con |
| `-E` | Dùng ERE (Extended Regex) |
| `-P` | Dùng PCRE (chỉ có ở GNU grep) |
| `-w` | Khớp nguyên từ (word boundary) |
| `-A n` / `-B n` / `-C n` | In thêm n dòng sau/trước/cả hai xung quanh dòng khớp |

```bash
grep -in "error" /var/log/syslog
grep -c "404" /var/log/nginx/access.log
grep -vE "^#|^$" /etc/ssh/sshd_config   # loai bo dong comment va dong trong
grep -A3 -B1 "Failed password" /var/log/auth.log
```

## `sed` — stream editor

| Tham số / Cú pháp | Ý nghĩa |
|---|---|
| `s/tim/thay/` | Thay thế lần khớp **đầu tiên** trên mỗi dòng |
| `s/tim/thay/g` | Thay thế **tất cả** lần khớp trên mỗi dòng (global) |
| `-i` | Sửa trực tiếp vào file (in-place) |
| `-i.bak` | Sửa in-place nhưng giữ bản gốc `.bak` (an toàn hơn) |
| `-n` cùng `p` | Chỉ in dòng được chọn tường minh (tắt in mặc định) |
| `d` | Xóa dòng khớp |
| `-E` | Dùng ERE thay vì BRE |

```bash
sed 's/old/new/g' file.txt                     # in ra stdout, khong sua file
sed -i.bak 's/old/new/g' file.txt               # sua tai cho, giu ban goc .bak
sed -n '/error/p' /var/log/syslog                # chi in dong chua "error"
sed '/^#/d' /etc/ssh/sshd_config                 # xoa moi dong comment
```

> [!warning] An toàn khi dùng `-i`
> `sed -i` (không có hậu tố backup) ghi đè file ngay lập tức, không thể hoàn tác. Luôn dùng `sed -i.bak` khi thao tác trên file cấu hình quan trọng, hoặc test trước bằng cách bỏ `-i` để xem output ra stdout.

## `awk` — xử lý theo field

| Cú pháp | Ý nghĩa |
|---|---|
| `awk '{print $1}'` | In field 1 (mặc định phân tách bằng khoảng trắng) |
| `awk -F: '{print $1}'` | Đổi field separator thành `:` |
| `awk '$3 > 100 {print}'` | Chỉ in dòng có field 3 lớn hơn 100 |
| `awk '{sum+=$1} END{print sum}'` | Cộng dồn field 1, in tổng ở cuối |
| `awk 'BEGIN{...} {...} END{...}'` | 3 khối: trước khi đọc / mỗi dòng / sau khi đọc xong |
| `NF` | Số field trên dòng hiện tại |
| `NR` | Số thứ tự dòng hiện tại (Number of Record) |

```bash
awk -F: '{print $1, $3}' /etc/passwd             # in username va UID
ps aux | awk '$3 > 50 {print $2, $3, $11}'       # tien trinh dung >50% CPU
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -10   # top 10 IP
```

> [!note] mawk vs gawk
> Ubuntu (từ 24.04 trở đi) mặc định dùng `mawk` (nhanh, gọn) thay vì `gawk`; RHEL/Fedora mặc định `gawk` (đầy đủ GNU extension hơn). Script AWK dùng cú pháp POSIX chuẩn (như các ví dụ trên) chạy tốt trên cả hai; nếu dùng GNU-only extension, cần cài `gawk` tường minh trên Ubuntu (`apt install gawk`).

## `cut`, `sort`, `uniq`, `tr`, `xargs` — công cụ phụ trợ

| Lệnh | Vai trò |
|---|---|
| `cut -d: -f1,3` | Cắt field theo delimiter (đơn giản hơn `awk` khi chỉ cần trích cột, không cần tính toán) |
| `sort` | Sắp xếp dòng (`-n` số, `-r` đảo ngược, `-k2` sắp theo field 2, `-u` loại trùng) |
| `uniq -c` | Đếm số dòng trùng liên tiếp — **phải `sort` trước** vì `uniq` chỉ so dòng liền kề |
| `tr 'a-z' 'A-Z'` | Chuyển đổi ký tự (translate), không hiểu regex |
| `xargs` | Nhận input từ stdin, biến thành **tham số dòng lệnh** cho lệnh khác |

```bash
cut -d: -f1,7 /etc/passwd                        # username va shell
sort -k3 -n access.log                            # sap xep theo cot 3, dang so
sort access.log | uniq -c | sort -rn              # dem so lan xuat hien, sap giam dan
find /tmp -name "*.tmp" | xargs rm -v             # xoa hang loat file tim duoc
echo "abc" | tr 'a-z' 'A-Z'                       # -> ABC
```

**Best Practice:** khi dùng `xargs` với tên file có khoảng trắng, luôn kết hợp `find -print0` và `xargs -0` để tránh lỗi tách sai tên file: `find /tmp -name "*.tmp" -print0 | xargs -0 rm -v`.

---
title: "03 - Architecture"
module: 26
tags: [linux, sysadmin, module-26, architecture, diagram]
---

# 03 — Kiến trúc & Sơ đồ

## Sơ đồ 1: Thứ tự kiểm tra DAC rồi đến MAC

```
+--------------------------------------------------------------------+
| Tien trinh (vd Apache) co gang doc/ghi 1 file                      |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| BUOC 1 - DAC: kernel kiem tra rwx/ACL theo user/group so huu       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| Neu DAC cho phep -> BUOC 2 - MAC: SELinux/AppArmor kiem tra policy |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| Chi khi CA HAI buoc deu cho phep, thao tac moi duoc thuc hien      |
+--------------------------------------------------------------------+
```

Đọc sơ đồ: MAC không thay thế DAC mà **bổ sung thêm một lớp kiểm tra** phía sau — một thao tác phải vượt qua **cả hai** lớp mới được thực hiện. Đây là lý do dù tiến trình chạy với quyền root (vượt qua mọi kiểm tra DAC), nó vẫn có thể bị MAC chặn nếu hành vi đó không nằm trong policy cho phép.

## Sơ đồ 2: Các lớp Defense-in-Depth

```
+-------------------------------------------------------------+
| Lop 1 (trong cung): SSH key-only, PermitRootLogin no        |
+-------------------------------------------------------------+

+-------------------------------------------------------------+
| Lop 2: Firewall default-deny, gioi han SSH theo IP quan tri |
+-------------------------------------------------------------+

+-------------------------------------------------------------+
| Lop 3: Va loi tu dong (unattended-upgrades / dnf-automatic) |
+-------------------------------------------------------------+

+-------------------------------------------------------------+
| Lop 4: MAC - SELinux/AppArmor enforcing                     |
+-------------------------------------------------------------+

+-------------------------------------------------------------+
| Lop 5: fail2ban + jail recidive chong brute-force           |
+-------------------------------------------------------------+

+-------------------------------------------------------------+
| Lop 6 (ngoai cung): Audit log day ve he thong tap trung     |
+-------------------------------------------------------------+
```

Đọc sơ đồ: các lớp được liệt kê theo thứ tự **ưu tiên triển khai**, không phải thứ tự "tấn công đi qua" — Lớp 1-2 (khóa truy cập, giảm bề mặt tấn công) mang lại hiệu quả bảo mật lớn nhất với chi phí thấp nhất, nên luôn triển khai trước. Các lớp sau bổ sung thêm chiều sâu, không lớp nào một mình là đủ.

## Sơ đồ 3: Luồng hoạt động của `fail2ban`

```
+-------------------------------------------------------------------+
| Log SSH ghi nhan dang nhap that bai lien tuc tu 1 IP              |
+-------------------------------------------------------------------+
                                 |
                                 v
+-------------------------------------------------------------------+
| Filter (regex) cua fail2ban nhan dien dung pattern loi            |
+-------------------------------------------------------------------+
                                 |
                                 v
+-------------------------------------------------------------------+
| Jail ap dung nguong: qua N lan that bai trong T giay -> BAN       |
+-------------------------------------------------------------------+
                                 |
                                 v
+-------------------------------------------------------------------+
| fail2ban tu dong them rule firewall chan IP do trong X phut/gio   |
+-------------------------------------------------------------------+
                                 |
                                 v
+-------------------------------------------------------------------+
| Neu IP do bi ban LAP LAI nhieu lan -> jail 'recidive' ban DAI HAN |
+-------------------------------------------------------------------+
```

Đọc sơ đồ: `fail2ban` không tự nó chặn traffic — nó **giám sát log** và **ra lệnh cho firewall** (Module 18) chặn hộ. Jail `recidive` (bước cuối) là cơ chế leo thang tự động: từ ban ngắn hạn (giờ) lên ban dài hạn (ngày/tuần) cho các IP tái phạm liên tục, giảm tải đáng kể mà không cần admin can thiệp thủ công mỗi lần.

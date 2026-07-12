---
title: "06 - Troubleshooting"
module: 10
tags: [linux, sysadmin, module-10, troubleshooting]
---

# 06 — Troubleshooting

## Sự cố 1: "Permission denied" dù `ls -l` cho thấy quyền có vẻ đúng

**Chẩn đoán theo thứ tự:**
```bash
ls -l file.txt              # quyen tren chinh file
ls -ld $(dirname file.txt)    # quyen tren THU MUC CHUA file (hay bi bo qua)
getfacl file.txt               # co ACL an nao khong (dau '+' o cuoi chuoi quyen)
id                               # user hien tai thuoc nhung group nao
```

**Nguyên nhân thường gặp:** quên rằng thao tác trên thư mục (tạo/xóa/đổi tên file bên trong) phụ thuộc quyền `w` của **thư mục**, không phải của file; hoặc file có ACL entry hạn chế hơn quyền rwx hiển thị; hoặc user chưa ở trong group cần thiết cho phiên đăng nhập hiện tại (xem lại [[../09-User-Group-Management/README|Module 09]]).

## Sự cố 2: `umask` sai làm lộ file nhạy cảm

**Triệu chứng:** file cấu hình chứa mật khẩu/API key được tạo với quyền `644` (other đọc được) thay vì `600`.

**Nguyên nhân gốc:** `umask` hệ thống mặc định `022` cho phép other đọc — phù hợp cho file thông thường nhưng nguy hiểm cho file chứa bí mật nếu ứng dụng không tự `chmod` sau khi tạo.

**Khắc phục:** đặt `umask 077` cho user/service tạo file nhạy cảm, hoặc luôn `chmod 600` tường minh ngay sau khi tạo file trong script.

## Sự cố 3: `chmod` ghi đè mất ACL đã cấu hình

**Triệu chứng:** sau khi chạy `chmod` để "sửa nhanh" quyền group, các ACL entry cho user/group cụ thể trước đó không còn hoạt động như mong đợi.

**Nguyên nhân gốc:** `chmod` trên group bit thực chất sửa **ACL mask** — giới hạn quyền tối đa mà mọi ACL entry (trừ owner và other) có thể có, dù entry đó đã được `setfacl` cấp quyền cao hơn.

**Khắc phục:** sau khi `chmod`, luôn `getfacl` kiểm tra lại; nếu cần sửa quyền trên file có ACL, ưu tiên dùng `setfacl` thay vì `chmod`.

## Sự cố 4: SGID trên thư mục không có tác dụng như mong đợi

**Triệu chứng:** file mới tạo trong thư mục có SGID vẫn mang primary group của user tạo, không phải group của thư mục.

**Nguyên nhân gốc thường gặp:** SGID bị mất khi thư mục bị `chmod` lại (không dùng ký hiệu `g+s`/`2xxx`, mà `chmod 755` ghi đè toàn bộ mất luôn SGID); hoặc file được tạo bằng cách `mv` từ nơi khác vào (giữ nguyên metadata gốc, không kích hoạt lại quy tắc kế thừa của SGID — SGID chỉ áp dụng khi file được **tạo mới** trong thư mục đó).

## Common Mistakes

- Quên `-R` khi cần `chmod`/`chown` đệ quy cho cả thư mục con.
- Dùng `chmod 777` để "sửa nhanh" lỗi permission thay vì tìm đúng nguyên nhân — mở toang bảo mật không cần thiết.
- Đặt SUID trên binary tự viết mà không kiểm tra kỹ lỗ hổng bảo mật (buffer overflow trong binary có SUID = leo thang đặc quyền tới root).
- Tưởng ACL luôn được giữ nguyên khi `cp`/`tar` — nhiều công cụ cần cờ riêng (`cp -p`/`--preserve=all`, `tar --acls`) mới giữ được ACL khi sao chép.

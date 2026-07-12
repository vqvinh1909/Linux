---
title: "03 - Architecture"
module: 25
tags: [linux, sysadmin, module-25, architecture, diagram]
---

# 03 — Kiến trúc & Sơ đồ

## Sơ đồ 1: Cơ chế `strace` chèn vào giữa tiến trình và kernel (`ptrace`)

```
+-------------------------------------------------------------+
| Tien trinh ung dung goi system call (vd: open(), connect()) |
+-------------------------------------------------------------+
                              |
                              v
+-------------------------------------------------------------+
| strace (qua co che ptrace) CHEN VAO giua, ghi lai loi goi   |
+-------------------------------------------------------------+
                              |
                              v
+-------------------------------------------------------------+
| Kernel thuc thi syscall that, tra ket qua NGUOC lai         |
+-------------------------------------------------------------+
                              |
                              v
+-------------------------------------------------------------+
| strace in ra: ten syscall + tham so + ket qua/errno         |
+-------------------------------------------------------------+
```

Đọc sơ đồ: `strace` không sửa đổi hành vi chương trình, chỉ "quan sát" mọi lệnh gọi hệ thống thông qua cơ chế `ptrace` của kernel — đây là lý do `strace` có thể dùng để chẩn đoán chính xác chương trình đang làm gì mà không cần sửa code hay có source code.

## Sơ đồ 2: Phân biệt ECONNREFUSED và ETIMEDOUT

```
+----------------------------------------------------------------+
| ECONNREFUSED                                                   |
+----------------------------------------------------------------+
+----------------------------------------------------------------+
| Goi tin DA DEN dich, nhan RST ngay lap tuc                     |
+----------------------------------------------------------------+
+----------------------------------------------------------------+
| => Service dich CHUA chay hoac sai cong, MANG binh thuong      |
+----------------------------------------------------------------+

+----------------------------------------------------------------+
| ETIMEDOUT                                                      |
+----------------------------------------------------------------+
+----------------------------------------------------------------+
| Goi tin KHONG nhan phan hoi trong thoi gian cho                |
+----------------------------------------------------------------+
+----------------------------------------------------------------+
| => Firewall chan hoac routing loi, KHONG PHAI loi service dich |
+----------------------------------------------------------------+
```

Đọc sơ đồ: hai loại lỗi kết nối này đòi hỏi hướng điều tra hoàn toàn khác nhau — `ECONNREFUSED` hướng về phía service đích (kiểm tra `systemctl status`, cổng lắng nghe đúng chưa), `ETIMEDOUT` hướng về phía hạ tầng mạng giữa 2 điểm (firewall — Module 18, routing — Module 15). Nhầm lẫn giữa hai loại lỗi này là nguyên nhân phổ biến khiến điều tra sự cố đi sai hướng ngay từ đầu.

## Sơ đồ 3: Bộ ba công cụ chẩn đoán mạng đầy đủ

```
+-------------------------+
| ss -tlnp                |  -> Tien trinh nao dang LANG NGHE cong nao tren may nay?
+-------------------------+
+-------------------------+
| strace -e trace=network |  -> Ung dung dang CO gang lam gi (connect/bind) va ket qua syscall?
+-------------------------+
+-------------------------+
| tcpdump                 |  -> Goi tin THUC SU co di ra/vao khong, noi dung header la gi?
+-------------------------+
```

Đọc sơ đồ: ba công cụ trả lời ba câu hỏi ở ba tầng khác nhau — cấu hình đang lắng nghe (`ss`), hành vi ứng dụng gọi kernel (`strace`), và sự thật khách quan trên dây mạng (`tcpdump`). Khi kết quả của cả ba nhất quán với nhau, root cause gần như chắc chắn được xác định; khi có mâu thuẫn (ví dụ `strace` cho thấy `connect()` được gọi đúng nhưng `tcpdump` không thấy gói SYN nào), vấn đề chắc chắn nằm ở tầng mạng bên dưới ứng dụng.

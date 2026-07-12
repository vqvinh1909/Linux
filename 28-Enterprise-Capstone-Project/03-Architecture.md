---
title: "03 - Architecture"
module: 28
tags: [linux, sysadmin, module-28, architecture, diagram]
---

# 03 — Sơ đồ hệ thống

## Sơ đồ 1: Kiến trúc tổng thể 3 VM và chính sách firewall

```
+----------+
| Internet |
+----------+
     |  (cong 80, 443)
     v
+---------------------------------------------------------------------+
| web01 - Nginx, firewall (22 gioi han IP QT, 80, 443), SSH hardening |
+---------------------------------------------------------------------+
          |  (cong 5432, chi tu web01)
          v
+---------------------------------------------------------------------------+
| db01 - Database tren LVM, firewall (22 gioi han IP QT, 5432 chi tu web01) |
+---------------------------------------------------------------------------+
          |  (rsync qua SSH 22 + rsyslog 514/6514)
          v
+---------------------------------------------------------------------+
| backup01 - Nhan backup rsync + Log tap trung (rsyslog server), RAID |
+---------------------------------------------------------------------+
```

Đọc sơ đồ: traffic chỉ đi theo **một chiều duy nhất** ở mỗi mũi tên — Internet chỉ vào được `web01`, `web01` chỉ được phép gọi `db01` (không có chiều ngược lại), và cả `web01`/`db01` chỉ được phép **gửi đi** dữ liệu tới `backup01` (không có kết nối ngược từ `backup01` khởi tạo vào 2 máy kia). Đây là ứng dụng trực tiếp của Least Privilege ở mức kiến trúc mạng: mỗi VM chỉ có đúng quyền truy cập nó thực sự cần.

## Sơ đồ 2: Luồng dữ liệu backup và log hội tụ về `backup01`

```
+-----------------------------------------------------------------+
| web01: rsync backup config + gui log qua rsyslog                |
+-----------------------------------------------------------------+

+-----------------------------------------------------------------+
| db01: rsync backup du lieu (LVM snapshot) + gui log qua rsyslog |
+-----------------------------------------------------------------+

                                \
                        \               /
                            v   v
+---------------------------------------------------------------------+
| backup01: /backup/web01/, /backup/db01/, /var/log/remote/ (rsyslog) |
+---------------------------------------------------------------------+
```

Đọc sơ đồ: `backup01` đóng vai trò **hội tụ (aggregation point)** cho cả 2 loại dữ liệu quan trọng nhất của hệ thống — bản sao dữ liệu (backup) và bằng chứng vận hành (log). Đây là lý do `backup01` cần được hardening và bảo vệ ở mức cao nhất trong 3 VM (Module 26): nếu VM này bị xâm nhập, kẻ tấn công có quyền truy cập cả backup lẫn lịch sử log của toàn hệ thống.

## Sơ đồ 3: Quy trình điều tra sự cố đa VM

```
+--------------------------------------------------------------------------+
| Nguoi dung bao cao: website cham/loi                                     |
+--------------------------------------------------------------------------+
                                     |
                                     v
+--------------------------------------------------------------------------+
| Buoc 1: kiem tra web01 (Nginx status, log, vmstat/iostat)                |
+--------------------------------------------------------------------------+
                                     |
                                     v
+--------------------------------------------------------------------------+
| Buoc 2: neu web01 binh thuong -> kiem tra ket noi web01 -> db01          |
+--------------------------------------------------------------------------+
                                     |
                                     v
+--------------------------------------------------------------------------+
| Buoc 3: neu ket noi binh thuong -> kiem tra db01 (query cham? disk day?) |
+--------------------------------------------------------------------------+
                                     |
                                     v
+--------------------------------------------------------------------------+
| Buoc 4: doi chieu log tap trung tren backup01 theo dung khung gio        |
+--------------------------------------------------------------------------+
                                     |
                                     v
+--------------------------------------------------------------------------+
| Buoc 5: xac dinh root cause, khac phuc, ghi lai postmortem               |
+--------------------------------------------------------------------------+
```

Đọc sơ đồ: quy trình điều tra luôn đi từ **điểm gần người dùng nhất** (`web01` — tầng traffic vào trước tiên) rồi mới lần ngược về các tầng phía sau (`db01`), thay vì đoán mò nhảy thẳng vào một VM bất kỳ. Bước 4 (đối chiếu log tập trung) tận dụng đúng thành phần đã thiết kế ở Sơ đồ 2 — đây là lý do log tập trung không phải "tính năng phụ" mà là công cụ thiết yếu để rút ngắn thời gian điều tra sự cố đa máy.

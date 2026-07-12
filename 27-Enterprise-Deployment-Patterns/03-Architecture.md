---
title: "03 - Architecture"
module: 27
tags: [linux, sysadmin, module-27, architecture, diagram]
---

# 03 — Kiến trúc & Sơ đồ

## Sơ đồ 1: Quy trình Packer + Ansible xây dựng Golden Image

```
+-------------------------------------------------------------------+
| Packer dung 1 may ao tam thoi (builder instance) tu ISO/image nen |
+-------------------------------------------------------------------+
                                 |
                                 v
+-------------------------------------------------------------------+
| Ansible chay playbook qua SSH: cai goi, hardening, cau hinh user  |
+-------------------------------------------------------------------+
                                 |
                                 v
+-------------------------------------------------------------------+
| Packer dong goi ket qua thanh Golden Image (VM template/AMI)      |
+-------------------------------------------------------------------+
                                 |
                                 v
+-------------------------------------------------------------------+
| Golden Image duoc dung de tao MOI server production tu do         |
+-------------------------------------------------------------------+
```

Đọc sơ đồ: builder instance là **tạm thời** — nó tồn tại chỉ trong lúc build, bị hủy ngay sau khi image được đóng gói xong. Ansible playbook dùng ở bước này thường là **cùng một bộ playbook** dùng để cấu hình server mutable đang chạy — đảm bảo tính nhất quán giữa image mới và các server đang vận hành.

## Sơ đồ 2: Mutable vs Immutable — cách xử lý khi cần rollback

```
+----------------------------------------------------------------------+
| MUTABLE: sua truc tiep server dang chay                              |
+----------------------------------------------------------------------+
+----------------------------------------------------------------------+
| -> rollback = sua NGUOC tung thay doi (phuc tap, de sai sot)         |
+----------------------------------------------------------------------+

+----------------------------------------------------------------------+
| IMMUTABLE: build image moi, THAY THE toan bo instance cu             |
+----------------------------------------------------------------------+
+----------------------------------------------------------------------+
| -> rollback = deploy lai image phien ban TRUOC (don gian, chac chan) |
+----------------------------------------------------------------------+
```

Đọc sơ đồ: khác biệt cốt lõi nằm ở việc Immutable không bao giờ để lại "trạng thái trung gian mơ hồ" — mỗi lần thay đổi là một instance hoàn toàn mới từ một image đã biết rõ nội dung, khiến rollback trở thành thao tác xác định (deterministic) thay vì phải "đoán" xem cần sửa ngược những gì.

## Sơ đồ 3: Phân tách vai trò (Role Separation)

```
+----------------+
| Sysadmin       |  -> sudo full tren OS, KHONG dung truc tiep vao du lieu app
+----------------+
+----------------+
| DBA            |  -> quyen tren database engine, KHONG sudo OS-level
+----------------+
+----------------+
| Developer      |  -> quyen deploy code qua CI/CD, KHONG SSH truc tiep production
+----------------+
+----------------+
| Security/Audit |  -> quyen DOC log/config, KHONG quyen SUA he thong
+----------------+
```

Đọc sơ đồ: mỗi vai trò có phạm vi quyền **tách biệt và không chồng lấn** với phạm vi công việc của vai trò khác — đây là ứng dụng trực tiếp của nguyên tắc Least Privilege (Module 26) ở quy mô tổ chức, không phải quy mô một server đơn lẻ. Vai trò Security/Audit đặc biệt quan trọng: có quyền đọc để giám sát nhưng không có quyền sửa, đảm bảo tính độc lập khi kiểm toán.

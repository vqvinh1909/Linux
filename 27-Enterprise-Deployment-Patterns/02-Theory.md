---
title: "02 - Theory"
module: 27
tags: [linux, sysadmin, module-27, theory]
---

# 02 — Lý thuyết

## Mutable vs Immutable Infrastructure

| Tiêu chí | Mutable Infrastructure | Immutable Infrastructure |
|---|---|---|
| Cách cập nhật | Sửa đổi trực tiếp trên server đang chạy (SSH vào, chạy lệnh, sửa file) | Không sửa server đang chạy — build image mới, thay thế toàn bộ instance cũ |
| Configuration drift | Rủi ro cao theo thời gian | Gần như không có — mọi server luôn khớp với image gốc |
| Rollback khi lỗi | Phức tạp, phải "sửa ngược" từng thay đổi | Đơn giản — quay lại deploy image phiên bản trước |
| Phù hợp cho | Hệ thống có trạng thái phức tạp, thay đổi thường xuyên tại chỗ (database truyền thống) | Workload stateless (web server, application server) |
| Công cụ tiêu biểu | Ansible/Puppet/Chef chạy trực tiếp lên server đang sống | Packer (build image) + Terraform/Ansible (provision hạ tầng từ image) |

> [!note] Xu hướng 2026 — mô hình Hybrid
> Các tổ chức trưởng thành hiện nay thường không chọn tuyệt đối một trong hai mô hình, mà áp dụng **hybrid**: Immutable cho các tầng stateless dễ thay thế (web/app server), Mutable cho các tầng có trạng thái phức tạp hơn (database, storage) nơi việc "build lại từ đầu" mỗi lần thay đổi không thực tế.

## Golden Image — quy trình Packer + Ansible

Golden Image là một bản image hệ điều hành đã được cài đặt, cấu hình, và **kiểm thử sẵn** (bao gồm hardening theo Module 26, các gói phần mềm chuẩn, cấu hình logging/monitoring) — dùng làm điểm khởi đầu chung cho mọi server mới, thay vì cài đặt từ ISO gốc mỗi lần.

Quy trình phổ biến năm 2026: **Packer** điều khiển việc dựng một máy ảo tạm thời (builder instance) từ ISO/image nền, **Ansible** chạy playbook cấu hình lên máy đó qua SSH (cài gói, hardening, thiết lập user...), sau đó **Packer** đóng gói kết quả thành image hoàn chỉnh (VM template, AMI, v.v.) để dùng lại nhiều lần.

> [!note] Một nguồn sự thật (single source of truth), hai kênh triển khai
> Điểm mấu chốt của mô hình này: **cùng một Ansible role/playbook** vừa dùng để build golden image (lúc build), vừa dùng để cấu hình các server mutable đang chạy (lúc vận hành) — tránh tình trạng 2 bộ script khác nhau dần "trôi" khỏi nhau theo thời gian.

## Runbook — chuẩn hóa quy trình vận hành

Runbook là tài liệu mô tả **từng bước cụ thể, có thể lặp lại** để thực hiện một tác vụ vận hành (triển khai, xử lý sự cố, bảo trì) — không phụ thuộc vào việc "chỉ một người trong team mới biết cách làm". Một runbook tốt gồm: mục đích, điều kiện tiên quyết, các bước thực hiện tuần tự (kèm lệnh cụ thể), tiêu chí xác nhận thành công, và bước rollback nếu thất bại.

| Thành phần | Ví dụ |
|---|---|
| Mục đích | Triển khai bản vá bảo mật khẩn cấp lên `web01` |
| Điều kiện tiên quyết | Đã backup (Module 23), đã thông báo maintenance window |
| Các bước | Lệnh cụ thể từng bước, không mơ hồ |
| Tiêu chí thành công | `curl` health check trả về 200, `systemctl status` active |
| Rollback | Bước cụ thể để quay lại trạng thái trước nếu có lỗi |

## Role Separation — phân tách vai trò

Áp dụng nguyên tắc Least Privilege (Module 26) ở quy mô tổ chức: mỗi vai trò (sysadmin, DBA, developer, security) chỉ có quyền truy cập đúng phạm vi công việc của mình, không ai có quyền truy cập "toàn quyền mọi thứ" trừ khi thực sự cần thiết. Trong Linux, điều này thể hiện qua `sudo` với quyền hạn chế theo từng nhóm (`/etc/sudoers.d/`, Module 09), tách biệt user quản trị hệ thống và user chạy ứng dụng, và trong bối cảnh lớn hơn là RBAC (Role-Based Access Control) trên các công cụ quản lý cấu hình tập trung (Ansible Automation Platform, v.v.).

> [!warning] Vì sao "một tài khoản root dùng chung cho cả team" là anti-pattern
> Không có audit trail rõ ràng ai đã làm gì (mọi hành động đều ghi nhận là "root"), không thể thu hồi quyền của một cá nhân khi họ rời nhóm mà không đổi mật khẩu chung cho mọi người còn lại, và vi phạm trực tiếp nguyên tắc Least Privilege đã học ở Module 26.

## FAQ

**Vì sao Immutable Infrastructure giúp rollback đơn giản hơn hẳn Mutable?**
Vì rollback trong mô hình Mutable đòi hỏi phải "sửa ngược" chính xác từng thay đổi đã áp dụng lên server đang chạy (dễ sai sót, dễ bỏ sót một số thay đổi). Trong mô hình Immutable, rollback chỉ đơn giản là triển khai lại phiên bản image trước đó — toàn bộ server bị thay thế hoàn toàn, không có trạng thái trung gian mơ hồ nào còn sót lại.

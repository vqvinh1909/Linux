---
title: "07 - Interview Questions"
module: 27
tags: [linux, sysadmin, module-27, interview]
---

# 07 — Câu hỏi phỏng vấn

1. Golden Image là gì? Vì sao nó giải quyết được vấn đề "configuration drift"?
2. So sánh Mutable và Immutable Infrastructure, khi nào nên dùng loại nào?
3. Trình bày quy trình Packer + Ansible xây dựng golden image.
4. Vì sao nên dùng cùng một Ansible playbook cho cả golden image lẫn server mutable, thay vì viết 2 bộ script riêng?
5. Runbook là gì? Một runbook tốt cần có những thành phần nào?
6. Vì sao "một tài khoản root dùng chung cho cả team" là anti-pattern?
7. Giải thích Role Separation và mối liên hệ với nguyên tắc Least Privilege đã học ở Module 26.
8. Vì sao rollback trong mô hình Immutable đơn giản hơn Mutable?
9. Nếu golden image "đóng băng" quá lâu không rebuild, hậu quả gì có thể xảy ra?
10. Trong mô hình hybrid (vừa Mutable vừa Immutable), bạn sẽ chọn tầng nào của một hệ thống 3 tầng (web/app/database) áp dụng Immutable, tầng nào giữ Mutable? Giải thích.

## Đáp án gợi ý (tự chấm)

1. Golden Image là bản image hệ điều hành đã cài đặt/cấu hình/kiểm thử sẵn, dùng làm điểm khởi đầu chung cho mọi server mới. Vì mọi server đều khởi tạo từ cùng một image, chúng không thể "trôi dạt" khỏi nhau như khi cấu hình thủ công từng máy riêng lẻ.
2. Mutable: sửa trực tiếp server đang chạy, phù hợp hệ thống có trạng thái phức tạp (database). Immutable: build image mới và thay thế toàn bộ instance, phù hợp workload stateless (web/app server), rollback đơn giản hơn nhiều.
3. Packer dựng một builder instance tạm thời từ ISO/image nền → Ansible chạy playbook qua SSH lên builder instance đó (cài gói, hardening, cấu hình) → Packer đóng gói kết quả thành golden image (VM template/AMI) để tái sử dụng.
4. Để tránh 2 bộ script khác nhau dần "trôi" khỏi nhau theo thời gian — dùng chung một nguồn sự thật (single source of truth) đảm bảo golden image và server mutable luôn nhất quán về cấu hình.
5. Runbook là tài liệu mô tả từng bước cụ thể, có thể lặp lại, để thực hiện một tác vụ vận hành. Thành phần cần có: mục đích, điều kiện tiên quyết, các bước thực hiện tuần tự, tiêu chí xác nhận thành công, và bước rollback nếu thất bại.
6. Vì không có audit trail rõ ràng ai đã làm gì (mọi hành động ghi nhận là "root"), không thể thu hồi quyền riêng của một cá nhân khi rời nhóm mà không đổi mật khẩu chung cho cả team, vi phạm trực tiếp Least Privilege.
7. Role Separation là việc mỗi vai trò (sysadmin, DBA, developer, security) chỉ có quyền đúng phạm vi công việc của mình, không chồng lấn. Đây là ứng dụng của Least Privilege (mỗi user/tiến trình chỉ nên có quyền tối thiểu cần thiết) ở quy mô tổ chức thay vì quy mô một server đơn lẻ.
8. Vì Immutable không để lại trạng thái trung gian mơ hồ — mỗi lần thay đổi là một instance hoàn toàn mới từ image đã biết rõ nội dung, rollback chỉ là deploy lại phiên bản image trước, không cần "đoán" phải sửa ngược những gì như Mutable.
9. Golden image cũ có thể thiếu các bản vá bảo mật mới, không khớp với cấu hình mới nhất đang áp dụng cho server mutable — server mới tạo ra từ image cũ sẽ có lỗ hổng hoặc cấu hình lỗi thời ngay từ lúc khởi tạo.
10. Ví dụ đáp án: tầng web/app (stateless, dễ thay thế, traffic có thể chuyển hướng qua load balancer trong lúc thay instance) phù hợp Immutable. Tầng database (có trạng thái phức tạp, dữ liệu không thể "build lại từ đầu" mỗi lần thay đổi) phù hợp giữ Mutable, kết hợp chiến lược backup/replication riêng (Module 23).

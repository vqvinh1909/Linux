---
title: "07 - Interview Questions"
module: 09
tags: [linux, sysadmin, module-09, interview]
---

# 07 — Câu hỏi phỏng vấn

1. Vì sao `/etc/passwd` phải đọc được bởi mọi user nhưng `/etc/shadow` thì không?
2. Giải thích các trường trong một dòng `/etc/passwd`.
3. Phân biệt primary group và supplementary group.
4. Kernel/filesystem nhận diện user bằng tên hay bằng UID? Hệ quả gì khi xóa rồi tạo lại user với UID khác?
5. Phân biệt `sudo` và `su` về cơ chế xác thực và khả năng audit.
6. Vì sao nên dùng `usermod -aG` thay vì `usermod -G` khi thêm user vào nhóm?
7. Vì sao phải dùng `visudo` thay vì sửa trực tiếp `/etc/sudoers` bằng editor thường?
8. Tài khoản dịch vụ (service account) nên được cấu hình shell như thế nào? Vì sao?
9. Sau khi thêm user vào nhóm `sudo`, vì sao phiên đăng nhập hiện tại của user đó chưa có hiệu lực ngay?
10. Nêu ưu điểm của việc cấp quyền sudo theo nhóm (`%groupname`) thay vì theo từng user riêng lẻ trong môi trường doanh nghiệp.

## Đáp án gợi ý (tự chấm)

1. Vì nhiều lệnh/tiến trình cần tra cứu username↔UID nên `/etc/passwd` phải mở cho mọi user đọc; nếu mật khẩu mã hóa nằm trong đó sẽ dễ bị lấy để crack offline. Tách riêng `/etc/shadow`, chỉ root đọc được, giảm bề mặt tấn công.
2. `username:x:UID:GID:GECOS:home_dir:shell` — `x` là placeholder (mật khẩu thật ở shadow), UID/GID là số định danh, GECOS là thông tin mô tả, home_dir và shell là thư mục home và shell đăng nhập.
3. Primary group: mỗi user có đúng một, khai báo trong `/etc/passwd`, dùng làm group mặc định khi tạo file. Supplementary group: một user có thể thuộc nhiều, khai báo trong `/etc/group`, dùng để cấp thêm quyền truy cập tài nguyên chia sẻ.
4. Bằng UID (số). Nếu xóa user rồi tạo lại với UID khác, các file cũ (thuộc UID cũ) sẽ không còn được nhận diện là thuộc về user "cùng tên" đó nữa — `ls -l` có thể hiển thị UID số thay vì tên nếu không khớp được entry nào trong `/etc/passwd`.
5. `su` chuyển hẳn sang shell user khác, cần mật khẩu tài khoản đích, không audit chi tiết lệnh. `sudo` chạy một lệnh cụ thể với quyền khác, cần mật khẩu của chính user gọi, ghi log từng lệnh, hỗ trợ phân quyền chi tiết qua sudoers.
6. Vì `usermod -G` (không `-a`) ghi đè toàn bộ danh sách supplementary group hiện tại, làm mất các nhóm cũ; `-a` (append) chỉ thêm vào, giữ nguyên nhóm cũ.
7. `visudo` khóa file trong lúc sửa và kiểm tra cú pháp trước khi ghi đè, từ chối lưu nếu có lỗi — tránh tình huống sudoers bị hỏng cú pháp khiến mọi lệnh sudo (kể cả của root) bị từ chối.
8. Nên đặt shell thành `/usr/sbin/nologin` (hoặc `/bin/false`) để ngăn đăng nhập tương tác — tài khoản dịch vụ chỉ cần chạy tiến trình, không cần (và không nên) có khả năng đăng nhập shell, giảm bề mặt tấn công theo nguyên tắc least privilege.
9. Vì group membership được nạp vào lúc bắt đầu phiên đăng nhập (login session); phiên hiện tại đã nạp danh sách nhóm cũ vào bộ nhớ tiến trình, cần đăng xuất/đăng nhập lại (hoặc dùng `newgrp`) để nạp lại danh sách nhóm mới.
10. Quản lý tập trung: chỉ cần sửa một dòng trong sudoers để thay đổi quyền cho cả nhóm; khi nhân sự vào/ra chỉ cần thêm/xóa user khỏi nhóm mà không phải sửa nhiều file sudoers riêng lẻ; giảm rủi ro sai sót và dễ audit hơn khi số lượng user lớn.

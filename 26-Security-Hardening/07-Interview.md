---
title: "07 - Interview Questions"
module: 26
tags: [linux, sysadmin, module-26, interview]
---

# 07 — Câu hỏi phỏng vấn

1. Phân biệt DAC và MAC. Cho ví dụ tình huống MAC ngăn được thứ mà DAC không ngăn được.
2. So sánh SELinux và AppArmor — khi nào dùng cái nào?
3. Vì sao không nên set SELinux `Permissive` hoặc tắt AppArmor vĩnh viễn khi gặp lỗi khó hiểu?
4. `fail2ban` hoạt động dựa trên cơ chế nào? Jail `recidive` giải quyết vấn đề gì?
5. Vì sao `fail2ban` không phải là giải pháp hoàn chỉnh chống brute-force?
6. Trình bày thứ tự ưu tiên các biện pháp SSH hardening và giải thích vì sao thứ tự đó hợp lý.
7. Vì sao đổi cổng SSH khỏi 22 không được coi là biện pháp bảo mật thật sự?
8. Vì sao Ed25519 được khuyến nghị hơn RSA cho khóa SSH năm 2026?
9. Giải thích "defense-in-depth". Vì sao không lớp phòng thủ nào là "đủ" một mình?
10. Nếu bạn phát hiện `sshd_config` đã bị sửa sai khiến không SSH vào được server production, bạn sẽ xử lý như thế nào (không có quyền truy cập console vật lý)?

## Đáp án gợi ý (tự chấm)

1. DAC: chủ sở hữu file/tiến trình quyết định quyền truy cập (rwx/ACL). MAC: chính sách hệ thống cố định, không thể bị owner ghi đè. Ví dụ: web server chạy bằng root (vượt qua mọi kiểm tra DAC) vẫn có thể bị SELinux/AppArmor chặn không cho ghi vào `/etc/shadow` vì hành vi đó không nằm trong policy.
2. SELinux: chi tiết hơn, mặc định trên RHEL/Rocky/AlmaLinux/Fedora, đường cong học tập dốc hơn. AppArmor: đơn giản hơn, mặc định trên Ubuntu/Debian, dễ tiếp cận hơn nhưng kém chi tiết hơn. Nên dùng công cụ mặc định của distro thay vì chuyển đổi tùy tiện.
3. Vì làm vậy tắt hoàn toàn lớp bảo vệ MAC cho toàn hệ thống, không chỉ riêng hành vi đang gây lỗi — nên dùng `audit2allow`/`aa-logprof` để tạo policy exception có mục tiêu, giữ nguyên phần còn lại của MAC.
4. `fail2ban` giám sát log tìm pattern đăng nhập thất bại lặp lại (qua filter regex), khi vượt ngưỡng (jail) thì tự động thêm rule firewall chặn IP nguồn. Jail `recidive` giám sát chính log của `fail2ban`, áp ban dài hạn hơn cho IP bị ban lặp lại nhiều lần — giảm tải hiệu quả cho bot quét liên tục.
5. Vì tấn công phân tán (botnet, hàng trăm IP khác nhau mỗi IP chỉ thử vài lần) có thể vượt qua ngưỡng ban theo IP đơn lẻ — cần kết hợp thêm xác thực bằng khóa và giới hạn IP nguồn qua firewall.
6. Thứ tự: (1) xác thực khóa + tắt root login — loại bỏ hoàn toàn brute-force mật khẩu; (2) firewall giới hạn IP nguồn — giảm bề mặt tấn công; (3) vá lỗi tự động — đóng lỗ hổng đã biết; (4) fail2ban/đổi cổng — lớp bổ sung. Thứ tự này ưu tiên biện pháp hiệu quả nhất/chi phí thấp nhất trước.
7. Vì kẻ tấn công có chủ đích chỉ cần quét port là tìm ra SSH trong vài giây — đổi cổng chỉ giúp log sạch hơn (ít bot quét ngẫu nhiên), không phải rào cản thật sự với tấn công có mục tiêu.
8. Ed25519 nhanh hơn, an toàn tương đương hoặc hơn, và khóa ngắn hơn nhiều so với RSA ở cùng mức bảo mật — RSA-4096 chỉ còn cần thiết khi phải tương thích với hệ thống cũ chưa hỗ trợ Ed25519.
9. Defense-in-depth là chiến lược xếp chồng nhiều lớp phòng thủ độc lập sao cho một lớp bị vượt qua không làm sụp đổ toàn bộ hệ thống. Không lớp nào hoàn hảo (firewall có thể cấu hình sai, khóa có thể bị đánh cắp, MAC có thể có lỗ hổng) — kết hợp nhiều lớp giảm xác suất bị xâm nhập hoàn toàn xuống mức chấp nhận được.
10. Ví dụ đáp án: dùng console truy cập ngoài băng thông (out-of-band) như iDRAC/iLO/hypervisor console (VMware/Proxmox) hoặc cloud provider's serial console (nếu là VM cloud) để đăng nhập trực tiếp không qua SSH, sửa lại `sshd_config`, chạy `sshd -t` kiểm tra, rồi mới restart `sshd`.

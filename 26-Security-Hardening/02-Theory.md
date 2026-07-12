---
title: "02 - Theory"
module: 26
tags: [linux, sysadmin, module-26, theory]
---

# 02 — Lý thuyết

## DAC vs MAC

| Tiêu chí | DAC (Discretionary Access Control) | MAC (Mandatory Access Control) |
|---|---|---|
| Ai quyết định quyền | Chủ sở hữu file/tiến trình (owner) | Chính sách hệ thống do admin định nghĩa, không thể bị owner ghi đè |
| Cơ chế | `rwx`, ACL (Module 10) | SELinux (label/context), AppArmor (profile theo đường dẫn) |
| Tiến trình bị chiếm quyền | Có toàn bộ quyền của user chạy nó | Bị giới hạn đúng những gì policy cho phép, dù chạy bằng quyền root |
| Ví dụ | User A không cho user B đọc file của mình | Dù web server chạy bằng root, policy MAC vẫn cấm nó ghi vào `/etc/shadow` |

> [!note] Vì sao MAC quan trọng dù đã có DAC
> DAC chỉ giới hạn theo **user**, không giới hạn theo **hành vi cụ thể của tiến trình**. Nếu Apache bị khai thác lỗ hổng và kẻ tấn công thực thi lệnh tùy ý với quyền của user chạy Apache, DAC không ngăn được gì thêm. MAC (SELinux/AppArmor) giới hạn Apache chỉ được đọc/ghi đúng những thư mục/file được khai báo trong policy — dù bị khai thác, thiệt hại vẫn bị khoanh vùng.

## SELinux vs AppArmor

| Tiêu chí | SELinux | AppArmor |
|---|---|---|
| Distro mặc định | RHEL, Rocky Linux, AlmaLinux, Fedora | Ubuntu, Debian, SUSE |
| Cơ chế gán quyền | Label/context gán vào từng file/tiến trình (label-based) | Profile gắn theo đường dẫn chương trình (path-based) |
| Độ chi tiết | Rất cao, kiểm soát chi tiết từng loại thao tác | Đơn giản hơn, dễ đọc/viết policy hơn |
| Độ phức tạp học/triển khai | Cao — đường cong học tập dốc | Thấp hơn — dễ tiếp cận hơn |
| Chế độ hoạt động | `Enforcing` / `Permissive` / `Disabled` | `Enforce` / `Complain` |

> [!warning] Không nên tắt SELinux/AppArmor khi ứng dụng "báo lỗi lạ"
> Cách làm sai phổ biến: gặp lỗi khó hiểu, set SELinux sang `Permissive` hoặc tắt hẳn AppArmor để "cho qua". Đây là hành vi nguy hiểm trên production — thay vào đó, dùng `audit2allow` (SELinux) hoặc xem log denial trong `/var/log/apparmor/` (AppArmor) để tạo **policy exception có mục tiêu** cho đúng hành vi bị chặn, giữ nguyên phần còn lại của MAC.

## `fail2ban` — chống brute-force

`fail2ban` giám sát log (SSH, web server, mail server...) tìm các pattern đăng nhập thất bại lặp lại, tự động thêm rule firewall (Module 18) chặn IP nguồn trong một khoảng thời gian. Cấu trúc gồm: **filter** (regex nhận diện pattern lỗi trong log) + **jail** (áp dụng filter cho 1 dịch vụ cụ thể, định nghĩa ngưỡng số lần thất bại và thời gian ban).

> [!note] Jail `recidive` — chặn dài hạn kẻ tấn công lặp lại
> `recidive` là một jail đặc biệt giám sát chính log của `fail2ban` — IP nào bị ban nhiều lần liên tiếp (dấu hiệu bot quét tự động, không phải người dùng gõ nhầm mật khẩu) sẽ bị áp một lệnh ban **dài hạn hơn nhiều** (ngày/tuần thay vì giờ), giảm tải hiệu quả mà không cần can thiệp thủ công.

`fail2ban` không phải giải pháp hoàn chỉnh: tấn công phân tán (botnet, hàng trăm IP khác nhau, mỗi IP chỉ thử vài lần) có thể vượt qua ngưỡng ban theo IP đơn lẻ — đây là lý do cần kết hợp với xác thực bằng khóa (loại bỏ hoàn toàn brute-force mật khẩu) và giới hạn IP nguồn qua firewall.

## SSH Hardening — thứ tự ưu tiên

| Thứ tự | Biện pháp | Vì sao |
|---|---|---|
| 1 | Chỉ dùng xác thực khóa (`PasswordAuthentication no`), tắt root login (`PermitRootLogin no`) | Loại bỏ hoàn toàn khả năng brute-force mật khẩu — biện pháp hiệu quả nhất |
| 2 | Firewall giới hạn SSH chỉ từ dải IP quản trị/VPN | Giảm bề mặt tấn công triệt để, không phụ thuộc pattern matching |
| 3 | Vá lỗi tự động (`unattended-upgrades`/`dnf-automatic`) | Đóng lỗ hổng đã biết trước khi bị khai thác |
| 4 (bổ sung) | `fail2ban`, đổi cổng SSH khỏi 22 | Lớp phòng thủ bổ sung, giảm nhiễu log |

> [!warning] Đổi cổng SSH chỉ là "giảm nhiễu log", không phải biện pháp bảo mật thật sự
> Đổi cổng SSH khỏi 22 giúp log sạch hơn (ít bot quét ngẫu nhiên), nhưng kẻ tấn công có chủ đích chỉ cần quét port là tìm ra ngay trong vài giây. Không bao giờ để việc đổi cổng thay thế cho xác thực bằng khóa và firewall giới hạn IP.

Về loại khóa: **Ed25519** là lựa chọn mặc định khuyến nghị hiện nay (nhanh, an toàn, khóa ngắn hơn RSA cùng mức bảo mật); RSA-4096 chỉ nên dùng khi cần tương thích với hệ thống cũ chưa hỗ trợ Ed25519.

## FAQ

**"Defense in depth" nghĩa là gì và vì sao không có lớp nào là "đủ"?**
Defense-in-depth là chiến lược xếp chồng nhiều lớp phòng thủ độc lập (SSH key-only, firewall, MAC, fail2ban, vá lỗi, audit log) sao cho nếu một lớp bị vượt qua, các lớp còn lại vẫn ngăn được thiệt hại lan rộng. Không lớp nào hoàn hảo: firewall có thể bị cấu hình sai, khóa SSH có thể bị đánh cắp, MAC có thể có lỗ hổng zero-day — chỉ khi kết hợp nhiều lớp, xác suất toàn bộ hệ thống bị xâm nhập hoàn toàn mới giảm xuống đủ thấp để chấp nhận được trong môi trường production.

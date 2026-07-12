---
title: "02 - Theory"
module: 16
tags: [linux, sysadmin, module-16, theory, ssh]
---

# 02 — Lý thuyết: SSH Protocol, Mã hóa, SCP/SFTP/rsync

## SSH giải quyết vấn đề gì?

Telnet/rlogin (thời kỳ trước SSH) truyền mọi thứ — kể cả mật khẩu — dưới dạng **plaintext** (không mã hóa), ai chặn được gói tin trên đường truyền cũng đọc được. SSH (Secure Shell) mã hóa toàn bộ phiên làm việc bằng kết hợp **mã hóa bất đối xứng** (asymmetric/public-key cryptography) để thiết lập kết nối an toàn ban đầu, và **mã hóa đối xứng** (nhanh hơn) cho dữ liệu truyền trong suốt phiên.

## Mã hóa bất đối xứng — nền tảng của SSH key

Một cặp khóa gồm **khóa riêng** (private key, giữ bí mật tuyệt đối, không bao giờ chia sẻ) và **khóa công khai** (public key, chia sẻ tự do). Dữ liệu mã hóa bằng public key chỉ giải mã được bằng private key tương ứng (và ngược lại đối với chữ ký số). SSH dùng cơ chế này theo hai cách: (1) trao đổi khóa để thiết lập kênh mã hóa đối xứng tạm thời cho phiên, (2) xác thực người dùng qua cặp khóa cá nhân (thay cho mật khẩu).

## Host Key — xác minh danh tính SERVER

Lần đầu SSH tới một server mới, client nhận được **host key** của server và hỏi xác nhận ("Are you sure you want to continue connecting?"). Nếu đồng ý, host key được lưu vào `~/.ssh/known_hosts`. Lần sau, nếu host key server trả về **khác** với bản đã lưu, SSH sẽ **cảnh báo mạnh và từ chối kết nối mặc định** — đây là cơ chế phát hiện tấn công **man-in-the-middle** (kẻ tấn công giả mạo server), không phải lỗi vặt nên bỏ qua.

## SSH Key Type — Ed25519 vs RSA

| Loại khóa | Đặc điểm | Khuyến nghị |
|---|---|---|
| Ed25519 | Kích thước khóa nhỏ, tốc độ ký/xác minh nhanh, độ an toàn tương đương RSA 3000-bit trở lên | **Khuyến nghị mặc định** cho hầu hết trường hợp hiện nay |
| RSA (≥3072-bit) | Kích thước khóa lớn hơn, chậm hơn, nhưng tương thích hệ thống rất cũ | Chỉ dùng khi cần tương thích thiết bị/OpenSSH đời cũ (trước bản 6.5, phát hành trước 2014) |
| ECDSA/DSA | Đã lỗi thời, một số triển khai từng phát hiện lỗ hổng | Không khuyến nghị dùng mới |

## SCP vs SFTP vs rsync

| Công cụ | Giao thức nền | Đặc điểm |
|---|---|---|
| `scp` | Từ OpenSSH 9.0 (2022), dùng **SFTP protocol bên dưới theo mặc định** (giao thức SCP gốc bị deprecate do lỗ hổng bảo mật cũ) | Cú pháp đơn giản, quen thuộc, phù hợp copy nhanh 1-vài file |
| `sftp` | SFTP — giao thức truyền file đầy đủ tính năng chạy trên SSH | Hỗ trợ duyệt thư mục tương tác, resume file dở, đổi quyền — mạnh hơn `scp` |
| `rsync` | Chạy qua SSH (`-e ssh`) hoặc daemon riêng | **Đồng bộ khác biệt** (chỉ truyền phần thay đổi), mạnh nhất cho đồng bộ thư mục lớn/backup lặp lại |

> [!note] `scp` không còn là "giao thức SCP" đúng nghĩa
> Đây là điểm hay bị hiểu nhầm: lệnh `scp` vẫn tồn tại và hoạt động, nhưng từ OpenSSH 9.0 trở đi, nó thực chất dùng SFTP protocol bên dưới — "giao thức SCP" nguyên gốc (từ thập niên 1980, kế thừa `rcp`) đã bị OpenSSH chính thức deprecate vì có nhiều lỗ hổng bảo mật không thể vá triệt để.

## Port Forwarding — tận dụng kênh SSH đã mã hóa

| Loại | Cú pháp | Dùng khi nào |
|---|---|---|
| Local forwarding | `ssh -L 8080:internal-db:5432 user@jumphost` | Truy cập dịch vụ **nội bộ** (không public) thông qua một máy trung gian có SSH access |
| Remote forwarding | `ssh -R 9000:localhost:3000 user@remotehost` | Cho máy **ở xa** truy cập ngược vào dịch vụ chạy trên máy của bạn (ví dụ demo local server) |
| Dynamic forwarding (SOCKS proxy) | `ssh -D 1080 user@jumphost` | Biến kết nối SSH thành proxy SOCKS, định tuyến nhiều kết nối tùy ý qua đó |

## Ưu điểm và Nhược điểm: SCP vs SFTP vs rsync

| Tiêu chí | `scp` | `sftp` | `rsync` |
|---|---|---|---|
| Ưu điểm | Cú pháp ngắn gọn, quen thuộc | Duyệt tương tác, resume, đổi quyền | Chỉ truyền phần thay đổi — cực nhanh khi đồng bộ lặp lại |
| Nhược điểm | Ít tính năng hơn `sftp`/`rsync` | Cú pháp tương tác kém phù hợp script one-liner | Cú pháp phức tạp hơn cho người mới |
| Khi nào dùng | Copy nhanh 1-2 file | Duyệt/thao tác file từ xa tương tác | Backup định kỳ, đồng bộ thư mục lớn |

## FAQ

**Hỏi: Vì sao cảnh báo "REMOTE HOST IDENTIFICATION HAS CHANGED" cực kỳ nghiêm trọng, không nên bỏ qua bằng cách xóa `known_hosts`?**
Trả lời: Cảnh báo này nghĩa là host key server trả về **không khớp** với lần trước — có thể do server thực sự đã cài lại (lý do hợp lệ), **hoặc** đang có kẻ tấn công chèn vào giữa kết nối (man-in-the-middle) và giả mạo server. Trước khi xóa dòng cũ trong `known_hosts`, cần **xác minh qua kênh khác** (gọi điện, hỏi trực tiếp admin server) rằng server thực sự đã đổi host key vì lý do chính đáng.

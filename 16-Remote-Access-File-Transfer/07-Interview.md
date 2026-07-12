---
title: "07 - Interview Questions"
module: 16
tags: [linux, sysadmin, module-16, interview]
---

# 07 — Câu hỏi phỏng vấn

1. Giải thích vì sao SSH an toàn hơn Telnet.
2. Host key dùng để làm gì? Vì sao cảnh báo "host identification changed" nghiêm trọng?
3. Giải thích luồng xác thực bằng public key — vì sao private key không bao giờ rời khỏi máy client?
4. Ed25519 và RSA khác nhau thế nào? Khi nào vẫn cần dùng RSA?
5. Vì sao SCP protocol gốc bị deprecate? Lệnh `scp` hiện tại dùng giao thức nào bên dưới?
6. So sánh `scp`, `sftp`, `rsync`. Khi nào chọn công cụ nào?
7. Giải thích 3 loại SSH port forwarding: local, remote, dynamic.
8. Vì sao SSH từ chối dùng một public key nếu quyền file `authorized_keys` quá lỏng lẻo (ví dụ 777)?
9. Trước khi restart `sshd`, bước nào bắt buộc phải làm? Vì sao?
10. `ServerAliveInterval` dùng để giải quyết vấn đề gì?

## Đáp án gợi ý (tự chấm)

1. Telnet truyền mọi thứ (kể cả mật khẩu) dạng plaintext, dễ bị chặn đọc trên đường truyền. SSH mã hóa toàn bộ phiên bằng kết hợp mã hóa bất đối xứng (thiết lập kết nối) và đối xứng (dữ liệu trong phiên), không có dữ liệu nhạy cảm nào truyền dạng rõ.
2. Host key xác minh danh tính server, giúp client biết đang kết nối đúng server mong muốn chứ không phải bị chuyển hướng. Cảnh báo "đã thay đổi" nghiêm trọng vì có thể là dấu hiệu tấn công man-in-the-middle (kẻ tấn công giả mạo server) — cần xác minh qua kênh khác trước khi chấp nhận host key mới.
3. Server gửi một chuỗi ngẫu nhiên (challenge), client dùng private key ký chuỗi đó, server dùng public key đã lưu để xác minh chữ ký. Private key không cần gửi đi vì chỉ cần chứng minh "tôi sở hữu private key tương ứng" thông qua chữ ký, không cần tiết lộ chính khóa đó.
4. Ed25519 khóa nhỏ hơn, nhanh hơn, an toàn tương đương RSA khóa lớn — khuyến nghị mặc định hiện nay. RSA (≥3072-bit) vẫn cần khi kết nối hệ thống rất cũ (OpenSSH trước bản 6.5, trước 2014) không hỗ trợ Ed25519.
5. Giao thức SCP gốc (kế thừa từ `rcp` thập niên 1980) có nhiều lỗ hổng bảo mật không thể vá triệt để. OpenSSH deprecate nó từ bản 9.0 (2022); lệnh `scp` hiện tại vẫn tồn tại nhưng dùng giao thức SFTP bên dưới theo mặc định.
6. `scp`: copy nhanh 1-vài file, cú pháp đơn giản. `sftp`: duyệt/thao tác file tương tác, hỗ trợ resume. `rsync`: đồng bộ khác biệt (chỉ truyền phần thay đổi), tối ưu nhất cho backup/đồng bộ thư mục lớn lặp lại.
7. Local (`-L`): truy cập dịch vụ nội bộ qua máy trung gian có SSH access. Remote (`-R`): cho máy ở xa truy cập ngược vào dịch vụ trên máy mình. Dynamic (`-D`): biến kết nối SSH thành SOCKS proxy cho nhiều kết nối tùy ý.
8. Đây là cơ chế bảo mật có chủ đích của SSH daemon — quyền quá lỏng lẻo (ví dụ ai cũng ghi được) có thể cho phép user khác chèn thêm public key của họ vào, chiếm quyền truy cập; SSH từ chối dùng key nếu phát hiện quyền không đủ chặt để đảm bảo an toàn.
9. `sudo sshd -t` để kiểm tra cú pháp cấu hình trước khi restart — nếu cấu hình sai mà restart luôn, dịch vụ SSH có thể không khởi động lại được, khóa mình ra khỏi server (đặc biệt nguy hiểm nếu chỉ truy cập được qua SSH, không có console vật lý).
10. Giải quyết vấn đề kết nối bị timeout/cắt ngang bởi thiết bị trung gian (NAT, firewall) coi phiên idle quá lâu là "đã chết" — client tự động gửi gói keep-alive định kỳ để giữ kết nối sống.

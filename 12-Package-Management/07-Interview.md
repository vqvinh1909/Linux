---
title: "07 - Interview Questions"
module: 12
tags: [linux, sysadmin, module-12, interview]
---

# 07 — Câu hỏi phỏng vấn

1. Phân biệt package manager cấp thấp (`dpkg`/`rpm`) và cấp cao (`apt`/`dnf`).
2. Vì sao cần chạy `apt update` trước khi `apt install`?
3. `apt upgrade` và `apt full-upgrade` khác nhau ở điểm nào?
4. Giải thích vai trò của GPG signing trong package management. Điều gì xảy ra nếu tắt kiểm tra này?
5. Repository lưu trữ những gì? Vì sao tách riêng metadata index và package file thật?
6. Gặp lỗi "dependency conflict" khi cài package, bạn chẩn đoán và xử lý theo thứ tự nào?
7. `dpkg -i` báo thiếu dependency, lệnh nào giúp tự động sửa?
8. Vì sao không nên dùng `--force`/`[trusted=yes]` trên repository sản xuất kết nối Internet?
9. Package bị "hold"/"versionlock" nghĩa là gì? Nêu một tình huống thực tế nên chủ động hold một package.
10. Nêu một tình huống doanh nghiệp cần dựng repository nội bộ thay vì dùng repository công khai trực tiếp.

## Đáp án gợi ý (tự chấm)

1. Cấp thấp (`dpkg`/`rpm`) chỉ cài/gỡ trực tiếp một file package đã có sẵn, không tự tải hay giải quyết dependency. Cấp cao (`apt`/`dnf`) tải package từ repository, tự động giải quyết dependency, rồi gọi cấp thấp bên dưới để thực thi cài đặt thật.
2. Vì `apt update` đồng bộ lại metadata index (danh sách phiên bản mới nhất) từ repository; nếu không chạy trước, `apt install` có thể dựa vào cache đã lỗi thời và cài nhầm phiên bản cũ hoặc báo không tìm thấy package mới publish.
3. `apt upgrade` chỉ nâng cấp package hiện có, không cài/gỡ thêm package khác — nếu nâng cấp đòi hỏi thay đổi đó, package sẽ bị giữ nguyên. `apt full-upgrade` cho phép cài thêm/gỡ bớt để hoàn tất nâng cấp.
4. GPG signing xác minh package không bị giả mạo/chỉnh sửa trên đường truyền, đảm bảo đúng nguồn gốc từ nhà phát triển/distro tin cậy. Tắt kiểm tra này mở đường cho package độc hại được cài mà không có cảnh báo.
5. Repository lưu metadata index (thông tin phiên bản/dependency, nhẹ, tải nhanh) và package file thật (nặng hơn). Tách riêng để `update` (chỉ đồng bộ metadata) nhanh hơn nhiều so với việc phải tải lại toàn bộ package mỗi lần kiểm tra phiên bản mới.
6. Kiểm tra `apt-cache policy`/`dnf list` để xem phiên bản đang xung đột, thử `apt install -f` để công cụ tự đề xuất hướng giải quyết, xác định xem có phải do trộn nhiều repository không tương thích (PPA bên thứ ba) rồi cân nhắc gỡ bỏ nguồn xung đột thay vì ép cài bằng `--force`.
7. `sudo apt install -f` (fix-broken) — apt sẽ tự động tải và cài các dependency còn thiếu cho package vừa cài bằng `dpkg -i`.
8. Vì các cờ này vô hiệu hóa hoàn toàn cơ chế xác minh chữ ký GPG, khiến hệ thống chấp nhận cài bất kỳ package nào không qua xác minh nguồn gốc — rủi ro cài phải package độc hại nếu repository bị xâm nhập hoặc bị giả mạo (man-in-the-middle).
9. Package bị đánh dấu giữ nguyên phiên bản, không tự động nâng cấp dù có bản mới. Tình huống thực tế: giữ nguyên phiên bản kernel đang chạy ổn định vì bản kernel mới có thể không tương thích với driver phần cứng đặc thù của server.
10. Môi trường air-gapped/hạn chế truy cập Internet trực tiếp (ngân hàng, chính phủ, hạ tầng an ninh cao); hoặc để kiểm soát chặt phiên bản package được phép cài trong toàn tổ chức, tránh mỗi server tự do lấy bản mới nhất từ Internet gây thiếu nhất quán.

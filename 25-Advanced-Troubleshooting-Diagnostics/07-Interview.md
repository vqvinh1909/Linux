---
title: "07 - Interview Questions"
module: 25
tags: [linux, sysadmin, module-25, interview]
---

# 07 — Câu hỏi phỏng vấn

1. `strace` và `ltrace` khác nhau như thế nào?
2. `strace` hoạt động dựa trên cơ chế nào của kernel?
3. Giải thích ý nghĩa flag `-T`, `-e trace=network`, `-f` trong `strace`.
4. Phân biệt `ECONNREFUSED` và `ETIMEDOUT`. Mỗi loại hướng điều tra về đâu?
5. `tcpdump` khác `strace` ở điểm nào về góc nhìn chẩn đoán?
6. Trình bày quy trình kết hợp `ss`, `strace`, `tcpdump` để chẩn đoán lỗi kết nối giữa 2 server.
7. Vì sao "restart service" không được coi là hoàn thành Root Cause Analysis?
8. Trình bày các bước của quy trình RCA có hệ thống.
9. Trong firewall, `REJECT` và `DROP` khác nhau như thế nào? Liên hệ với `ECONNREFUSED`/`ETIMEDOUT`.
10. Nếu `strace` báo `connect()` thành công (trả về 0) nhưng `tcpdump` trên server đích không thấy gói SYN nào, bạn kết luận gì?

## Đáp án gợi ý (tự chấm)

1. `strace` theo dõi system call (tương tác với kernel: mở file, kết nối mạng, tạo tiến trình). `ltrace` theo dõi library call (gọi hàm thư viện như `malloc`, `strcpy`) — thường dùng để debug logic bên trong chương trình.
2. Cơ chế `ptrace` của kernel — `strace` chèn vào giữa tiến trình và kernel, ghi lại mọi system call cùng tham số/kết quả mà không sửa đổi hành vi chương trình.
3. `-T`: đo thời gian mỗi system call mất để hoàn tất (phát hiện syscall bị treo lâu). `-e trace=network`: chỉ lọc syscall liên quan mạng, giảm nhiễu. `-f`: theo dõi cả các tiến trình con được fork ra.
4. `ECONNREFUSED`: gói tin đã đến đích nhưng nhận RST ngay lập tức — vấn đề ở service đích (chưa chạy/sai cổng), mạng bình thường. `ETIMEDOUT`: không nhận phản hồi gì trong thời gian chờ — vấn đề ở routing/firewall giữa 2 điểm, không phải service đích.
5. `strace` xem góc nhìn từ **tiến trình** (nó nghĩ nó đang làm gì, kết quả syscall trả về gì). `tcpdump` xem góc nhìn **khách quan trên dây mạng** (gói tin có thực sự đi ra/vào hay không). Kết hợp cả hai loại bỏ được sự mơ hồ giữa "ứng dụng nghĩ nó đã gửi" và "gói tin thực sự đến nơi".
6. `ss -tlnp` trên server đích xác nhận service có đang lắng nghe đúng cổng không. `strace -e trace=network` trên server nguồn xác nhận ứng dụng có gọi `connect()` đúng địa chỉ/cổng và kết quả syscall là gì. `tcpdump` trên server đích (trong lúc server nguồn thử kết nối) xác nhận gói tin có thực sự đến nơi hay bị chặn giữa đường.
7. Vì restart chỉ xử lý triệu chứng tạm thời, không tìm hiểu vì sao service rơi vào trạng thái lỗi — nếu không xác định và sửa nguyên nhân gốc, sự cố gần như chắc chắn tái diễn.
8. Thu thập triệu chứng → tái hiện sự cố (nếu có thể) → thu hẹp phạm vi bằng công cụ phù hợp → xác định nguyên nhân gốc → khắc phục và xác minh → ghi lại (postmortem).
9. `REJECT` gửi phản hồi từ chối (RST/ICMP unreachable) ngay lập tức — client nhận `ECONNREFUSED` nhanh. `DROP` âm thầm bỏ gói tin, không phản hồi gì — client phải chờ hết timeout mới nhận `ETIMEDOUT`. Đây là cách suy luận ngược: quan sát loại lỗi client nhận được có thể đoán được cấu hình firewall đang dùng `REJECT` hay `DROP`.
10. Kết luận vấn đề nằm ở tầng mạng giữa 2 máy (firewall chặn âm thầm, routing sai, hoặc NAT lỗi) — vì `connect()` trả về thành công có thể là do hệ điều hành nguồn xử lý (ví dụ kết nối không đồng bộ đang chờ), nhưng nếu tcpdump ở đích không thấy gói tin, gói tin chắc chắn đã bị chặn hoặc định tuyến sai ở đâu đó trên đường đi.

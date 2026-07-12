---
title: "07 - Interview Questions"
module: 24
tags: [linux, sysadmin, module-24, interview]
---

# 07 — Câu hỏi phỏng vấn

1. Load average là gì? Nó có phải là % sử dụng CPU không?
2. Trên máy 4 core, load average = 8.0 nghĩa là gì? Nguyên nhân có thể là gì?
3. Vì sao `free -h` cột "free" thấp không có nghĩa là hệ thống sắp hết RAM?
4. Giải thích ý nghĩa cột `wa` trong `vmstat`. Nó giúp phân biệt điều gì?
5. `%util` và `await` trong `iostat -x` khác nhau như thế nào?
6. Vì sao cần `sar` khi đã có `top`/`vmstat`?
7. `lsof +D /mount_point` dùng để làm gì? Cho một tình huống thực tế cần dùng.
8. Trình bày quy trình chẩn đoán hiệu năng có hệ thống khi nhận báo cáo "server chậm".
9. Vì sao không nên cộng dồn `RES` của `top` cho mọi tiến trình để tính tổng RAM đang dùng?
10. Cột `st` (steal) trong `vmstat` có ý nghĩa gì? Trong ngữ cảnh nào nó quan trọng?

## Đáp án gợi ý (tự chấm)

1. Load average là số tiến trình trung bình đang chạy hoặc chờ CPU/I/O trong 1/5/15 phút gần nhất — không phải phần trăm sử dụng CPU.
2. Trên máy 4 core, load average 8.0 nghĩa là quá tải gấp đôi khả năng xử lý. Nguyên nhân có thể là CPU-bound (nhiều tiến trình tính toán) hoặc I/O-bound (nhiều tiến trình chờ đĩa) — cần kiểm tra thêm `wa` để phân biệt.
3. Vì phần lớn "used" hiển thị trong `buff/cache` là page cache — kernel dùng RAM trống để cache dữ liệu đĩa, tự động giải phóng ngay khi ứng dụng cần. Cột `available` mới phản ánh đúng RAM còn thực sự dùng được.
4. `wa` (iowait) là % thời gian CPU chờ I/O hoàn tất. Kết hợp với `id` (CPU idle) cao đồng thời, nó cho biết hệ thống đang nghẽn ở Disk I/O chứ không phải thiếu CPU.
5. `%util` là % thời gian thiết bị bận xử lý I/O (gần 100% liên tục = disk là điểm nghẽn). `await` là thời gian trung bình một I/O request phải chờ để được xử lý (bao gồm thời gian trong queue) — cao bất thường cho thấy disk chậm hoặc quá tải dù `%util` chưa chắc đã 100%.
6. Vì `top`/`vmstat` chỉ cho thấy trạng thái hiện tại; `sar` (gói `sysstat`) thu thập và lưu số liệu định kỳ, cho phép điều tra sự cố đã xảy ra trong quá khứ (ví dụ lúc 3 giờ sáng) mà không ai trực tiếp quan sát lúc đó.
7. Liệt kê mọi tiến trình đang mở file bên trong một thư mục — dùng khi `umount` báo "device busy" để xác định chính xác tiến trình nào đang giữ, thay vì đoán mò hoặc force umount.
8. Bắt đầu tổng quan (`uptime`, `vmstat`) → nếu `wa` cao, đào sâu Disk I/O (`iostat`, `iotop`); nếu `si`/`so` khác 0, đào sâu RAM (`free`, `ps --sort=-%mem`); nếu `us`/`sy` cao, đào sâu CPU (`top`/`htop`); nếu mọi thứ local bình thường, chuyển sang kiểm tra Network.
9. Vì `RES` bao gồm cả shared library dùng chung giữa nhiều tiến trình (như `libc`) — cộng dồn `RES` của mọi tiến trình sẽ tính trùng phần shared nhiều lần, cho tổng số lớn hơn RAM thực tế đang dùng.
10. `st` là % CPU bị hypervisor "đánh cắp" khỏi VM để phục vụ VM khác trên cùng host vật lý — chỉ có ý nghĩa trên máy ảo. `st` cao dai dẳng là dấu hiệu tranh chấp tài nguyên CPU với các VM khác (noisy neighbor), không phải lỗi của workload bên trong VM.

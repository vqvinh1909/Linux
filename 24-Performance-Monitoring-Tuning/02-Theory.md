---
title: "02 - Theory"
module: 24
tags: [linux, sysadmin, module-24, theory]
---

# 02 — Lý thuyết

## Load Average — chỉ số hay bị hiểu sai nhất

`load average` (hiển thị bởi `uptime`, `top`) là số tiến trình trung bình đang **chạy hoặc chờ** CPU/I/O trong 1, 5, 15 phút gần nhất — **không phải** phần trăm sử dụng CPU. Trên hệ thống 4 core, load average = 4 nghĩa là CPU đang bận tối đa (không dư thừa, cũng không quá tải); load average = 8 nghĩa là quá tải gấp đôi khả năng xử lý.

> [!warning] Load average cao không nhất định là CPU-bound
> Tiến trình đang **chờ I/O** (đọc/ghi đĩa) cũng được tính vào load average (trạng thái `D` — uninterruptible sleep, xem lại Module 11). Load average cao kèm CPU idle cao là dấu hiệu điển hình của nghẽn I/O, không phải nghẽn CPU — đây là lý do phải kết hợp nhiều công cụ, không chỉ nhìn 1 con số.

## Đọc hiểu `vmstat`

```
procs -----------memory---------- ---swap-- -----io---- -system-- ------cpu-----
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
```

| Cột | Ý nghĩa |
|---|---|
| `r` | Số tiến trình đang chờ CPU (running/runnable) — cao liên tục = CPU-bound |
| `b` | Số tiến trình đang bị block (chờ I/O) — cao = I/O-bound |
| `si`/`so` | swap-in/swap-out (KB/s) — khác 0 liên tục = thiếu RAM (Module 21) |
| `us`/`sy` | % CPU dùng cho user process / kernel (system) |
| `id` | % CPU rảnh |
| `wa` | % CPU chờ I/O hoàn tất (iowait) — cao = disk là điểm nghẽn |
| `st` | % CPU bị "steal" bởi hypervisor (chỉ có ý nghĩa trên VM) — cao = tranh chấp tài nguyên với VM khác trên cùng host vật lý |

## `free -h` — Buffer/Cache không phải là "RAM đang thiếu"

```
              total        used        free      shared  buff/cache   available
Mem:           16Gi        4Gi         2Gi        200Mi       10Gi        11Gi
```

`buff/cache` là RAM được kernel dùng để cache dữ liệu đĩa (page cache) — đây **không phải RAM bị chiếm dụng lãng phí**, kernel sẽ tự động giải phóng ngay khi ứng dụng cần. Chỉ số quan trọng để đánh giá "RAM còn thực sự bao nhiêu" là cột `available`, không phải `free`.

> [!note] Sai lầm phổ biến của người mới
> Thấy `free` chỉ còn 2GB trong khi `buff/cache` chiếm 10GB rồi hoảng loạn tưởng hệ thống sắp hết RAM — thực tế `available` (11GB) mới là con số phản ánh đúng khả năng cấp phát cho ứng dụng mới.

## `iostat` — chẩn đoán chi tiết Disk I/O

| Cột | Ý nghĩa |
|---|---|
| `%util` | % thời gian thiết bị bận xử lý I/O — gần 100% liên tục = disk là điểm nghẽn |
| `await` | Thời gian trung bình (ms) một I/O request chờ được xử lý (bao gồm cả thời gian trong queue) — cao bất thường = disk chậm hoặc quá tải |
| `r/s`, `w/s` | Số request đọc/ghi mỗi giây |

## `sar` — dữ liệu lịch sử cho điều tra sự cố đã qua

Khác với `top`/`vmstat` chỉ cho thấy trạng thái **hiện tại**, `sar` (gói `sysstat`) thu thập và lưu lại số liệu định kỳ (mặc định mỗi 10 phút qua cron), cho phép xem lại "lúc 3 giờ sáng hôm qua CPU/disk như thế nào" — thiết yếu khi điều tra sự cố xảy ra ngoài giờ làm việc mà không ai trực tiếp quan sát.

## `lsof` — ai đang mở file/socket nào

`lsof` (list open files) liệt kê mọi file, socket mạng, pipe đang được tiến trình nào mở — hữu ích khi cần xác định tiến trình nào đang giữ một file (không unmount được), hoặc tiến trình nào đang lắng nghe một port cụ thể.

## Quy trình chẩn đoán hiệu năng có hệ thống

1. **Tổng quan nhanh**: `uptime` (load average), `vmstat 1 5` (tổng quan CPU/memory/io/swap trong vài giây).
2. **Nếu `wa` cao** → nghi ngờ Disk I/O → đào sâu bằng `iostat -x 1` (tìm thiết bị `%util` cao) → `iotop` (tìm tiến trình cụ thể gây I/O).
3. **Nếu `si`/`so` khác 0** → nghi ngờ thiếu RAM → `free -h` (xem `available`) → `ps aux --sort=-%mem` (tìm tiến trình ngốn RAM).
4. **Nếu `us`/`sy` cao, `wa`/`si`/`so` bình thường** → nghi ngờ CPU-bound → `top`/`htop` (tìm tiến trình cụ thể chiếm CPU).
5. **Nếu mọi chỉ số local bình thường nhưng ứng dụng vẫn chậm** → nghi ngờ Network → chuyển sang công cụ mạng (`ss`, `iftop` — ngoài phạm vi module này, xem lại Module 15).

## FAQ

**Vì sao `top` mặc định gây hiểu nhầm về việc dùng RAM của một tiến trình?**
`top` hiển thị `RES` (Resident Set Size) — bộ nhớ vật lý tiến trình đang dùng, nhưng bao gồm cả **shared library** dùng chung với nhiều tiến trình khác (ví dụ `libc`). Cộng dồn `RES` của mọi tiến trình sẽ tính trùng phần shared, cho tổng số lớn hơn RAM thực tế đang dùng — đây là lý do nên dùng `available` trong `free -h` để đánh giá tổng thể, không cộng dồn `RES` của từng tiến trình.

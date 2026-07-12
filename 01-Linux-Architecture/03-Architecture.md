---
title: "03 - Architecture"
module: 01
tags: [linux, sysadmin, module-01, architecture, procfs, sysfs]
---

# 03 — Khái niệm, Kiến trúc, Thành phần: /proc và /sys

## Khái niệm

`/proc` và `/sys` không phải thư mục chứa file thật trên đĩa — chúng là **virtual filesystem** (filesystem ảo): nội dung được kernel **sinh ra động (dynamically generated) tại thời điểm đọc**, chỉ tồn tại trong bộ nhớ, phản ánh trạng thái sống của kernel và phần cứng tại đúng thời điểm bạn truy vấn. Đây là ví dụ thực tế rõ nhất của triết lý "everything is a file" đã học ở Module 00: thay vì cần một công cụ chuyên biệt để hỏi kernel "CPU này có bao nhiêu core?", bạn chỉ cần `cat` một file.

## Kiến trúc: Thành phần trong kernel cho phép điều này hoạt động

```
User Space
----------

                cat /proc/cpuinfo
                        |
                syscall open/read
                        v

================================================
Kernel Space
------------

       +---------------------------------+
       | VFS - Virtual File System layer |
       +---------------------------------+
                        |
   nhan dien duong dan thuoc procfs hay sysfs
                        |
           +------------+------------+
           |                         |
           v                         v
+--------------------+    +--------------------+
|   procfs driver    |    |    sysfs driver    |
|(du lieu tien trinh)|    | (du lieu thiet bi) |
+--------------------+    +--------------------+
           |                         |
           +------------+------------+
                        |
                        v
      +----------------------------------+
      |  Cau truc du lieu noi bo kernel  |
      | (process table, device tree...)  |
      +----------------------------------+
                        |
           du lieu format thanh text,
              tra nguoc len qua VFS
                        |
                        v
          (ve lai cat trong User Space,
                qua syscall read)
```

**Virtual File System (VFS)** là lớp trừu tượng trong kernel cho phép nhiều loại filesystem khác nhau (ext4, XFS, procfs, sysfs...) đều được truy cập qua cùng một bộ system call chuẩn (`open`, `read`, `write`, `close`) — chương trình ứng dụng không cần biết đang đọc file thật trên đĩa hay dữ liệu ảo từ kernel, vì VFS che giấu sự khác biệt này. Đây là lý do `cat` (một lệnh không hề "biết" gì về kernel) vẫn đọc được `/proc/cpuinfo` bình thường như đọc file văn bản.

## Thành phần

### procfs (`/proc`)

| Đường dẫn | Nội dung |
|---|---|
| `/proc/cpuinfo` | Thông tin chi tiết từng CPU core |
| `/proc/meminfo` | Thống kê bộ nhớ RAM/swap hiện tại |
| `/proc/version` | Version kernel, trình biên dịch dùng để build kernel |
| `/proc/[PID]/` | Một thư mục riêng cho **mỗi tiến trình đang chạy**, chứa trạng thái, bộ nhớ, file descriptor đang mở của tiến trình đó |
| `/proc/sys/` | Các tham số kernel có thể **đọc và ghi được** — đây chính là nơi lệnh `sysctl` (học ở [[04-Commands]]) thao tác vào |

### sysfs (`/sys`)

`/sys` được giới thiệu từ nhánh kernel 2.6 (đầu những năm 2000) với mục đích cụ thể hơn `/proc`: xuất ra **mô hình thiết bị (device model)** của kernel một cách có cấu trúc — thiết bị nào thuộc bus nào, dùng driver nào, thuộc class nào (network, block, tty...). Đây là nguồn dữ liệu chính mà **udev** (hệ thống quản lý thiết bị động của Linux) dùng để tự động tạo file thiết bị trong `/dev` khi bạn cắm một ổ USB mới, ví dụ.

| Đường dẫn | Nội dung |
|---|---|
| `/sys/class/net/` | Danh sách network interface trên hệ thống |
| `/sys/block/` | Danh sách thiết bị lưu trữ dạng block |
| `/sys/devices/` | Cây thiết bị vật lý đầy đủ theo cấu trúc bus |
| `/sys/module/` | Danh sách kernel module đang nạp và tham số của chúng |

> [!note] Phân biệt /proc và /sys — câu hỏi phỏng vấn rất hay gặp
> `/proc` ra đời trước (từ những Unix/Linux đời đầu), ban đầu tập trung vào thông tin **tiến trình** (đúng như tên gọi — "process information"), sau này mở rộng thêm nhiều thông tin kernel khác một cách không hoàn toàn nhất quán. `/sys` ra đời sau (kernel 2.6), được thiết kế có chủ đích ngay từ đầu để biểu diễn **mô hình thiết bị** một cách nhất quán, có cấu trúc rõ ràng hơn. Xu hướng thiết kế kernel hiện đại là đưa thông tin thiết bị mới vào `/sys` thay vì tiếp tục mở rộng `/proc`.

## Workflow: điều gì xảy ra khi một tiến trình được tạo (liên hệ /proc)

```
   Shell              Kernel          Process Table         /proc
   (bash)                             (noi bo kernel)      (procfs)
     |                   |                   |                 |
     |-- syscall ------->|                   |                 |
     |   fork()+execve() |                   |                 |
     |                   |-- tao entry ----->|                 |
     |                   |   moi: PID, PPID, |                 |
     |                   |   trang thai,     |                 |
     |                   |   vung nho        |                 |
     |                   |                   |                 |
     |                   |-- procfs driver tu dong "thay" ----->|
     |                   |   entry moi trong Process Table      |
     |                   |                                      |
     |                   |   [Ghi chu: khong co hanh dong ghi   |
     |                   |    file thu cong nao - thu muc       |
     |                   |    /proc/[PID]/ xuat hien ngay lap   |
     |                   |    tuc vi procfs luon phan anh truc  |
     |                   |    tiep Process Table hien tai]      |
```

## Internal Working: vì sao đọc /proc không "tốn" dung lượng đĩa

Đây là điểm hay bị hiểu nhầm nhất: nhiều người mới học nghĩ `/proc` là thư mục thật, và lo lắng nó "chiếm dung lượng ổ đĩa". Thực tế:

1. Khi bạn chạy `cat /proc/cpuinfo`, lệnh `cat` gọi syscall `open()` rồi `read()` như đọc bất kỳ file nào.
2. VFS nhận diện đường dẫn `/proc/...` thuộc procfs (không phải ext4/XFS thật), nên **không** đi tìm block dữ liệu trên đĩa.
3. Thay vào đó, VFS gọi vào một hàm callback (**read handler**) do driver procfs đăng ký sẵn cho file đó.
4. Hàm callback này **đọc trực tiếp cấu trúc dữ liệu đang có sẵn trong bộ nhớ kernel** (ví dụ thông tin CPU mà kernel đã dò ra lúc boot) và **format nó thành text ngay tại thời điểm đó**.
5. Kết quả trả về `cat` không hề được lưu ở đâu cả trước hay sau khi đọc — nếu bạn đọc lại `/proc/meminfo` một giây sau, con số sẽ khác vì nó phản ánh trạng thái RAM *tại đúng thời điểm đọc*, không phải một bản ghi tĩnh.

Hệ quả thực tế quan trọng: kích thước hiển thị bởi `ls -l /proc/cpuinfo` (thường là `0` byte) không phản ánh dung lượng nội dung thật — vì nội dung chưa tồn tại cho tới khi bạn thực sự đọc nó.

## Best Practices

- Khi cần thông tin hệ thống trong script tự động hóa, ưu tiên đọc `/proc` và `/sys` trực tiếp thay vì parse output của lệnh có định dạng dành cho con người (như `top`), vì `/proc`/`/sys` có cấu trúc ổn định hơn để script xử lý.
- Không bao giờ ghi tùy tiện vào `/proc/sys/` (qua `sysctl` hoặc ghi file trực tiếp) trên hệ thống production mà không hiểu rõ tác động — nhiều tham số ảnh hưởng toàn hệ thống ngay lập tức, không cần khởi động lại.

## Security Notes

- `/proc/[PID]/` của một tiến trình có thể tiết lộ thông tin nhạy cảm (biến môi trường qua `/proc/[PID]/environ`, command line qua `/proc/[PID]/cmdline` — có thể vô tình lộ mật khẩu nếu truyền qua tham số dòng lệnh thay vì biến môi trường hoặc file cấu hình). Đây là lý do best practice bảo mật khuyến nghị: **không bao giờ truyền secret/mật khẩu trực tiếp qua tham số dòng lệnh** của một tiến trình chạy lâu dài, vì bất kỳ user nào có quyền đọc `/proc/[PID]/cmdline` của tiến trình đó (tùy cấu hình quyền) đều có thể nhìn thấy.
- Một số tham số trong `/proc/sys/` (qua `sysctl`) trực tiếp ảnh hưởng bảo mật hệ thống, ví dụ `net.ipv4.ip_forward` (bật/tắt khả năng route gói tin giữa các interface — ảnh hưởng tới việc máy có vô tình trở thành router hay không).

## Performance Notes

- Đọc `/proc`/`/sys` gần như không tốn chi phí I/O đĩa (vì không có đĩa thật liên quan), nhưng vẫn tốn CPU cho việc kernel format dữ liệu thành text — nếu một script đọc `/proc/[PID]/status` của hàng nghìn tiến trình liên tục với tần suất rất cao (ví dụ mỗi mili-giây), chi phí CPU cộng dồn có thể đáng kể. Đây là lý do các công cụ giám sát chuyên nghiệp (học ở Module 24) thường đọc theo chu kỳ hợp lý (vài giây) thay vì liên tục.

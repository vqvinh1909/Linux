---
title: "02 - Theory"
module: 25
tags: [linux, sysadmin, module-25, theory]
---

# 02 — Lý thuyết

## System Call — ranh giới giữa chương trình và kernel

Mọi thao tác một chương trình cần kernel thực hiện thay (đọc/ghi file, mở kết nối mạng, cấp phát bộ nhớ, tạo tiến trình con) đều đi qua **system call** — giao diện chuẩn giữa không gian người dùng (user space) và kernel. `strace` hoạt động bằng cách "chèn" vào giữa tiến trình và kernel (qua cơ chế `ptrace`), ghi lại mọi system call cùng tham số và giá trị trả về.

## `strace` vs `ltrace`

| Công cụ | Theo dõi cái gì | Ví dụ |
|---|---|---|
| `strace` | System call (tương tác với kernel) | `open()`, `read()`, `connect()`, `fork()` |
| `ltrace` | Library call (gọi hàm thư viện, thường là libc) | `malloc()`, `strcpy()`, `printf()` |

`strace` hữu ích hơn khi chẩn đoán vấn đề liên quan file, mạng, tiến trình (vấn đề tương tác hệ điều hành). `ltrace` hữu ích hơn khi nghi ngờ vấn đề bên trong logic chương trình (ít dùng trong công việc sysadmin thuần túy, thường dành cho debug ứng dụng).

## Đọc hiểu output `strace`

```
open("/etc/myapp/config.yaml", O_RDONLY) = -1 ENOENT (No such file or directory)
```

Mỗi dòng gồm: tên system call, tham số truyền vào, giá trị trả về (`= ...`), và nếu lỗi thì kèm mã lỗi (`errno`) cùng mô tả — dòng trên cho biết chương trình cố mở file cấu hình nhưng **file không tồn tại**, nguyên nhân gốc rất có thể là đường dẫn cấu hình sai hoặc file bị xóa nhầm, chứ không phải lỗi logic phức tạp gì.

## `strace -T` — đo thời gian mỗi system call

```
connect(3, {sa_family=AF_INET, sin_port=htons(5432), ...}, 16) = -1 ETIMEDOUT (Connection timed out) <30.002134>
```

Số trong `<>` ở cuối là thời gian (giây) system call đó mất để hoàn tất. Một `connect()` mất hơn 30 giây rồi báo `ETIMEDOUT` là dấu hiệu rõ ràng của vấn đề routing/firewall (gói tin SYN không bao giờ nhận được phản hồi), khác hẳn với `ECONNREFUSED` (nhận phản hồi RST ngay lập tức — cổng đích không có gì lắng nghe).

## `strace -e trace=network` — lọc nhiễu

Mặc định `strace` in ra **mọi** system call, dễ gây ngợp thông tin. Flag `-e trace=network` chỉ hiển thị các system call liên quan mạng (`socket`, `connect`, `bind`, `send`, `recv`...) — thiết yếu khi chẩn đoán vấn đề kết nối mà không muốn lọc qua hàng nghìn dòng `read`/`write` không liên quan.

## `tcpdump` — nhìn thấy thực tế trên dây

Khác với `strace` (góc nhìn từ tiến trình), `tcpdump` bắt gói tin trực tiếp ở tầng network interface — cho biết **thực sự** có gói tin đi ra/vào hay không, bất kể ứng dụng "nghĩ" gì. Đây là cách phân biệt dứt khoát giữa lỗi ứng dụng (gói tin gửi đúng nhưng ứng dụng xử lý sai) và lỗi hạ tầng mạng (gói tin không bao giờ đến nơi — do firewall, routing, hoặc NIC).

## Bộ ba chẩn đoán mạng đầy đủ

| Công cụ | Trả lời câu hỏi |
|---|---|
| `ss -tlnp` | Tiến trình nào đang **lắng nghe** ở cổng nào trên máy này? |
| `strace -e trace=network` | Ứng dụng đang **cố** làm gì (connect, bind, gửi/nhận) và kết quả syscall là gì? |
| `tcpdump` | Gói tin **thực sự** có đi ra/vào hay không, nội dung header là gì? |

Kết hợp cả ba loại bỏ hoàn toàn việc đoán mò: nếu `ss` xác nhận service đang lắng nghe đúng cổng, `strace` xác nhận client gọi `connect()` đúng địa chỉ/cổng, nhưng `tcpdump` không thấy gói SYN nào đến — kết luận chắc chắn vấn đề nằm ở tầng mạng (firewall, routing), không phải ứng dụng.

## Root Cause Analysis (RCA) — quy trình có hệ thống

1. **Thu thập triệu chứng**: chính xác điều gì xảy ra, khi nào, tần suất, có tái hiện được không.
2. **Tái hiện sự cố** (nếu có thể) trong môi trường kiểm soát được.
3. **Thu hẹp phạm vi**: dùng công cụ phù hợp (Module 24 cho tài nguyên, Module 25 cho chi tiết system call/network) để loại trừ dần các khả năng.
4. **Xác định nguyên nhân gốc** — không dừng lại ở triệu chứng bề mặt (ví dụ "restart service là hết lỗi" không phải là root cause).
5. **Khắc phục và xác minh** — sửa đúng nguyên nhân gốc, xác nhận sự cố không tái diễn.
6. **Ghi lại (postmortem)** — tài liệu hóa để tránh lặp lại và làm tài liệu tham khảo cho lần sau.

> [!warning] "Restart để hết lỗi" không phải là Root Cause Analysis
> Restart chỉ xử lý triệu chứng tạm thời — nếu không tìm ra vì sao service lại rơi vào trạng thái lỗi, sự cố gần như chắc chắn sẽ tái diễn. RCA đòi hỏi kiên nhẫn đào đến nguyên nhân thực sự, dù mất thời gian hơn xử lý tức thời.

## FAQ

**Vì sao `ECONNREFUSED` và `ETIMEDOUT` đòi hỏi hướng xử lý hoàn toàn khác nhau?**
`ECONNREFUSED` nghĩa là gói tin **đã đến** đích nhưng không có gì lắng nghe ở cổng đó (nhận phản hồi RST ngay) — vấn đề nằm ở việc service đích chưa chạy hoặc lắng nghe sai cổng, mạng không có vấn đề. `ETIMEDOUT` nghĩa là gói tin **không nhận được phản hồi gì** trong thời gian chờ — vấn đề thường nằm ở routing hoặc firewall chặn gói tin, không phải do service đích.

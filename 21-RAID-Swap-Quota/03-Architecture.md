---
title: "03 - Architecture"
module: 21
tags: [linux, sysadmin, module-21, architecture, diagram]
---

# 03 — Kiến trúc & Sơ đồ

## Sơ đồ 1: RAID 5 — Striping + Parity phân tán (4 ổ đĩa)

```
Disk1        Disk2        Disk3        Disk4
+--------+   +--------+   +--------+   +--------+
| A1     |   | A2     |   | A3     |   | Ap     |
+--------+   +--------+   +--------+   +--------+
| B1     |   | B2     |   | Bp     |   | B3     |
+--------+   +--------+   +--------+   +--------+
| C1     |   | Cp     |   | C2     |   | C3     |
+--------+   +--------+   +--------+   +--------+
| Dp     |   | D1     |   | D2     |   | D3     |
+--------+   +--------+   +--------+   +--------+
```

Đọc sơ đồ: mỗi hàng (A, B, C, D) là một "stripe" — dữ liệu được chia thành các khối (A1, A2, A3) ghi song song lên các ổ khác nhau, cộng thêm 1 khối parity (Ap, Bp, Cp, Dp) tính từ các khối dữ liệu còn lại bằng phép XOR. Điểm mấu chốt: vị trí khối parity **luân phiên** qua từng hàng (không cố định trên một ổ) — đây là lý do RAID 5 phân tán được tải ghi parity đều ra mọi ổ, khác với các thiết kế parity cố định trên một ổ riêng (dễ trở thành điểm nghẽn).

## Sơ đồ 2: RAID 10 — Stripe trên các cặp Mirror

```
+-----------------------------------------------------+
|              RAID 10 (Stripe over Mirrors)          |
+-----------------------------------------------------+
               |                        |
               v                        v
      +-----------------+       +-----------------+
      |  Mirror Pair 1  |       |  Mirror Pair 2  |
      +-----------------+       +-----------------+
       |             |            |             |
       v             v            v             v
  +--------+    +--------+   +--------+    +--------+
  | Disk1  |    | Disk2  |   | Disk3  |    | Disk4  |
  | (data) |    |(mirror)|   | (data) |    |(mirror)|
  +--------+    +--------+   +--------+    +--------+
```

Đọc sơ đồ: RAID 10 kết hợp 2 lớp — trước tiên ghép từng cặp ổ thành **Mirror** (RAID 1, dữ liệu trùng lặp), sau đó **Stripe** (RAID 0) dữ liệu trải qua các cặp mirror đó. Kết quả: vừa có tốc độ cao của striping, vừa chịu lỗi được nhờ mirroring — miễn là không có 2 ổ hỏng cùng lúc trong **cùng một cặp mirror**. Đánh đổi: chỉ có 50% dung lượng khả dụng (giống RAID 1 thuần), nhưng rebuild nhanh hơn nhiều so với RAID 5/6 vì chỉ cần copy từ ổ mirror còn sống, không cần tính toán lại từ parity.

## Sơ đồ 3: Cơ chế Swap khi RAM cạn

```
+----------------------------------------------------------------------------------+
|                 RAM gan day - tien trinh moi can cap phat bo nho                 |
+----------------------------------------------------------------------------------+
                                         |
                                         v
+----------------------------------------------------------------------------------+
|           Kernel quet cac trang bo nho it duoc truy cap gan day (LRU)            |
+----------------------------------------------------------------------------------+
                                         |
                                         v
+----------------------------------------------------------------------------------+
|                   Cac trang do duoc ghi ra vung SWAP tren dia                    |
+----------------------------------------------------------------------------------+
                                         |
                                         v
+----------------------------------------------------------------------------------+
|                  RAM vua giai phong duoc cap cho tien trinh moi                  |
+----------------------------------------------------------------------------------+
                                         |
                                         v
+----------------------------------------------------------------------------------+
|  Khi tien trinh cu can lai trang da swap -> doc nguoc tu swap vao RAM (swap-in)  |
+----------------------------------------------------------------------------------+
```

Đọc sơ đồ: swap không phải là "RAM chậm hơn" mà là một **van an toàn** — kernel chỉ chủ động đẩy trang ra swap khi RAM thực sự khan hiếm (mức độ khan hiếm này do `vm.swappiness` điều chỉnh). Nếu một tiến trình cần lại dữ liệu đã bị swap-out, kernel phải đọc ngược từ đĩa (chậm hơn RAM hàng nghìn lần) — đây là lý do server database thường giảm `swappiness` để tránh độ trễ bất ngờ do swap-in.

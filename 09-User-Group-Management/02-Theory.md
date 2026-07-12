---
title: "02 - Theory"
module: 09
tags: [linux, sysadmin, module-09, theory, passwd, shadow]
---

# 02 — Lý thuyết: passwd, shadow, group, UID/GID

## `/etc/passwd` — danh sách tài khoản (không chứa mật khẩu thật)

Mỗi dòng gồm 7 trường phân tách bằng `:`:

```
username:x:UID:GID:GECOS:home_dir:shell
```

| Trường | Ý nghĩa |
|---|---|
| `username` | Tên đăng nhập |
| `x` | Vị trí lịch sử của mật khẩu mã hóa; ký tự `x` nghĩa là mật khẩu thật nằm ở `/etc/shadow` |
| `UID` | User ID — số định danh thật của user (kernel làm việc với UID, không phải tên) |
| `GID` | Group ID chính (primary group) của user |
| `GECOS` | Thông tin mô tả (tên đầy đủ, số điện thoại...) — không bắt buộc |
| `home_dir` | Thư mục home |
| `shell` | Shell mặc định khi đăng nhập (`/bin/bash`, hoặc `/usr/sbin/nologin` nếu không cho đăng nhập tương tác) |

> [!note] Vì sao tách `/etc/shadow` riêng?
> Thời kỳ đầu Unix, mật khẩu mã hóa nằm ngay trong `/etc/passwd` — nhưng file này cần **đọc được bởi mọi user** (nhiều lệnh cần tra username↔UID). Điều đó vô tình để lộ mật khẩu mã hóa cho mọi người dùng crack offline. Giải pháp: tách riêng `/etc/shadow`, chỉ `root` đọc được, `/etc/passwd` chỉ giữ placeholder `x`.

## `/etc/shadow` — mật khẩu mã hóa và chính sách hết hạn

```
username:$6$salt$hash:lastchange:min:max:warn:inactive:expire:
```

| Trường | Ý nghĩa |
|---|---|
| Mật khẩu mã hóa | `$6$` = thuật toán SHA-512 (phổ biến nhất hiện nay), `$salt$` = giá trị ngẫu nhiên chống rainbow table |
| `lastchange` | Số ngày kể từ 1/1/1970 tới lần đổi mật khẩu gần nhất |
| `min` / `max` | Số ngày tối thiểu/tối đa giữa hai lần đổi mật khẩu |
| `warn` | Số ngày cảnh báo trước khi mật khẩu hết hạn |
| `inactive` | Số ngày account bị vô hiệu sau khi mật khẩu hết hạn mà không đổi |
| `expire` | Ngày tài khoản hết hạn hoàn toàn (không dùng được nữa) |

## `/etc/group` — danh sách nhóm

```
groupname:x:GID:member1,member2,...
```

Phân biệt **primary group** (khai báo trong `/etc/passwd`, mỗi user chỉ có một) và **supplementary group** (khai báo trong `/etc/group`, một user có thể thuộc nhiều nhóm phụ — dùng để cấp thêm quyền truy cập tài nguyên chia sẻ, ví dụ nhóm `docker`, `sudo`).

## UID/GID — dải số và ý nghĩa

| Dải UID/GID | Ý nghĩa |
|---|---|
| `0` | Luôn là `root` — toàn quyền hệ thống |
| `1-200` (`SYS_UID_MIN`-`999`) | Tài khoản hệ thống do gói phần mềm tạo (ví dụ `www-data`, `postgres`) — không dùng để đăng nhập tương tác |
| `≥ 1000` (`UID_MIN`, mặc định thống nhất trên Ubuntu và RHEL hiện nay) | Tài khoản người dùng thường |

**Nguyên lý quan trọng:** kernel và filesystem chỉ biết đến **số UID/GID**, không biết "tên" user — tên chỉ là lớp ánh xạ tiện dụng cho con người (qua `/etc/passwd`). Đây là lý do khi xóa user rồi tạo lại với UID khác, các file cũ vẫn thuộc về UID cũ dù tên hiển thị giống nhau.

## `sudo` vs `su`

| Tiêu chí | `su` | `sudo` |
|---|---|---|
| Cơ chế | Chuyển hẳn sang shell của user khác (mặc định root), yêu cầu **mật khẩu của tài khoản đích** | Chạy **một lệnh cụ thể** với quyền user khác (mặc định root), yêu cầu **mật khẩu của chính user đang gọi** |
| Audit log | Không ghi chi tiết lệnh nào đã chạy | Ghi log từng lệnh vào `/var/log/auth.log` (Debian/Ubuntu) hoặc `/var/log/secure` (RHEL) |
| Kiểm soát quyền chi tiết | Toàn quyền hoặc không gì cả | Có thể giới hạn: user A chỉ được chạy đúng lệnh X với quyền root (qua `/etc/sudoers`) |
| Rủi ro khi lộ mật khẩu | Lộ mật khẩu root = mất toàn quyền hệ thống | Lộ mật khẩu một user chỉ ảnh hưởng phạm vi được cấp trong `sudoers` |

## Ưu điểm và Nhược điểm: `sudo` vs `su`

| Tiêu chí | `su` | `sudo` |
|---|---|---|
| Ưu điểm | Đơn giản, không cần cấu hình thêm | Audit đầy đủ, phân quyền chi tiết theo nguyên tắc least privilege |
| Nhược điểm | Không audit, không phân quyền chi tiết, phải chia sẻ mật khẩu root | Cần cấu hình `/etc/sudoers` đúng, sai cấu hình có thể khóa quyền truy cập hệ thống |
| Khi nào dùng | Môi trường lab cá nhân, hệ thống đơn giản | Môi trường doanh nghiệp — gần như luôn là lựa chọn chuẩn |

## FAQ

**Hỏi: Tại sao user thường không đăng nhập bằng `su` được nếu không biết mật khẩu root, dù đã được thêm vào nhóm `sudo`?**
Trả lời: `su` yêu cầu mật khẩu của **tài khoản đích** (root), còn `sudo` chỉ yêu cầu mật khẩu của **chính user đang gọi** — đây là khác biệt cơ chế cốt lõi giữa hai lệnh, không phải lỗi cấu hình.

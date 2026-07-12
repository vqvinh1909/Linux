---
title: "04 - Commands"
module: 00
tags: [linux, sysadmin, module-00, commands, uname, os-release]
---

# 04 — Command: Nhận diện hệ thống

> [!info] Vì sao học lệnh ngay ở module lý thuyết
> Trước khi đi sâu vào bất kỳ thao tác quản trị nào, sysadmin phải luôn biết chính xác **đang đứng trên hệ thống nào**: kernel version gì, distro gì, kiến trúc CPU gì. Rất nhiều lỗi thực tế xảy ra vì sysadmin áp dụng nhầm hướng dẫn của distro A cho distro B. Đây là lý do nhóm lệnh nhận diện hệ thống được học ngay từ Module 00, dù các lệnh xử lý file/text đầy đủ sẽ học từ Module 05 trở đi.

## `uname` — Nhận diện kernel và kiến trúc hệ thống

### Lịch sử

`uname` (Unix Name) là lệnh chuẩn có từ các hệ thống Unix đời đầu, được chuẩn hóa trong **POSIX.1** và **Single UNIX Specification**. Phiên bản dùng trên Linux hiện nay thuộc **GNU Coreutils**.

### Nguyên lý

`uname` không tự "biết" thông tin hệ thống — nó gọi system call `uname()` (định nghĩa trong `man 2 uname`) mà kernel cung cấp, kernel trả về một cấu trúc dữ liệu chứa tên hệ điều hành, kernel release, kernel version, kiến trúc máy, hostname. Vì thông tin lấy trực tiếp từ kernel qua system call, `uname` luôn phản ánh chính xác kernel đang chạy — không thể bị "làm giả" bởi cấu hình ở tầng userland.

### Parameters (cờ thường dùng)

| Cờ | Ý nghĩa |
|---|---|
| `-a` | In tất cả thông tin (all) |
| `-r` | Kernel release (ví dụ `6.8.0-45-generic`) |
| `-v` | Kernel version (thời điểm build, không phải version số) |
| `-m` | Kiến trúc máy (`x86_64`, `aarch64`...) |
| `-n` | Hostname mạng |
| `-s` | Tên kernel (mặc định khi không có cờ, luôn là `Linux`) |

### Examples

```bash
# In toàn bộ thông tin hệ thống
uname -a
# Output ví dụ:
# Linux web01 6.8.0-45-generic #45-Ubuntu SMP x86_64 GNU/Linux

# Chỉ lấy kernel release — hữu ích khi cần so sánh version trong script
uname -r

# Kiểm tra kiến trúc CPU trước khi tải binary — tránh lỗi "wrong architecture"
uname -m
```

### Enterprise Usage

Trong môi trường doanh nghiệp, `uname -r` thường được nhúng vào script kiểm tra tương thích trước khi cài driver hoặc module kernel (ví dụ driver GPU, driver storage chuyên dụng), vì các module này thường build riêng cho từng kernel release cụ thể.

### Best Practice

- Luôn chạy `uname -a` đầu tiên khi SSH vào một máy chủ lạ, trước khi thực hiện bất kỳ thao tác nào — thói quen này giúp tránh áp dụng nhầm hướng dẫn cho sai hệ thống.
- Trong script tự động hóa, không "đoán" kiến trúc hệ thống — luôn kiểm tra bằng `uname -m`.

### Troubleshooting

- **Triệu chứng:** Cài đặt driver/phần mềm báo lỗi "kernel version mismatch" hoặc "unsupported architecture".
- **Kiểm tra:** So sánh `uname -r` (kernel đang chạy) với yêu cầu version của phần mềm; so sánh `uname -m` với kiến trúc binary định cài.
- **Khắc phục:** Tải đúng phiên bản build cho kernel/kiến trúc tương ứng, hoặc cập nhật kernel nếu phần mềm yêu cầu version mới hơn.

## `cat /etc/os-release` — Nhận diện distro

### Lịch sử và nguyên lý

`/etc/os-release` là một file văn bản thuần (theo đúng triết lý "plain text as universal interface" đã học ở [[02-Theory]]), được chuẩn hóa bởi **freedesktop.org** và ngày nay được hầu hết distro hiện đại tuân theo (thay thế các file nhận diện riêng lẻ trước đây như `/etc/debian_version`, `/etc/redhat-release`). Vì đây chỉ là file text tĩnh do distro ghi sẵn lúc build, đọc nó bằng `cat` là đủ — không cần lệnh chuyên biệt.

### Cấu trúc

File chứa các cặp `KEY=VALUE`, ví dụ trên Ubuntu:

```bash
cat /etc/os-release
```

```
NAME="Ubuntu"
VERSION="26.04 LTS (Resolute Raccoon)"
ID=ubuntu
ID_LIKE=debian
VERSION_ID="26.04"
PRETTY_NAME="Ubuntu 26.04 LTS"
```

> [!warning] Output ví dụ sẽ khác theo thời điểm bạn đọc tài liệu này
> Tài liệu này được viết vào tháng 07/2026, khi Ubuntu 26.04 LTS ("Resolute Raccoon", phát hành 23/04/2026) là bản LTS mới nhất, và Ubuntu 24.04 LTS ("Noble Numbat") vẫn còn trong vòng hỗ trợ 5 năm nên vẫn rất phổ biến ở các hệ thống production chưa nâng cấp. Không suy đoán version đang chạy — luôn chạy lệnh này trực tiếp trên hệ thống thật để lấy giá trị chính xác tại thời điểm đó.

Trường quan trọng nhất cho script tự động hóa là `ID` và `ID_LIKE` — dùng để rẽ nhánh logic (ví dụ: nếu `ID_LIKE` chứa `debian` thì dùng `apt`, nếu chứa `rhel fedora` thì dùng `dnf`).

### Enterprise Usage

Script triển khai tự động (provisioning script) trong doanh nghiệp thường đọc `/etc/os-release` đầu tiên để quyết định nhánh cài đặt phù hợp, thay vì viết script riêng cho từng distro một cách thủ công.

### Best Practice

- Ưu tiên đọc `/etc/os-release` thay vì các file nhận diện cũ (`/etc/redhat-release`, `/etc/debian_version`) trong script mới, vì đây là chuẩn hiện đại được hỗ trợ rộng nhất.
- Không parse `/etc/os-release` bằng cách cắt chuỗi thủ công phức tạp — vì đây là file dạng biến shell hợp lệ, có thể `source` trực tiếp trong Bash (`source /etc/os-release && echo $ID`), nhưng cần cẩn trọng vì `source` một file dữ liệu vào script chạy quyền cao là một rủi ro bảo mật nếu file có thể bị ai đó khác ghi đè — chỉ nên làm vậy khi chắc chắn quyền ghi file được kiểm soát chặt (`root` sở hữu, không ai khác có quyền ghi).

## `hostnamectl` — Thông tin hệ thống qua systemd

### Nguyên lý

`hostnamectl` là công cụ thuộc hệ sinh thái **systemd** (giới thiệu sơ ở [[03-Architecture]], học sâu ở Module 13), giao tiếp với dịch vụ nền `systemd-hostnamed` qua D-Bus để lấy/đặt thông tin hostname và các thông tin hệ thống liên quan. Khác với `uname` (lấy dữ liệu trực tiếp từ kernel) và `/etc/os-release` (đọc file tĩnh), `hostnamectl` tổng hợp thông tin từ nhiều nguồn (kernel, systemd, DMI/firmware) thành một output duy nhất, tiện cho việc kiểm tra nhanh.

### Examples

```bash
hostnamectl
```

```
 Static hostname: web01
       Icon name: computer-vm
         Chassis: vm
      Machine ID: 8f3a9c1e2b4d4f6a9c1e2b4d4f6a9c1e
         Boot ID: ...
  Virtualization: kvm
Operating System: Ubuntu 26.04 LTS
          Kernel: Linux 7.0.0-generic
    Architecture: x86-64
```

Lưu ý: dòng `Virtualization: kvm` cho biết máy đang chạy trong môi trường ảo hóa KVM — thông tin hữu ích khi làm việc trong lab ảo hóa (liên hệ Module 02).

### Best Practice

- Dùng `hostnamectl` khi cần một cái nhìn tổng hợp nhanh (hostname + OS + kernel + virtualization) mà không cần chạy nhiều lệnh riêng lẻ.
- `hostnamectl` chỉ có mặt trên hệ thống dùng **systemd**. Trên hệ thống không dùng systemd (hiếm gặp trong doanh nghiệp hiện đại, nhưng vẫn tồn tại — ví dụ một số bản Devuan), lệnh này sẽ không tồn tại — khi đó quay lại dùng `uname` và `/etc/os-release`.

## Lưu ý: `lsb_release` (công cụ cũ hơn, đang dần bị thay thế)

`lsb_release -a` từng là công cụ tiêu chuẩn theo **Linux Standard Base (LSB)** để lấy thông tin distro, nhưng LSB đã ngừng được duy trì tích cực và nhiều distro hiện đại (đặc biệt các bản tối giản, minimal/container image) không cài sẵn gói `lsb-release` nữa. **Khuyến nghị: ưu tiên `/etc/os-release` cho script mới**, chỉ dùng `lsb_release` khi làm việc với hệ thống cũ đã có sẵn công cụ này.

## Troubleshooting tổng hợp nhóm lệnh này

- **Triệu chứng:** `hostnamectl` báo lỗi "command not found".
  - **Nguyên nhân:** Hệ thống không dùng systemd, hoặc đang chạy trong container tối giản (nhiều container image không có systemd/D-Bus).
  - **Khắc phục:** Dùng `uname -a` và `cat /etc/os-release` thay thế — hai lệnh này không phụ thuộc systemd.
- **Triệu chứng:** `/etc/os-release` không tồn tại (hiếm, thường ở hệ thống rất cũ hoặc bị lỗi cài đặt).
  - **Kiểm tra:** `ls -la /etc/*release*` để tìm file nhận diện thay thế (`/etc/redhat-release`, `/etc/debian_version`).
  - **Phòng tránh:** Trong script provisioning doanh nghiệp, luôn có nhánh dự phòng (fallback) khi `/etc/os-release` không tồn tại.

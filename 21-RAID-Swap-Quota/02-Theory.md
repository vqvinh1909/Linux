---
title: "02 - Theory"
module: 21
tags: [linux, sysadmin, module-21, theory]
---

# 02 — Lý thuyết

## Phần 1: RAID (Redundant Array of Independent Disks)

### Nguyên lý cốt lõi

RAID kết hợp nhiều ổ đĩa vật lý thành một thiết bị logic duy nhất, theo một trong hai (hoặc cả hai) mục tiêu: **tăng hiệu năng** (chia nhỏ dữ liệu ghi/đọc song song trên nhiều ổ — striping) và/hoặc **tăng khả năng chịu lỗi** (lưu dữ liệu dư thừa để sống sót khi một ổ hỏng — mirroring/parity).

### Các cấp RAID phổ biến

| Cấp | Nguyên lý | Số ổ tối thiểu | Dung lượng khả dụng | Chịu lỗi | Hiệu năng đọc/ghi |
|---|---|---|---|---|---|
| RAID 0 | Striping thuần túy, không dư thừa | 2 | 100% (n ổ) | Không chịu được — hỏng 1 ổ mất hết dữ liệu | Rất cao |
| RAID 1 | Mirroring — ghi trùng lặp trên mọi ổ | 2 | 50% (n/2 ổ) | Chịu được hỏng n-1 ổ | Đọc cao, ghi bằng 1 ổ |
| RAID 5 | Striping + 1 khối parity phân tán | 3 | (n-1)/n | Chịu được hỏng 1 ổ | Đọc cao, ghi chậm hơn (parity overhead) |
| RAID 6 | Striping + 2 khối parity phân tán | 4 | (n-2)/n | Chịu được hỏng 2 ổ | Tương tự RAID 5, ghi chậm hơn nữa |
| RAID 10 | Striping trên các cặp Mirror (kết hợp 0+1) | 4 | 50% | Chịu được hỏng nhiều ổ (miễn không cùng 1 cặp mirror) | Rất cao cả đọc và ghi |

### Cơ chế parity trong RAID 5/6

Parity không phải là bản copy dữ liệu, mà là kết quả phép toán XOR trên các khối dữ liệu tương ứng của các ổ còn lại. Khi một ổ hỏng, dữ liệu bị mất được **tính lại** từ dữ liệu còn sống + khối parity, chứ không phải đọc trực tiếp từ đâu đó. Đây là lý do RAID 5/6 tiết kiệm dung lượng hơn RAID 1 (chỉ mất 1-2 ổ cho parity thay vì mất một nửa số ổ cho mirror) nhưng đổi lại tốc độ ghi chậm hơn (mỗi lần ghi phải tính lại parity) và quá trình rebuild sau khi thay ổ hỏng tốn nhiều thời gian, tải nặng lên các ổ còn lại (rủi ro ổ thứ hai hỏng trong lúc rebuild — đây là lý do RAID 6 ra đời, chịu được 2 ổ hỏng đồng thời).

> [!warning] RAID không phải là backup
> RAID bảo vệ khỏi lỗi **phần cứng** (ổ đĩa hỏng), không bảo vệ khỏi lỗi **con người** (xóa nhầm file, ransomware) hay lỗi **logic** (bug ứng dụng ghi đè dữ liệu sai) — những lỗi này được ghi ngay lập tức lên mọi ổ trong mảng RAID. Backup (Module 23) là bắt buộc, RAID không thay thế được.

### RAID phần cứng (Hardware RAID) vs phần mềm (`mdadm`)

| Tiêu chí | Hardware RAID | Software RAID (mdadm) |
|---|---|---|
| Xử lý | Chip RAID controller riêng | CPU chính của server |
| Chi phí | Cần card RAID controller vật lý | Miễn phí, có sẵn trong kernel |
| Hiệu năng | Không tốn CPU chính, có cache riêng (thường có pin/flash backup) | Tốn một phần CPU/RAM hệ thống |
| Tính di động | Phụ thuộc controller — đổi controller khác hãng có thể không đọc được mảng cũ | Độc lập phần cứng — chuyển ổ sang máy khác vẫn `mdadm --assemble` được |
| Phổ biến trong ảo hóa | Ít dùng (VM thường không có RAID controller riêng) | Phổ biến — đây là lựa chọn của module này |

## Phần 2: Swap

### Swap là gì và vì sao cần

Swap là không gian trên đĩa được dùng như phần mở rộng của RAM. Khi RAM vật lý gần cạn, kernel di chuyển các trang bộ nhớ (memory page) ít được truy cập gần đây ra swap để giải phóng RAM cho tiến trình đang hoạt động. Không có swap, khi RAM cạn kiệt hoàn toàn, kernel buộc phải kích hoạt **OOM Killer** (Out-Of-Memory Killer) để chọn và giết một tiến trình nhằm giải phóng bộ nhớ — có thể là tiến trình quan trọng nhất đang chạy.

### Swap partition vs Swap file

| Tiêu chí | Swap partition | Swap file |
|---|---|---|
| Vị trí | Một partition riêng, cố định | Một file bên trong filesystem hiện có |
| Thay đổi kích thước | Khó — phải resize partition | Dễ — xóa/tạo lại file với kích thước mới |
| Hiệu năng | Nhỉnh hơn một chút (không qua lớp filesystem) | Gần tương đương trên kernel hiện đại, chênh lệch không đáng kể |
| Linh hoạt | Thấp | Cao — khuyến nghị cho VM/cloud hiện đại |

### `vm.swappiness`

Tham số kernel `vm.swappiness` (giá trị 0-100, **mặc định 60** trên hầu hết distro) quyết định mức độ "sẵn sàng" của kernel trong việc đưa trang bộ nhớ ra swap thay vì giải phóng page cache. Giá trị càng thấp, kernel càng ưu tiên giữ dữ liệu trong RAM và giải phóng cache trước; giá trị càng cao, kernel càng tích cực dùng swap sớm hơn.

> [!info] Khuyến nghị theo loại workload
> Database server (ưu tiên độ trễ thấp, tránh swap-in bất ngờ): giảm `swappiness` xuống 1-10. Desktop/general-purpose: giữ mặc định 60. Không bao giờ đặt `swappiness=0` tuyệt đối trên kernel hiện đại nếu chưa hiểu rõ — hành vi giữa `0` và giá trị thấp khác nhau tùy phiên bản kernel.

## Phần 3: Disk Quota

### Nguyên lý

Quota giới hạn dung lượng (block) và/hoặc số lượng file (inode) mà một **user** hoặc **group** được phép sử dụng trên một filesystem cụ thể. Mỗi giới hạn có 2 ngưỡng: **soft limit** (có thể vượt tạm thời trong một khoảng "grace period") và **hard limit** (tuyệt đối không vượt được — ghi sẽ bị từ chối).

### ext4 vs XFS: cơ chế quota khác nhau

| Tiêu chí | ext4 | XFS |
|---|---|---|
| Cơ chế | Gói `quota` truyền thống (`quotacheck`, `edquota`, `repquota`), quota lưu trong file ẩn trên filesystem | Tích hợp sẵn trong filesystem, bật qua **mount option** (`uquota`, `gquota`, `pquota`), quản lý qua `xfs_quota` |
| Project quota | Không hỗ trợ trực tiếp | Hỗ trợ **project quota** (`pquota`) — giới hạn theo thư mục/dự án, không phụ thuộc user/group |
| Yêu cầu remount | Có thể bật/tắt linh hoạt hơn sau khi mount | Thường cần mount lại với option quota ngay từ đầu (một số trường hợp cần thêm vào `/etc/fstab` và reboot) |
| Hiệu năng | Overhead thấp | Overhead thấp, tích hợp sâu hơn vào filesystem nên thường nhất quán hơn |

> [!note] Project quota — tính năng riêng của XFS
> Project quota cho phép giới hạn dung lượng theo **thư mục** bất kể user/group nào sở hữu file bên trong — hữu ích cho các tình huống như giới hạn dung lượng cho một dự án/tenant cụ thể trên file server dùng chung. Đây là một trong các lý do doanh nghiệp chọn XFS cho file server multi-tenant.

## FAQ

**Vì sao RAID 5 không còn được khuyến nghị cho ổ đĩa dung lượng lớn (nhiều TB)?**
Thời gian rebuild sau khi thay ổ hỏng tỷ lệ thuận với dung lượng ổ; với ổ nhiều TB, rebuild có thể mất hàng chục giờ, trong thời gian đó mảng chạy ở trạng thái **degraded** (không còn dự phòng) — nếu một ổ khác hỏng trong lúc rebuild (xác suất tăng do toàn bộ ổ còn lại bị tải nặng liên tục), toàn bộ dữ liệu mất. RAID 6 (chịu 2 ổ hỏng) hoặc RAID 10 (rebuild nhanh hơn, chỉ copy từ 1 ổ mirror) an toàn hơn cho dung lượng lớn.

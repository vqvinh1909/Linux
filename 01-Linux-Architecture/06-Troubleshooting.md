---
title: "06 - Troubleshooting"
module: 01
tags: [linux, sysadmin, module-01, troubleshooting, common-mistakes]
---

# 06 — Troubleshooting & Common Mistakes

## Common Mistakes

### Nhầm lẫn 1: Tưởng `sysctl -w` thay đổi vĩnh viễn

- **Triệu chứng:** Sau khi reboot, tham số kernel đã "chỉnh" quay về giá trị mặc định.
- **Nguyên nhân:** `sysctl -w` chỉ ghi vào `/proc/sys/` đang chạy trong RAM, không ghi vào file cấu hình — đã giải thích ở [[04-Commands]].
- **Khắc phục:** Luôn thêm tham số vào file trong `/etc/sysctl.d/` rồi áp dụng bằng `sysctl -p`.
- **Phòng tránh:** Coi `sysctl -w` chỉ là công cụ **thử nghiệm/kiểm tra tạm thời** trước khi ghi chính thức vào file cấu hình, không bao giờ dùng làm bước cuối cùng trên production.

### Nhầm lẫn 2: Nghĩ `/proc` chiếm dung lượng đĩa hoặc lo backup nhầm nó

- **Triệu chứng:** Cấu hình công cụ backup vô tình bao gồm cả `/proc`, khiến job backup chạy rất lâu hoặc lỗi.
- **Nguyên nhân:** Không hiểu `/proc` là virtual filesystem sinh động, không phải dữ liệu thật trên đĩa — đã giải thích cơ chế Internal Working ở [[03-Architecture]].
- **Khắc phục:** Luôn loại trừ (exclude) `/proc`, `/sys`, `/dev`, `/run` khỏi phạm vi backup/sao lưu toàn hệ thống — đây là quy ước chuẩn trong mọi công cụ backup Linux (sẽ nhắc lại ở Module 23).
- **Phòng tránh:** Ghi nhớ nguyên tắc: chỉ những gì tồn tại độc lập với trạng thái RAM hiện tại (tức là filesystem thật) mới cần backup.

### Nhầm lẫn 3: Gỡ kernel module theo thứ tự sai

- **Triệu chứng:** `modprobe -r <module>` báo lỗi "Module is in use" dù có vẻ không có tiến trình nào đang dùng.
- **Nguyên nhân:** Một module khác đang phụ thuộc vào module định gỡ (xem cột `Used by` của `lsmod` — đã học ở [[04-Commands]]), không nhất thiết do tiến trình user space.
- **Khắc phục:** Gỡ các module phụ thuộc trước theo đúng thứ tự ngược với thứ tự nạp, hoặc dùng `modprobe -r` (không phải `rmmod`) vì nó tự xử lý thứ tự phụ thuộc.
- **Phòng tránh:** Luôn kiểm tra `lsmod | grep <module>` trước khi gỡ bất kỳ module nào trên hệ thống production.

## Tình huống chẩn đoán thực tế

**Triệu chứng:** Một ứng dụng trên server báo lỗi "Cannot allocate memory" dù `free -h` (sẽ học chi tiết ở Module 24) cho thấy vẫn còn RAM trống.

**Nguyên nhân khả dĩ (cần loại trừ từng bước):** Có thể không phải thiếu RAM vật lý, mà là giới hạn ở tầng khác — ví dụ giới hạn số lượng vùng nhớ ảo (`vm.max_map_count`), hoặc giới hạn tài nguyên tiến trình (`ulimit`, sẽ học ở Module 11).

**Kiểm tra:**

```bash
# Xem tổng quan bộ nhớ thật từ kernel (không qua công cụ trung gian)
cat /proc/meminfo

# Xem tham số kernel liên quan tới giới hạn vùng nhớ ảo
sysctl vm.max_map_count

# Xem log kernel gần nhất — kernel thường ghi log khi từ chối cấp phát bộ nhớ (OOM killer)
dmesg -T | tail -50
```

**Khắc phục:** Nếu `dmesg` cho thấy OOM Killer (cơ chế kernel chủ động kết thúc tiến trình khi hệ thống cạn bộ nhớ — học chi tiết ở Module 24) đã can thiệp, vấn đề thực sự là thiếu RAM tổng thể. Nếu không có dấu hiệu OOM Killer nhưng `vm.max_map_count` quá thấp so với nhu cầu ứng dụng (thường gặp với ứng dụng dùng nhiều vùng nhớ ánh xạ như một số database), cần tăng tham số này qua `sysctl`.

**Phòng tránh:** Không kết luận nguyên nhân sự cố bộ nhớ chỉ dựa vào một chỉ số duy nhất (`free -h`) — luôn đối chiếu với `/proc/meminfo` chi tiết hơn và `dmesg` để xác nhận đúng lớp nguyên nhân (RAM vật lý, giới hạn kernel, hay giới hạn tiến trình).

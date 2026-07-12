---
title: "06 - Troubleshooting"
module: 21
tags: [linux, sysadmin, module-21, troubleshooting]
---

# 06 — Troubleshooting

## Sự cố 1: `/proc/mdstat` báo mảng RAID ở trạng thái "degraded"

**Chẩn đoán:**
```bash
cat /proc/mdstat                     # tim ky hieu [_] hoac (F) tai vi tri o hong
sudo mdadm --detail /dev/md0           # xem chi tiet o nao "faulty"
```

**Nguyên nhân gốc:** một ổ trong mảng đã hỏng hoặc bị ngắt kết nối; mảng vẫn hoạt động nhưng không còn dự phòng.

**Khắc phục:** xác định và thay ổ vật lý hỏng, sau đó `mdadm --add` ổ mới, theo dõi quá trình rebuild qua `/proc/mdstat`. Trong lúc chờ thay ổ, tuyệt đối không được để mảng ở trạng thái degraded lâu — rủi ro mất dữ liệu tăng nếu có thêm ổ hỏng.

## Sự cố 2: Hệ thống chậm bất thường, `vmstat`/`free -h` cho thấy swap đang được dùng nhiều

**Chẩn đoán:**
```bash
free -h                                 # cot Swap - dang dung bao nhieu
vmstat 1 5                               # cot si/so - toc do swap-in/swap-out
```

**Nguyên nhân gốc:** RAM vật lý không đủ cho workload hiện tại, kernel liên tục swap-in/swap-out (gọi là "thrashing") — độ trễ ứng dụng tăng vọt vì đọc/ghi đĩa chậm hơn RAM hàng nghìn lần.

**Khắc phục:** giải pháp thật sự là **thêm RAM** hoặc giảm tải ứng dụng; giảm `swappiness` chỉ trì hoãn vấn đề chứ không giải quyết gốc rễ nếu RAM thực sự thiếu.

## Sự cố 3: `quotaon` báo lỗi "Quota not supported"

**Nguyên nhân gốc:** filesystem chưa được mount với option quota tương ứng (`usrquota`/`grpquota` cho ext4, `uquota`/`gquota` cho XFS), hoặc gói `quota` chưa được cài (đối với ext4).

**Khắc phục:**
```bash
mount | grep /home              # kiem tra option mount hien tai co quota chua
sudo apt install quota            # neu thieu goi (Debian/Ubuntu, cho ext4)
sudo mount -o remount,usrquota,grpquota /home
```

## Sự cố 4: Đã `swapon` nhưng `swapon --show` không hiển thị gì sau khi reboot

**Nguyên nhân gốc:** quên thêm dòng cấu hình vào `/etc/fstab` — swap chỉ được kích hoạt tạm thời cho phiên hiện tại, không tự động bật lại sau khi khởi động lại.

**Khắc phục:** thêm dòng `/swapfile none swap sw 0 0` vào `/etc/fstab`, kiểm tra bằng `sudo swapon -a` (kích hoạt mọi swap khai báo trong fstab mà chưa cần reboot để test).

## Common Mistakes

- Quên `chmod 600` trên swap file — để quyền đọc rộng là lỗ hổng bảo mật (dữ liệu nhạy cảm có thể bị swap ra và đọc được).
- Dùng RAID 5 cho ổ dung lượng lớn (nhiều TB) mà không cân nhắc thời gian rebuild và rủi ro hỏng ổ thứ hai.
- Trộn nhầm `edquota`/`quotacheck` (ext4) với `xfs_quota` (XFS) — hai cơ chế không dùng chung công cụ.
- Không giám sát `/proc/mdstat` định kỳ — mảng có thể đã degraded từ lâu mà không ai biết cho tới khi ổ thứ hai hỏng.

---
title: "06 - Troubleshooting"
module: 24
tags: [linux, sysadmin, module-24, troubleshooting]
---

# 06 — Troubleshooting

## Sự cố 1: Load average cao nhưng `top` cho thấy CPU idle nhiều

**Chẩn đoán:**
```bash
vmstat 1 5      # chu y cot 'wa' (iowait)
iostat -x 1 5    # chu y %util cua tung thiet bi
```

**Nguyên nhân gốc:** nghẽn Disk I/O, không phải CPU — nhiều tiến trình đang ở trạng thái `D` (uninterruptible sleep, chờ I/O) vẫn được tính vào load average dù không dùng CPU.

**Khắc phục:** dùng `iotop` xác định tiến trình gây I/O nhiều nhất, kiểm tra xem có phải do đĩa vật lý chậm, RAID đang rebuild (Module 21), hay ứng dụng ghi log quá nhiều.

## Sự cố 2: `free -h` cho thấy "free" rất thấp, tưởng hết RAM nhưng hệ thống vẫn chạy tốt

**Nguyên nhân gốc:** hiểu nhầm `buff/cache` là RAM bị chiếm dụng lãng phí — thực tế đây là page cache, kernel tự động giải phóng khi ứng dụng cần.

**Khắc phục:** luôn nhìn cột `available`, không phải `free`, khi đánh giá RAM còn trống thực sự.

## Sự cố 3: Không thể điều tra sự cố hiệu năng đã xảy ra qua đêm

**Nguyên nhân gốc:** `sysstat`/`sar` chưa được bật từ trước — `top`/`vmstat` chỉ cho thấy trạng thái hiện tại, không lưu lịch sử.

**Khắc phục:** bật `sysstat` trên mọi server production ngay từ đầu (như một phần chuẩn bị hạ tầng, không phải phản ứng sau sự cố); kết hợp đối chiếu `journalctl` (Module 14) theo cùng khung thời gian.

## Sự cố 4: `umount` báo "device is busy"

**Chẩn đoán:**
```bash
sudo lsof +D /mount_point
sudo fuser -vm /mount_point
```

**Nguyên nhân gốc:** có tiến trình đang giữ file hoặc đang `cd` vào bên trong thư mục mount.

**Khắc phục:** xác định và dừng đúng tiến trình đang giữ (qua `lsof`/`fuser`), tránh dùng `umount -f` (force) trừ khi thực sự cần thiết — force umount có thể gây mất dữ liệu chưa ghi xong hoặc lỗi filesystem.

## Common Mistakes

- Kết luận "CPU quá tải" chỉ dựa vào load average mà không kiểm tra `wa` (iowait) để loại trừ nguyên nhân I/O.
- Hoảng loạn khi thấy `free` thấp mà không xem `available`.
- Không bật `sysstat` từ trước, dẫn đến "mù" khi cần điều tra sự cố đã qua.
- Dùng `umount -f` ngay khi gặp lỗi "device busy" thay vì tìm đúng tiến trình đang giữ bằng `lsof`.

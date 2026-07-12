---
title: "02 - Theory"
module: 23
tags: [linux, sysadmin, module-23, theory]
---

# 02 — Lý thuyết

## Quy tắc 3-2-1 (và mở rộng 3-2-1-1-0)

| Thành phần | Ý nghĩa |
|---|---|
| **3** bản sao | Dữ liệu gốc + ít nhất 2 bản backup |
| **2** loại phương tiện lưu trữ | Ví dụ: ổ đĩa local + tape/cloud — không lưu mọi bản trên cùng 1 loại thiết bị (giảm rủi ro lỗi hàng loạt cùng loại) |
| **1** bản off-site | Ít nhất 1 bản lưu ở vị trí địa lý khác — bảo vệ khỏi thảm họa vật lý (cháy, lũ, trộm) tại địa điểm chính |
| **1** bản immutable/air-gapped *(mở rộng)* | Một bản không thể sửa/xóa được trong một khoảng thời gian, kể cả bởi tài khoản có quyền admin — bảo vệ khỏi ransomware mã hóa/xóa cả bản backup |
| **0** lỗi sau kiểm thử *(mở rộng)* | Backup phải được restore-test định kỳ, xác nhận khôi phục thành công không lỗi |

> [!warning] Vì sao cần bản immutable trong 2026
> Ransomware hiện đại thường tấn công cả hệ thống backup trước khi mã hóa dữ liệu chính — nếu attacker có quyền admin trên hệ thống backup, họ có thể xóa/mã hóa luôn các bản backup thông thường. Bản immutable (không thể sửa/xóa trong thời gian quy định, dù bằng quyền admin) là lớp phòng thủ cuối cùng.

## Full vs Incremental vs Differential Backup

| Loại | Nguyên lý | Dung lượng | Thời gian backup | Thời gian restore |
|---|---|---|---|---|
| **Full** | Copy toàn bộ dữ liệu mỗi lần | Lớn nhất | Lâu nhất | Nhanh nhất (chỉ cần 1 bản) |
| **Incremental** | Chỉ copy phần thay đổi **kể từ lần backup gần nhất** (full hoặc incremental trước đó) | Nhỏ nhất | Nhanh nhất | Chậm nhất (cần restore full + toàn bộ chuỗi incremental theo đúng thứ tự) |
| **Differential** | Chỉ copy phần thay đổi **kể từ lần Full gần nhất** | Trung bình, tăng dần theo thời gian | Trung bình | Trung bình (chỉ cần full + differential mới nhất) |

> [!note] Vì sao Incremental rủi ro hơn khi restore
> Nếu một file trong chuỗi incremental bị hỏng (ví dụ backup thứ 3 trong chuỗi 7 ngày), toàn bộ chuỗi từ điểm đó trở đi không khôi phục được đúng — vì mỗi incremental phụ thuộc vào toàn bộ chuỗi trước nó. Differential không có vấn đề này vì luôn tính từ Full gần nhất, không phụ thuộc chuỗi.

## Công cụ backup trên Linux

| Công cụ | Đặc điểm | Khi nào dùng |
|---|---|---|
| `tar` | Đóng gói + nén thành 1 file archive | Backup đơn giản, snapshot một thời điểm, dễ di chuyển |
| `rsync` | Đồng bộ incremental ở mức **block/file**, chỉ truyền phần thay đổi | Backup định kỳ hiệu quả băng thông, đồng bộ giữa server, đã tồn tại từ 1996 và vẫn phổ biến nhất |
| `dd` | Sao chép ở mức **block thô** (bit-for-bit) | Clone toàn bộ ổ đĩa/partition, tạo disk image — không hiểu cấu trúc filesystem nên chậm và tốn dung lượng hơn nếu chỉ cần backup file |
| `restic`/`borgbackup` | Backup hiện đại có mã hóa, dedup, nén tích hợp sẵn | Khi cần mã hóa end-to-end và tiết kiệm dung lượng qua dedup — lựa chọn phổ biến 2026 cho backup off-site/cloud |

## Cơ chế `rsync` — vì sao hiệu quả

`rsync` dùng thuật toán so sánh checksum theo từng khối dữ liệu (rolling checksum) để xác định chính xác phần nào của file đã thay đổi, chỉ truyền phần đó qua mạng — khác với copy toàn bộ file mỗi lần. Kết hợp flag `--link-dest`, `rsync` có thể tạo backup kiểu incremental nhưng mỗi bản backup vẫn là một thư mục đầy đủ (dùng hard link cho phần không đổi), giúp restore đơn giản như Full backup mà vẫn tiết kiệm dung lượng như Incremental.

## `dd` — con dao hai lưỡi

```bash
sudo dd if=/dev/sda of=/dev/sdb bs=4M status=progress
```

> [!danger] `dd` không có xác nhận, sai `if`/`of` là mất dữ liệu vĩnh viễn
> `dd` viết đè trực tiếp ở mức block, không hỏi xác nhận, không hiểu "đây là ổ đang chứa dữ liệu quan trọng". Gõ nhầm `if` (input) và `of` (output) — ví dụ đảo ngược thứ tự — sẽ ghi đè ổ nguồn bằng dữ liệu rỗng/sai, không thể khôi phục. Luôn kiểm tra kỹ device path (`lsblk`) trước khi chạy.

## FAQ

**RTO và RPO là gì, vì sao quan trọng khi thiết kế chiến lược backup?**
RTO (Recovery Time Objective) là thời gian tối đa chấp nhận được để khôi phục hệ thống sau sự cố. RPO (Recovery Point Objective) là lượng dữ liệu tối đa chấp nhận mất (tính theo thời gian kể từ bản backup gần nhất). Hai chỉ số này quyết định tần suất backup (RPO thấp → backup thường xuyên hơn) và loại chiến lược restore (RTO thấp → ưu tiên Full backup hoặc snapshot nhanh thay vì chuỗi Incremental dài).

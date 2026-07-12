---
title: "07 - Interview Questions"
module: 21
tags: [linux, sysadmin, module-21, interview]
---

# 07 — Câu hỏi phỏng vấn

1. Phân biệt RAID 0, RAID 1, RAID 5, RAID 6, RAID 10 về nguyên lý và khả năng chịu lỗi.
2. Vì sao RAID không thay thế được backup?
3. Parity trong RAID 5/6 được tính như thế nào? Vì sao nó tiết kiệm dung lượng hơn mirroring?
4. Vì sao RAID 5 không còn được khuyến nghị cho ổ đĩa dung lượng lớn?
5. Swap là gì? Điều gì xảy ra nếu hệ thống không có swap và RAM cạn kiệt hoàn toàn?
6. `vm.swappiness` là gì? Giá trị nào phù hợp cho database server và tại sao?
7. So sánh swap partition và swap file.
8. Quota trên ext4 và XFS khác nhau như thế nào về cơ chế và công cụ quản lý?
9. Project quota là gì? Vì sao nó chỉ có trên XFS?
10. Trong kiến trúc RAID + LVM, vì sao RAID phải đặt ở lớp dưới, LVM ở lớp trên?

## Đáp án gợi ý (tự chấm)

1. RAID 0: striping thuần túy, không dự phòng, hỏng 1 ổ mất hết. RAID 1: mirroring toàn bộ, chịu được hỏng n-1 ổ. RAID 5: striping + 1 khối parity phân tán, chịu được hỏng 1 ổ. RAID 6: như RAID 5 nhưng 2 khối parity, chịu được hỏng 2 ổ. RAID 10: striping trên các cặp mirror, chịu lỗi tốt và rebuild nhanh nhưng chỉ có 50% dung lượng khả dụng.
2. Vì RAID chỉ bảo vệ khỏi lỗi phần cứng (ổ đĩa hỏng) — mọi thao tác ghi (kể cả xóa nhầm, ransomware, lỗi ứng dụng) được nhân bản/ghi ngay lập tức lên toàn bộ mảng, không có cách "quay lại" trạng thái trước đó.
3. Parity là kết quả phép XOR trên các khối dữ liệu tương ứng của các ổ còn lại; khi 1 ổ hỏng, dữ liệu được tính lại từ dữ liệu sống + parity. Tiết kiệm hơn mirroring vì chỉ cần 1-2 ổ cho parity thay vì mất một nửa số ổ để nhân bản toàn bộ.
4. Vì thời gian rebuild tỷ lệ thuận với dung lượng ổ; ổ nhiều TB có thể mất hàng chục giờ rebuild, trong lúc đó mảng ở trạng thái degraded (không dự phòng) và toàn bộ ổ còn lại bị tải nặng — tăng rủi ro ổ thứ hai hỏng trước khi rebuild xong.
5. Swap là không gian đĩa dùng như phần mở rộng RAM, chứa các trang bộ nhớ ít dùng khi RAM khan hiếm. Không có swap, khi RAM cạn hoàn toàn, kernel phải kích hoạt OOM Killer để giết một tiến trình bất kỳ (có thể là tiến trình quan trọng) nhằm giải phóng bộ nhớ.
6. `vm.swappiness` (0-100, mặc định 60) quyết định mức độ kernel ưu tiên đẩy trang ra swap so với giải phóng page cache. Database server nên giảm xuống 1-10 vì cần độ trễ thấp, ổn định, tránh swap-in bất ngờ làm chậm truy vấn.
7. Swap partition: cố định, khó thay đổi kích thước, nhỉnh hơn một chút về hiệu năng. Swap file: linh hoạt, dễ tạo/xóa/đổi kích thước, hiệu năng gần tương đương trên kernel hiện đại — được khuyến nghị cho VM/cloud.
8. ext4 dùng cơ chế quota cổ điển qua gói `quota` (`quotacheck`, `edquota`, `repquota`), lưu quota trong file ẩn trên filesystem. XFS tích hợp sẵn quota trong filesystem, bật qua mount option (`uquota`/`gquota`/`pquota`), quản lý qua `xfs_quota`.
9. Project quota giới hạn dung lượng theo thư mục, không phụ thuộc user/group sở hữu file bên trong — hữu ích cho file server multi-tenant. Đây là tính năng tích hợp sâu trong kiến trúc filesystem XFS, ext4 không có cơ chế tương đương.
10. RAID cung cấp một thiết bị khối (block device) duy nhất, ổn định, đã chịu lỗi ở tầng vật lý; LVM đặt trên đó để quản lý phân bổ dung lượng logic linh hoạt. Nếu đặt ngược lại (LVM dưới, RAID trên từng phần) sẽ mất tính nhất quán chịu lỗi và phức tạp hóa việc quản lý không cần thiết.

---
title: "03 - Architecture"
module: 23
tags: [linux, sysadmin, module-23, architecture, diagram]
---

# 03 — Kiến trúc & Sơ đồ

## Sơ đồ 1: Quy tắc 3-2-1-1-0

```
+------------------------------------------------------------------+
| 3 BAN SAO: du lieu goc + 2 ban backup                            |
+------------------------------------------------------------------+

+------------------------------------------------------------------+
| 2 LOAI PHUONG TIEN: vd o dia local + cloud/tape                  |
+------------------------------------------------------------------+

+------------------------------------------------------------------+
| 1 BAN OFF-SITE: luu o vi tri dia ly khac                         |
+------------------------------------------------------------------+

+------------------------------------------------------------------+
| 1 BAN IMMUTABLE: khong sua/xoa duoc, kha attacker co quyen admin |
+------------------------------------------------------------------+

+------------------------------------------------------------------+
| 0 LOI: da kiem thu restore, xac nhan khoi phuc thanh cong        |
+------------------------------------------------------------------+
```

Đọc sơ đồ: mỗi dòng là một điều kiện **độc lập**, không thay thế được cho nhau — thiếu bản off-site thì thảm họa vật lý (cháy, lũ) xóa sạch mọi bản backup local; thiếu bản immutable thì ransomware có quyền admin xóa được cả bản off-site; thiếu bước kiểm thử restore thì không ai biết các bản backup có thực sự dùng được hay không cho tới khi cần dùng thật.

## Sơ đồ 2: Full vs Incremental vs Differential (theo dòng thời gian)

```
FULL BACKUP (moi ngay deu copy toan bo):
Sun[FULL]  Mon[FULL]  Tue[FULL]  Wed[FULL]  Thu[FULL]

INCREMENTAL (chi copy thay doi tu lan backup GAN NHAT):
Sun[FULL]  Mon[INC1]  Tue[INC2]  Wed[INC3]  Thu[INC4]
           (phu thuoc FULL)  (phu thuoc INC1)  (phu thuoc INC2)  (phu thuoc INC3)

DIFFERENTIAL (chi copy thay doi tu lan FULL GAN NHAT):
Sun[FULL]  Mon[DIFF1]  Tue[DIFF2]  Wed[DIFF3]  Thu[DIFF4]
           (tat ca DIFF deu chi phu thuoc FULL, khong phu thuoc nhau)
```

Đọc sơ đồ: chuỗi Incremental tạo thành một **dây chuyền phụ thuộc tuyến tính** — muốn restore đến Thứ Năm cần Full + INC1 + INC2 + INC3 + INC4 theo đúng thứ tự, một mắt xích hỏng là toàn bộ chuỗi từ đó trở đi vô dụng. Differential không có vấn đề này vì mỗi bản chỉ phụ thuộc trực tiếp vào Full gần nhất — restore chỉ cần đúng 2 file (Full + Differential mới nhất), đơn giản và an toàn hơn, đổi lại dung lượng tăng dần theo thời gian giữa 2 lần Full.

## Sơ đồ 3: Cơ chế `rsync --link-dest` (incremental tiết kiệm dung lượng, restore đơn giản)

```
+-------------------------------------------------------------+
| backup-2026-07-10/  (FULL - moi file la ban sao that)       |
+-------------------------------------------------------------+
        |
        v
+-------------------------------------------------------------+
| backup-2026-07-11/  (file KHONG doi -> hard link toi 07-10) |
+-------------------------------------------------------------+
        |
        v
+-------------------------------------------------------------+
| backup-2026-07-11/  (file CO doi -> ban sao that MOI)       |
+-------------------------------------------------------------+
```

Đọc sơ đồ: `rsync --link-dest=<bản backup trước>` tạo **hard link** (Module 06) cho những file không thay đổi thay vì copy lại — về mặt filesystem, hard link không tốn thêm dung lượng đáng kể (chỉ thêm 1 entry trỏ tới cùng inode). Kết quả: mỗi thư mục backup **trông như một bản Full đầy đủ** (có thể `cd` vào và thấy toàn bộ cây thư mục, restore chỉ cần copy nguyên thư mục đó) nhưng dung lượng thực tế trên đĩa chỉ tăng theo phần dữ liệu thay đổi — kết hợp ưu điểm của cả Full (restore đơn giản) và Incremental (tiết kiệm dung lượng).

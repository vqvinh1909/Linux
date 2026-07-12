---
title: "03 - Architecture"
module: 20
tags: [linux, sysadmin, module-20, architecture, diagram]
---

# 03 — Kiến trúc & Sơ đồ

## Sơ đồ 1: Phân lớp PV → VG → LV

```
+---------------+  +---------------+  +---------------+
| PV: /dev/sdb1 |  | PV: /dev/sdc1 |  | PV: /dev/sdd1 |
+---------------+  +---------------+  +---------------+
                           |  (gop nhieu PV thanh 1 VG)
                           v
+-----------------------------------------------------+
|                Volume Group: vg_data                |
+-----------------------------------------------------+
                           |  (cat VG thanh nhieu LV)
                           v
+------------------+  +------------------+  +----------------------+
| LV: lv_web (50G) |  | LV: lv_db (100G) |  | LV: lv_backup (200G) |
+------------------+  +------------------+  +----------------------+
```

Đọc sơ đồ: ba PV từ ba ổ đĩa vật lý **khác nhau** được gộp thành một VG duy nhất — từ góc nhìn của VG, ranh giới vật lý giữa `/dev/sdb1`, `/dev/sdc1`, `/dev/sdd1` không còn tồn tại, chỉ còn một pool dung lượng logic. Ba LV cắt ra từ VG này có thể có dữ liệu **trải trên nhiều ổ đĩa vật lý cùng lúc** mà filesystem/ứng dụng hoàn toàn không cần biết — đây chính là nguồn gốc của khả năng mở rộng linh hoạt.

## Sơ đồ 2: Cơ chế Snapshot Copy-on-Write

```
+-------------------------------------------------------------------------------------+
|              Tao snapshot: chi ghi nhan metadata, CHUA copy du lieu nao             |
+-------------------------------------------------------------------------------------+
                                          |
                                          v
+-------------------------------------------------------------------------------------+
|                        LV goc nhan yeu cau ghi de vao block X                       |
+-------------------------------------------------------------------------------------+
                                          |
                                          v
+-------------------------------------------------------------------------------------+
|     TRUOC KHI ghi de, block X (du lieu cu) duoc copy sang vung CoW cua snapshot     |
+-------------------------------------------------------------------------------------+
                                          |
                                          v
+-------------------------------------------------------------------------------------+
|                       Ghi du lieu MOI vao block X tren LV goc                       |
+-------------------------------------------------------------------------------------+
                                          |
                                          v
+-------------------------------------------------------------------------------------+
| Doc tu LV goc -> thay du lieu MOI. Doc tu snapshot -> thay du lieu CU (tu vung CoW) |
+-------------------------------------------------------------------------------------+
```

Đọc sơ đồ: chi phí thực sự của snapshot **không nằm ở lúc tạo** (gần như tức thời, chỉ ghi metadata) mà nằm ở **mỗi lần ghi đè** diễn ra sau đó trên LV gốc — mỗi lần ghi đè một block chưa từng đổi kể từ lúc tạo snapshot sẽ kích hoạt một thao tác copy bổ sung. Nếu LV gốc là một database ghi liên tục, giữ snapshot tồn tại quá lâu có thể ảnh hưởng đáng kể hiệu năng ghi và làm đầy nhanh vùng CoW.

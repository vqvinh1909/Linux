---
title: "04 - Commands"
module: 20
tags: [linux, sysadmin, module-20, commands]
---

# 04 — Lệnh: pvcreate, vgcreate, lvcreate, resize, snapshot

## Tạo PV → VG → LV

```bash
sudo pvcreate /dev/sdb1 /dev/sdc1 /dev/sdd1     # dang ky 3 partition thanh PV
sudo pvdisplay                                     # xem chi tiet cac PV

sudo vgcreate vg_data /dev/sdb1 /dev/sdc1 /dev/sdd1    # gop thanh 1 VG
sudo vgdisplay vg_data                                    # xem tong dung luong VG

sudo lvcreate -L 50G -n lv_web vg_data          # tao LV 50GB
sudo lvcreate -l 100%FREE -n lv_backup vg_data    # tao LV dung HET dung luong con lai
sudo lvdisplay /dev/vg_data/lv_web                  # xem chi tiet LV

sudo mkfs.ext4 /dev/vg_data/lv_web
sudo mkdir -p /mnt/web
sudo mount /dev/vg_data/lv_web /mnt/web
```

## Mở rộng LV đang dùng (online, không downtime)

```bash
sudo vgdisplay vg_data | grep Free           # xac nhan VG con du dung luong trong
sudo lvextend -L +20G /dev/vg_data/lv_web       # them 20GB vao LV (BUOC 1)

# BUOC 2 - BAT BUOC: bao filesystem nhan biet khong gian moi
sudo resize2fs /dev/vg_data/lv_web                # cho ext4
sudo xfs_growfs /mnt/web                            # cho XFS (luu y: dung MOUNT POINT, khong phai device)

df -h /mnt/web       # xac nhan dung luong da tang
```

> [!warning] Quên bước 2 là lỗi phổ biến nhất
> `lvextend` chỉ mở rộng **logical volume**, filesystem bên trong vẫn "tưởng" mình có kích thước cũ cho tới khi chạy `resize2fs`/`xfs_growfs`. Nhiều người dừng lại sau `lvextend`, thấy `df -h` chưa đổi rồi tưởng lệnh không hoạt động.

## Snapshot

```bash
sudo lvcreate -L 5G -s -n lv_web_snap /dev/vg_data/lv_web    # tao snapshot 5GB (vung CoW)
sudo lvdisplay /dev/vg_data/lv_web_snap                         # xem trang thai, % dung luong da dung

# Neu can khoi phuc tu snapshot:
sudo umount /mnt/web
sudo lvconvert --merge /dev/vg_data/lv_web_snap    # gop snapshot NGUOC lai LV goc (khoi phuc)
```

**Best Practice:** luôn giám sát `% Snap Used` bằng `lvdisplay` hoặc `lvs` khi snapshot còn tồn tại — nếu vùng CoW gần đầy, snapshot sắp bị vô hiệu hóa (invalid), mất khả năng khôi phục.

## Thu nhỏ LV (chỉ ext4, thứ tự BẮT BUỘC)

```bash
sudo umount /mnt/data
sudo e2fsck -f /dev/vg_data/lv_data           # BAT BUOC kiem tra truoc khi resize
sudo resize2fs /dev/vg_data/lv_data 30G          # THU NHO filesystem TRUOC
sudo lvreduce -L 30G /dev/vg_data/lv_data           # roi moi thu nho LV
```

> [!danger] Sai thứ tự khi thu nhỏ = mất dữ liệu
> Phải thu nhỏ **filesystem trước**, `lvreduce` **sau** — làm ngược lại (cắt LV trước khi filesystem kịp co lại) sẽ cắt mất phần dữ liệu đang nằm trong vùng bị xóa, không thể khôi phục.

## Lệnh xem tổng quan nhanh

```bash
sudo pvs      # tom tat moi PV
sudo vgs        # tom tat moi VG
sudo lvs          # tom tat moi LV
```

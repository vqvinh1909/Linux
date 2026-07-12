---
title: "05 - Labs"
module: 20
tags: [linux, sysadmin, module-20, labs]
---

# 05 — Labs

## Chuẩn bị

Thêm 3 ổ đĩa ảo nhỏ (2GB mỗi ổ) vào VM `backup01` qua Vagrantfile (tham khảo Module 02), khởi động lại.

```bash
lsblk       # xac nhan thay /dev/sdb, /dev/sdc, /dev/sdd moi
```

## Lab 1 (Beginner): Tạo PV và VG

```bash
sudo pvcreate /dev/sdb /dev/sdc /dev/sdd
sudo vgcreate vg_lab /dev/sdb /dev/sdc /dev/sdd
sudo vgdisplay vg_lab
```

## Lab 2 (Beginner): Tạo LV và mount

```bash
sudo lvcreate -L 3G -n lv_test vg_lab
sudo mkfs.ext4 /dev/vg_lab/lv_test
sudo mkdir -p /mnt/test
sudo mount /dev/vg_lab/lv_test /mnt/test
df -h /mnt/test
```

## Lab 3 (Intermediate): Mở rộng LV đang dùng, có dữ liệu

```bash
echo "du lieu quan trong" | sudo tee /mnt/test/file.txt
sudo lvextend -L +2G /dev/vg_lab/lv_test
sudo resize2fs /dev/vg_lab/lv_test
df -h /mnt/test
cat /mnt/test/file.txt      # xac nhan du lieu VAN CON nguyen ven
```

## Lab 4 (Intermediate): Snapshot và khôi phục

```bash
sudo lvcreate -L 1G -s -n lv_test_snap /dev/vg_lab/lv_test
echo "du lieu THEM SAU khi tao snapshot" | sudo tee -a /mnt/test/file.txt
cat /mnt/test/file.txt          # co ca 2 dong

sudo umount /mnt/test
sudo lvconvert --merge /dev/vg_lab/lv_test_snap    # khoi phuc ve trang thai luc tao snapshot
sudo mount /dev/vg_lab/lv_test /mnt/test
cat /mnt/test/file.txt          # chi con dong DAU TIEN
```

## Lab 5 (Mini Project — Advanced): Mở rộng dung lượng khẩn cấp cho database production

Kịch bản: `db01` sắp hết dung lượng đĩa, cần mở rộng ngay **không được downtime** vì database đang phục vụ traffic thật.

```bash
# Buoc 1: xac nhan VG con du dung luong
sudo vgs vg_data

# Neu VG khong con du, them 1 disk vat ly moi TRUOC
sudo pvcreate /dev/sde
sudo vgextend vg_data /dev/sde

# Buoc 2: mo rong LV va filesystem, KHONG unmount, KHONG dung service
sudo lvextend -L +10G /dev/vg_data/lv_db
sudo xfs_growfs /var/lib/postgresql       # gia su XFS

# Buoc 3: xac nhan
df -h /var/lib/postgresql
sudo systemctl status postgresql          # xac nhan service KHONG he bi gian doan
```

Câu hỏi tự kiểm: vì sao thao tác này an toàn để thực hiện ngay cả khi database đang nhận write liên tục? Yếu tố nào của kiến trúc LVM khiến điều này khả thi (liên hệ [[03-Architecture]])?

## Lab 6 (Enterprise)

> [!note] Ghi chú phạm vi
> Lab 5 ở trên chính là kịch bản Enterprise thực tế phổ biến nhất của LVM — mở rộng dung lượng khẩn cấp cho hệ thống production không thể chấp nhận downtime. Đây là lý do LVM (hoặc tương đương ZFS/Btrfs) gần như là yêu cầu bắt buộc cho mọi server production nghiêm túc, thay vì dùng partition thô như Module 19.

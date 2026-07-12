---
title: "05 - Labs"
module: 21
tags: [linux, sysadmin, module-21, labs]
---

# 05 — Labs

## Chuẩn bị

Thêm 4 ổ đĩa ảo nhỏ (1GB mỗi ổ) vào VM `backup01`, khởi động lại, xác nhận bằng `lsblk`.

## Lab 1 (Beginner): Tạo RAID 1 (mirror)

```bash
sudo mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/sdb /dev/sdc
cat /proc/mdstat
sudo mkfs.ext4 /dev/md0
sudo mkdir -p /mnt/md0
sudo mount /dev/md0 /mnt/md0
```

## Lab 2 (Intermediate): Tạo RAID 5, ghi dữ liệu, mô phỏng hỏng ổ

```bash
sudo mdadm --create /dev/md1 --level=5 --raid-devices=3 /dev/sdd /dev/sde /dev/sdf
sudo mkfs.xfs /dev/md1
sudo mkdir -p /mnt/md1 && sudo mount /dev/md1 /mnt/md1
echo "du lieu quan trong" | sudo tee /mnt/md1/test.txt

# Mo phong 1 o hong
sudo mdadm /dev/md1 --fail /dev/sdd
cat /proc/mdstat                    # xac nhan trang thai "degraded"
cat /mnt/md1/test.txt                  # du lieu VAN doc duoc (tinh tu parity)
```

## Lab 3 (Intermediate): Khôi phục sau khi thay ổ

```bash
sudo mdadm /dev/md1 --remove /dev/sdd
sudo mdadm /dev/md1 --add /dev/sdd          # gia lap thay o moi
watch cat /proc/mdstat                        # theo doi rebuild den 100%
```

## Lab 4 (Beginner): Tạo và kích hoạt swap file

```bash
sudo fallocate -l 1G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
free -h                                          # xac nhan swap tang them 1G
sudo sysctl vm.swappiness=10
```

## Lab 5 (Intermediate): Thiết lập quota trên ext4

```bash
sudo mount -o remount,usrquota,grpquota /home
sudo quotacheck -cug /home
sudo quotaon /home
sudo edquota -u <ten_user_lab>                  # dat soft/hard limit nho de test
# Thu ghi vuot qua hard limit, xac nhan bi tu choi
sudo repquota /home
```

## Lab 6 (Mini Project — Advanced): Kết hợp RAID + LVM cho file server

Kịch bản: `backup01` cần một volume vừa chịu lỗi ổ đĩa (RAID) vừa linh hoạt mở rộng dung lượng sau này (LVM) — mô hình phổ biến trong doanh nghiệp.

```bash
# Buoc 1: tao RAID 5 lam PV
sudo mdadm --create /dev/md2 --level=5 --raid-devices=3 /dev/sdg /dev/sdh /dev/sdi
sudo pvcreate /dev/md2
sudo vgcreate vg_fileserver /dev/md2
sudo lvcreate -L 2G -n lv_share vg_fileserver
sudo mkfs.xfs /dev/vg_fileserver/lv_share
sudo mkdir -p /srv/share && sudo mount /dev/vg_fileserver/lv_share /srv/share
```

Câu hỏi tự kiểm: vì sao đặt RAID **dưới** LVM (RAID trước, LVM sau) là thứ tự đúng, chứ không phải ngược lại?

## Lab 7 (Enterprise)

> [!note] Ghi chú phạm vi
> Lab 6 chính là kiến trúc lưu trữ tiêu chuẩn cho file server doanh nghiệp: RAID bảo vệ khỏi lỗi ổ đĩa vật lý, LVM phía trên cho phép mở rộng dung lượng linh hoạt mà không cần thay đổi cấu trúc RAID bên dưới. Kết hợp thêm quota (Lab 5) trên volume này để giới hạn dung lượng theo phòng ban — hoàn chỉnh một file server production thực tế.

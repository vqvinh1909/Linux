---
title: "04 - Commands"
module: 21
tags: [linux, sysadmin, module-21, commands]
---

# 04 — Lệnh: mdadm, swap, quota

## RAID với `mdadm`

```bash
sudo mdadm --create /dev/md0 --level=5 --raid-devices=4 /dev/sdb /dev/sdc /dev/sdd /dev/sde
cat /proc/mdstat                              # xem trang thai mang RAID (dang sync/degraded/clean)
sudo mdadm --detail /dev/md0                    # chi tiet day du: level, so o, trang thai tung o

sudo mkfs.xfs /dev/md0
sudo mkdir -p /mnt/raid5
sudo mount /dev/md0 /mnt/raid5
```

**Lưu lại cấu hình để tự động lắp ráp khi khởi động lại:**

```bash
sudo mdadm --detail --scan | sudo tee -a /etc/mdadm/mdadm.conf
sudo update-initramfs -u          # Debian/Ubuntu
```

**Giám sát và khôi phục khi 1 ổ hỏng:**

```bash
cat /proc/mdstat                              # xac nhan trang thai "degraded", o nao bi [F] (failed)
sudo mdadm /dev/md0 --fail /dev/sdc --remove /dev/sdc    # go o hong ra khoi mang (neu chua tu dong)
sudo mdadm /dev/md0 --add /dev/sdf                          # them o moi thay the
cat /proc/mdstat                              # theo doi qua trinh rebuild (% hoan tat)
```

> [!warning] Rebuild tải nặng lên các ổ còn lại
> Trong lúc rebuild, mọi ổ còn sống trong mảng bị đọc liên tục để tính lại dữ liệu — đây là giai đoạn rủi ro nhất (nếu một ổ khác hỏng lúc này, dữ liệu có thể mất hoàn toàn với RAID 5). Nên lên lịch rebuild vào giờ thấp điểm và giám sát chặt.

## Swap

```bash
# Tao swap file 2GB
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile                # BAT BUOC - swap file khong duoc de quyen doc cho user khac
sudo mkswap /swapfile
sudo swapon /swapfile
swapon --show                              # xac nhan swap dang active

# Ghi vao /etc/fstab de swap tu dong bat khi boot
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

**Điều chỉnh `swappiness`:**

```bash
cat /proc/sys/vm/swappiness              # xem gia tri hien tai (mac dinh 60)
sudo sysctl vm.swappiness=10                # doi tam thoi (mat khi reboot)

# Doi vinh vien
echo 'vm.swappiness=10' | sudo tee -a /etc/sysctl.conf
sudo sysctl -p                              # ap dung ngay khong can reboot
```

## Disk Quota

### ext4

```bash
# 1. Mount voi option usrquota,grpquota (hoac them vao /etc/fstab)
sudo mount -o remount,usrquota,grpquota /home

# 2. Tao file quota va quet du lieu hien co
sudo quotacheck -cug /home
sudo quotaon /home

# 3. Thiet lap gioi han cho user
sudo edquota -u vinh                        # mo editor, nhap soft/hard limit (blocks, inodes)

# 4. Xem bao cao
sudo repquota /home
```

### XFS

```bash
# 1. Mount voi option uquota/gquota/pquota (thuong can them vao /etc/fstab va mount lai tu dau)
sudo mount -o remount,uquota,gquota /data

# 2. Thiet lap gioi han qua xfs_quota (khong dung edquota/quotacheck)
sudo xfs_quota -x -c 'limit bsoft=5g bhard=6g vinh' /data

# 3. Xem bao cao
sudo xfs_quota -x -c 'report -u' /data
```

> [!note] Project Quota (chỉ có trên XFS)
> ```bash
> sudo xfs_quota -x -c 'project -s -p /data/project1 100' /data
> sudo xfs_quota -x -c 'limit -p bhard=50g 100' /data
> ```
> Giới hạn dung lượng theo thư mục `/data/project1`, không phụ thuộc user/group nào sở hữu file bên trong.

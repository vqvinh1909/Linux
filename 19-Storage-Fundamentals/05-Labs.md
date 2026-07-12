---
title: "05 - Labs"
module: 19
tags: [linux, sysadmin, module-19, labs]
---

# 05 — Labs

## Lab 1 (Beginner): Khảo sát cấu trúc storage hiện tại

```bash
lsblk -f
df -hT
sudo fdisk -l
```

## Lab 2 (Beginner): Thêm ổ đĩa mới vào VM, tạo partition

Trong Vagrantfile (tham khảo Module 02), thêm một ổ đĩa phụ 5GB cho `backup01`, sau đó:

```bash
sudo fdisk -l                      # xac dinh ten disk moi (vd /dev/sdb)
sudo parted /dev/sdb mklabel gpt
sudo parted /dev/sdb mkpart primary ext4 0% 100%
lsblk
```

## Lab 3 (Intermediate): Format và mount tạm thời

```bash
sudo mkfs.ext4 -L backup-disk /dev/sdb1
sudo mkdir -p /mnt/backup
sudo mount /dev/sdb1 /mnt/backup
df -hT | grep backup
echo "test" | sudo tee /mnt/backup/test.txt
sudo umount /mnt/backup
```

## Lab 4 (Intermediate): Mount bền vững qua `/etc/fstab`

```bash
blkid /dev/sdb1
sudo cp /etc/fstab /etc/fstab.bak      # LUON backup truoc khi sua

echo "UUID=$(blkid -s UUID -o value /dev/sdb1)   /mnt/backup   ext4   defaults   0   2" | sudo tee -a /etc/fstab

sudo mount -a       # kiem tra TRUOC khi reboot
df -hT | grep backup
```

Câu hỏi tự kiểm: nếu `mount -a` báo lỗi, bạn nên làm gì trước khi reboot? Vì sao bước backup `/etc/fstab.bak` ở trên là bắt buộc, không phải tùy chọn?

## Lab 5 (Mini Project — Advanced): Giám sát và xử lý filesystem gần đầy

Kịch bản: `/var/log` trên `web01` đang gần đầy, cần xác định nguyên nhân và xử lý.

```bash
df -h /var/log
du -sh /var/log/* | sort -rh | head -10       # top 10 thu muc con chiem nhieu dung luong nhat

# Neu la log cu chua don don:
sudo journalctl --vacuum-size=200M              # (lien he Module 14)
sudo find /var/log -name "*.log.*.gz" -mtime +90 -delete
```

Câu hỏi tự kiểm: nếu phát hiện `/var/log` đầy do một file log đơn lẻ đang bị một tiến trình ghi liên tục không dừng, `du`/`df` sẽ giúp bạn phát hiện điều gì khác nhau về cách tiếp cận xử lý so với nhiều file nhỏ tích lũy?

## Lab 6 (Enterprise)

> [!note] Ghi chú phạm vi
> Lab 5 mô phỏng đúng tình huống vận hành thường gặp — dung lượng đĩa gần đầy là một trong những nguyên nhân phổ biến nhất gây sự cố production (dịch vụ crash khi không ghi được log/dữ liệu). Một quy trình đầy đủ hơn (giám sát tự động qua Zabbix, cảnh báo trước ngưỡng, tự động mở rộng dung lượng qua LVM) sẽ mở rộng ở Module 20 — LVM và các module Monitoring sau này.

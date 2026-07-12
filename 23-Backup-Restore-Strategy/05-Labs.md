---
title: "05 - Labs"
module: 23
tags: [linux, sysadmin, module-23, labs]
---

# 05 — Labs

## Lab 1 (Beginner): Backup và restore bằng `tar`

```bash
sudo tar -czf /backup/etc_test.tar.gz /etc
sudo mkdir -p /restore_test
sudo tar -xzf /backup/etc_test.tar.gz -C /restore_test/
diff -r /etc /restore_test/etc         # xac nhan khong khac biet
```

## Lab 2 (Intermediate): Script backup incremental với `rsync --link-dest`

Viết script (dựa theo [[04-Commands]]) chạy 3 ngày liên tiếp (mô phỏng bằng cách sửa biến ngày thủ công), quan sát dung lượng thực tế trên đĩa bằng `du -sh --apparent-size` so với `du -sh` thường (không tính hard link trùng).

```bash
du -sh /backup/www/2026-07-10
du -sh /backup/www/2026-07-11          # nho hon nhieu neu it file thay doi
du -sh --apparent-size /backup/www/2026-07-11    # "kich thuoc that" neu KHONG co hard link
```

## Lab 3 (Intermediate): Backup off-site qua SSH giữa `web01` và `backup01`

```bash
# Tren web01
rsync -avz -e ssh /var/www/ backup01:/backup/www_$(date +%F)/
```

## Lab 4 (Advanced): Kiểm thử restore và xác minh checksum

```bash
# Truoc su co (hoac dinh ky)
find /var/www -type f -exec sha256sum {} \; > /backup/checksums_before.txt

# Sau khi restore vao moi truong test
find /restore_test/var/www -type f -exec sha256sum {} \; > /backup/checksums_after.txt

diff /backup/checksums_before.txt /backup/checksums_after.txt   # phai KHONG co khac biet
```

## Lab 5 (Mini Project — Enterprise): Chiến lược backup 3-2-1-1-0 hoàn chỉnh cho 3 VM

Kịch bản: thiết kế và triển khai chiến lược backup cho `web01`, `db01`, `backup01` (đóng vai trò lưu trữ backup) áp dụng đầy đủ 3-2-1-1-0.

```bash
# 1. Ban sao 1 va 2: du lieu goc tren web01/db01 + backup local hang ngay
# 2. Ban sao 3: rsync dong bo tu web01/db01 sang backup01 (khac may vat ly/VM)
rsync -avz -e ssh /var/www/ backup01:/backup/web01/$(date +%F)/
rsync -avz -e ssh /var/lib/postgresql/ backup01:/backup/db01/$(date +%F)/

# 3. Ban immutable: dung chmod de mo phong (thuc te dung tinh nang immutable cua storage/cloud)
sudo chattr +i /backup/web01/2026-07-12/*        # bat co "immutable" cap filesystem (chi root moi go duoc)

# 4. Kiem thu restore + ghi log ket qua (tich hop script tu Module 22)
```

Câu hỏi tự kiểm: nếu `backup01` bị xâm nhập và attacker có quyền root, cờ `chattr +i` có thực sự bảo vệ được dữ liệu không? Vì sao giải pháp immutable storage thật sự (WORM - Write Once Read Many, hoặc object lock trên cloud) khác về bản chất so với `chattr +i`?

## Lab 6 (Enterprise)

> [!note] Ghi chú phạm vi
> Lab 5 là mô hình thu nhỏ của chiến lược backup doanh nghiệp thực tế. Trong môi trường thật, bản immutable thường dùng tính năng WORM của thiết bị lưu trữ chuyên dụng hoặc Object Lock của dịch vụ cloud storage (S3 Object Lock và tương đương) — `chattr +i` chỉ là mô phỏng ở mức lab vì root vẫn có thể gỡ được (`chattr -i`), không đạt chuẩn "immutable thật sự" chống lại chính kẻ tấn công có quyền root.

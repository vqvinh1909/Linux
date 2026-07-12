---
title: "06 - Troubleshooting"
module: 08
tags: [linux, sysadmin, module-08, troubleshooting]
---

# 06 — Troubleshooting

## Sự cố 1: "tar: Unexpected EOF in archive" — archive hỏng giữa chừng

**Nguyên nhân thường gặp:** quá trình tạo/tải archive bị ngắt giữa chừng (mất kết nối khi `scp`/`rsync`, hết dung lượng đĩa khi đang ghi, tiến trình `tar` bị kill).

**Chẩn đoán:**
```bash
tar -tvf archive.tar.gz > /dev/null    # neu loi xuat hien o day, archive that su hong
ls -lh archive.tar.gz                    # so sanh kich thuoc voi ban goc (neu biet)
```

**Khắc phục:** không có cách "sửa" archive hỏng một cách đáng tin cậy — phải tạo lại từ nguồn hoặc lấy lại bản backup nguyên vẹn. Phòng ngừa bằng cách kiểm tra mã thoát (`$?`) của lệnh `tar`/`scp`/`rsync` ngay sau khi chạy trong script.

## Sự cố 2: Hết dung lượng đĩa khi giải nén

**Triệu chứng:** `tar -xzf` hoặc `unzip` dừng giữa chừng, báo "No space left on device".

**Nguyên nhân gốc:** không kiểm tra trước dung lượng cần thiết — dữ liệu đã nén có thể **lớn hơn nhiều lần** sau khi giải nén (tỉ lệ nén thường 3-10 lần tùy loại dữ liệu).

**Chẩn đoán trước khi giải nén:**
```bash
gzip -l archive.gz          # xem kich thuoc sau khi giai nen (cot "uncompressed")
tar -tzvf archive.tar.gz | awk '{sum+=$3} END{print sum}'   # tong kich thuoc cac file trong tar.gz
df -h /duong/dan/dich        # doi chieu voi dung luong con trong
```

## Sự cố 3: Nhầm định dạng nén (dùng sai cờ giải nén)

**Triệu chứng:** `tar -xzf file.tar.xz` báo lỗi "not in gzip format" dù file có vẻ hợp lệ.

**Nguyên nhân gốc:** dùng sai cờ ứng với thuật toán nén thực tế của file — `-z` chỉ dành cho gzip, `-J` cho xz, `--zstd` cho zstd.

**Khắc phục:** GNU tar hiện đại thường tự nhận diện định dạng nén nếu bạn dùng `-a` (auto-detect theo phần mở rộng) hoặc chỉ cần `tar -xf` (không chỉ định `-z`/`-J`, để tar tự đoán) — an toàn hơn là nhớ chính xác từng cờ.

```bash
tar -xaf archive.tar.xz     # -a: tu nhan dien thuat toan nen theo duoi file
file archive.unknown         # neu khong ro dinh dang, dung 'file' de kiem tra
```

## Common Mistakes

- Nhầm `tar -cf` (chưa nén) với `tar -czf` (đã nén) rồi thắc mắc vì sao archive không nhỏ hơn dữ liệu gốc.
- Giải nén archive tải từ nguồn không tin cậy trực tiếp vào thư mục hệ thống mà không kiểm tra `-tvf` trước — rủi ro path traversal (archive chứa đường dẫn dạng `../../etc/passwd`).
- Dùng `gzip file.txt` rồi mất file gốc (vì mặc định gzip xóa file nguồn) — quên dùng `-k` khi cần giữ cả hai.
- Nén dữ liệu đã nén sẵn (ví dụ `.jpg`, `.mp4`, hoặc archive `.zip` khác) — hầu như không giảm thêm dung lượng, chỉ tốn thời gian CPU.

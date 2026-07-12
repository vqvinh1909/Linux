---
title: "04 - Commands"
module: 08
tags: [linux, sysadmin, module-08, commands]
---

# 04 — Lệnh: tar, gzip, bzip2, xz, zstd, zip

## `tar` — đóng gói (và tùy chọn nén luôn trong một lệnh)

| Tham số | Ý nghĩa |
|---|---|
| `-c` | Create — tạo archive mới |
| `-x` | Extract — giải nén |
| `-t` | List — liệt kê nội dung, không giải nén |
| `-f archive` | Chỉ định tên file archive (gần như luôn cần) |
| `-v` | Verbose — in tên từng file đang xử lý |
| `-z` | Nén/giải nén bằng gzip |
| `-j` | Nén/giải nén bằng bzip2 |
| `-J` | Nén/giải nén bằng xz |
| `--zstd` | Nén/giải nén bằng zstd (GNU tar ≥ 1.31) |
| `-C dir` | Đổi working directory trước khi thao tác (tránh giải nén sai chỗ) |
| `-p` | Giữ nguyên permission (quan trọng khi backup) |

```bash
tar -czvf backup.tar.gz /etc/nginx           # dong goi + nen gzip
tar -cJvf backup.tar.xz /etc/nginx           # dong goi + nen xz
tar --zstd -cvf backup.tar.zst /etc/nginx    # dong goi + nen zstd
tar -tvf backup.tar.gz                        # xem noi dung, KHONG giai nen
tar -xzvf backup.tar.gz -C /restore           # giai nen vao thu muc chi dinh
```

**Best Practice:** luôn `tar -tvf` kiểm tra nội dung archive trước khi `-x` giải nén vào một thư mục production — tránh ghi đè nhầm file do archive có cấu trúc đường dẫn không như kỳ vọng.

## `gzip` / `gunzip`

```bash
gzip file.txt          # nen, tao file.txt.gz, XOA file goc
gzip -k file.txt        # nen nhung GIU file goc (-k = keep)
gunzip file.txt.gz      # giai nen, xoa file .gz
gzip -9 file.txt         # muc nen cao nhat (cham hon, nen tot hon)
zcat file.txt.gz         # xem noi dung ma khong can giai nen ra file
```

## `xz` / `unxz`

```bash
xz file.txt              # nen, tao file.txt.xz, xoa file goc
xz -k file.txt            # nen nhung giu file goc
unxz file.txt.xz          # giai nen
xz -9 -T0 file.txt         # muc nen cao nhat, -T0 = dung tat ca CPU core
```

## `zstd` / `unzstd`

```bash
zstd file.txt               # nen, tao file.txt.zst
zstd -k file.txt              # giu file goc
zstd -d file.txt.zst          # giai nen (hoac dung unzstd)
zstd -19 file.txt              # muc nen cao (toi da 22, cang cao cang cham)
zstd --long=27 file.txt         # che do nen "long-distance matching" cho file rat lon
```

## `zip` / `unzip` — tương thích Windows

```bash
zip -r archive.zip /path/to/dir      # nen + dong goi mot buoc (khac tar)
unzip archive.zip -d /restore         # giai nen vao thu muc chi dinh
unzip -l archive.zip                   # liet ke noi dung, khong giai nen
```

**Lưu ý khác biệt:** `zip` tự làm cả hai việc archiving + compression trong một lệnh (nén từng file riêng lẻ bên trong), không tách hai bước như `tar` + gzip/xz/zstd — xem so sánh chi tiết ở [[03-Architecture]].

## Ưu điểm và Nhược điểm: kết hợp `tar` một lệnh vs hai lệnh riêng

| Cách làm | Ưu điểm | Nhược điểm |
|---|---|---|
| `tar -czf` (một lệnh) | Ngắn gọn, quen thuộc, đủ dùng hầu hết trường hợp | Khó tùy biến sâu tham số riêng của thuật toán nén |
| `tar -cf \| zstd` (hai lệnh, pipe) | Tùy biến đầy đủ tham số nén (mức nén, số luồng...) | Dài dòng hơn, cần hiểu rõ pipe |

```bash
tar -cf - /etc/nginx | zstd -19 -T0 -o backup.tar.zst   # tach rieng de tuy bien muc nen
```

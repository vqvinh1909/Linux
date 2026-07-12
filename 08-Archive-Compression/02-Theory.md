---
title: "02 - Theory"
module: 08
tags: [linux, sysadmin, module-08, theory, compression]
---

# 02 — Lý thuyết: Archiving vs Compression

## Archiving vs Compression — hai việc khác nhau

**Archiving** (đóng gói) là gộp nhiều file/thư mục thành **một file duy nhất**, giữ nguyên cấu trúc thư mục, permission, owner, timestamp — không nhất thiết làm giảm dung lượng. **Compression** (nén) là áp dụng thuật toán giảm dung lượng dữ liệu, có thể áp dụng cho một file đơn lẻ hoặc cho archive vừa tạo ra.

`tar` (Tape Archive — tên gọi có nguồn gốc từ thời lưu trữ trên băng từ) tự thân **chỉ làm archiving**. Khi bạn thấy lệnh `tar -czf`, cờ `-z` mới là phần thực hiện nén (gọi `gzip` bên trong), `tar` chỉ đóng gói. Đây là lý do một file `.tar` (chưa nén) có thể lớn hơn tổng dung lượng gốc một chút (do thêm header/metadata) trong khi `.tar.gz` mới thực sự nhỏ hơn.

## So sánh các thuật toán nén

| Thuật toán | Tốc độ nén | Tỉ lệ nén | CPU/RAM dùng | Đuôi file phổ biến |
|---|---|---|---|---|
| `gzip` | Nhanh | Trung bình | Thấp | `.gz` |
| `bzip2` | Chậm hơn gzip | Tốt hơn gzip | Trung bình | `.bz2` |
| `xz` (LZMA2) | Chậm nhất | Tốt nhất (file nhỏ nhất) | Cao (đặc biệt ở mức nén cao) | `.xz` |
| `zstd` (Zstandard) | Rất nhanh, hỗ trợ đa luồng gốc | Gần bằng xz ở mức cao, vượt trội gzip cùng thời gian | Thấp-trung bình, tối ưu tốt cho phần cứng đa nhân | `.zst` |

> [!note] Cập nhật xu hướng (07/2026)
> `zstd` hiện là lựa chọn cân bằng tốc độ/tỉ lệ nén được khuyến nghị cho phần lớn workload server hiện đại — Fedora, Ubuntu, Arch đã dùng zstd làm định dạng nén gói mặc định. GNU tar hỗ trợ `--zstd` gốc từ bản 1.31 trở đi. Quy tắc chọn nhanh: `gzip` khi cần tương thích rộng nhất và tốc độ là ưu tiên; `xz` khi cần file nhỏ nhất và có thời gian chờ; `zstd` khi cần cân bằng cả hai, đặc biệt trên máy nhiều nhân; `zip` chỉ khi người nhận dùng Windows và cần tính tương thích.

## Nguyên lý nén không mất dữ liệu (Lossless Compression)

Cả bốn thuật toán trên đều là **lossless** (không mất dữ liệu) — giải nén ra đúng 100% dữ liệu gốc, khác với nén ảnh/video (JPEG, H.264) chấp nhận mất một phần dữ liệu để đổi lấy dung lượng nhỏ hơn nhiều. Cơ chế chung: tìm và loại bỏ **tính dư thừa** (redundancy) trong dữ liệu — ví dụ chuỗi ký tự lặp lại được thay bằng một tham chiếu ngắn hơn (kỹ thuật LZ77/LZ78 là nền tảng của cả gzip, xz, zstd).

## Ưu điểm và Nhược điểm

| Thuật toán | Ưu điểm | Nhược điểm |
|---|---|---|
| `gzip` | Có mặt trên mọi hệ thống Unix, nhanh, đơn giản | Tỉ lệ nén kém nhất trong nhóm |
| `bzip2` | Tỉ lệ nén tốt hơn gzip đáng kể | Chậm, hiện ít được ưu tiên vì zstd vượt trội cả tốc độ lẫn tỉ lệ nén ở hầu hết trường hợp |
| `xz` | Tỉ lệ nén tốt nhất, file nhỏ nhất | Chậm nhất, tốn nhiều CPU/RAM khi nén ở mức cao |
| `zstd` | Cân bằng tốc độ/tỉ lệ nén tốt nhất, hỗ trợ đa luồng | Là công nghệ mới hơn (từ Facebook, 2016), một số hệ thống cũ chưa có sẵn công cụ giải nén |

## FAQ

**Hỏi: Vì sao file `.tar` chưa nén (`-cf`) đôi khi lớn hơn tổng dung lượng các file gốc cộng lại?**
Trả lời: Vì `tar` thêm header metadata (tên file, permission, owner, timestamp...) cho mỗi file, và làm tròn kích thước theo block (mặc định 512 byte) — với nhiều file nhỏ, phần overhead này có thể đáng kể.

---
title: "02 - Theory"
module: 07
tags: [linux, sysadmin, module-07, theory, regex]
---

# 02 — Lý thuyết: Regex, Stream Editing, Field Processing

## Regular Expression (Regex) — nền tảng của mọi công cụ trong module này

Regex là một mẫu (pattern) mô tả tập hợp chuỗi ký tự. `grep`, `sed`, `awk` đều dùng một **regex engine** để so khớp từng dòng với mẫu — hiểu regex là hiểu chung cho cả ba lệnh, không phải học riêng cú pháp từng lệnh.

| Ký hiệu | Ý nghĩa |
|---|---|
| `.` | Bất kỳ một ký tự nào |
| `*` | Ký tự đứng trước lặp lại 0 lần trở lên |
| `^` | Đầu dòng |
| `$` | Cuối dòng |
| `[abc]` | Một trong các ký tự trong ngoặc |
| `[^abc]` | Ký tự KHÔNG nằm trong ngoặc |
| `\{n,m\}` (BRE) / `{n,m}` (ERE) | Lặp lại từ n đến m lần |

### BRE vs ERE (Basic vs Extended Regular Expression)

POSIX định nghĩa hai "phương ngữ" regex khác nhau về việc ký tự nào cần escape:

| Đặc điểm | BRE (Basic) | ERE (Extended) |
|---|---|---|
| Ký tự đặc biệt `+ ? | ( ) {}` | Phải escape bằng `\` để có ý nghĩa đặc biệt | Có ý nghĩa đặc biệt trực tiếp, không cần escape |
| Lệnh dùng mặc định | `grep`, `sed` (không có `-E`) | `grep -E` (hay lệnh `egrep`), `sed -E`, `awk` |
| Ví dụ "một hoặc nhiều a" | `grep 'a\+' ` | `grep -E 'a+'` |

**Best Practice:** khi không chắc BRE hay ERE, luôn thêm `-E` (Extended) để dùng cú pháp trực quan hơn (`+`, `?`, `|`, `()` không cần escape) — đây cũng là cú pháp AWK dùng mặc định.

### GNU extension: PCRE

`grep -P` bật chế độ Perl-Compatible Regular Expression (PCRE), hỗ trợ cú pháp nâng cao như lookahead `(?=...)`, lookbehind `(?<=...)` — không phải tiêu chuẩn POSIX, chỉ có ở GNU grep, không đảm bảo tương thích trên mọi Unix (ví dụ BSD grep không hỗ trợ).

## Stream Editing (`sed`) — mô hình pattern space

`sed` không đọc toàn bộ file vào bộ nhớ; nó xử lý **từng dòng một** theo một chu trình lặp cố định (xem sơ đồ ở [[03-Architecture]]): đọc dòng vào vùng nhớ tạm gọi là **pattern space**, áp dụng các lệnh sed (thường là `s/tìm/thay/`), rồi in pattern space ra stdout, sau đó lặp lại cho dòng kế tiếp. Đây chính là lý do `sed` xử lý được file dung lượng khổng lồ mà không tốn nhiều RAM — khác biệt quan trọng so với việc mở file bằng editor thông thường.

`sed` còn có **hold space** — một vùng nhớ phụ để tạm giữ dữ liệu qua nhiều dòng (dùng cho các thao tác nâng cao như đảo ngược file `tac`-style), nhưng phần lớn công việc sysadmin hàng ngày chỉ cần pattern space và lệnh `s///`.

## Field-based Processing (`awk`) — xử lý theo cột

Khác `grep`/`sed` coi mỗi dòng là một chuỗi nguyên khối, `awk` tự động tách mỗi dòng thành các **field** (mặc định phân tách bằng khoảng trắng/tab, biến `$1`, `$2`... `$0` = toàn bộ dòng) — phù hợp với dữ liệu có cấu trúc dạng bảng/log theo cột (ví dụ log Nginx, output của `ps`, `/etc/passwd` phân tách bằng `:`).

`awk` là một ngôn ngữ lập trình đầy đủ (biến, điều kiện, vòng lặp, hàm), không chỉ là một lệnh lọc — có khối `BEGIN{}` chạy trước khi đọc dòng đầu tiên, khối chính chạy cho mỗi dòng, và khối `END{}` chạy sau dòng cuối cùng (dùng để tổng hợp kết quả, ví dụ tính tổng).

## Ưu điểm và Nhược điểm: `grep` vs `sed` vs `awk`

| Tiêu chí | `grep` | `sed` | `awk` |
|---|---|---|---|
| Mục đích chính | Lọc dòng khớp pattern | Tìm-thay-thế theo dòng | Xử lý dữ liệu theo field/cột, tính toán |
| Độ phức tạp cú pháp | Thấp | Trung bình | Cao (gần như ngôn ngữ lập trình) |
| Sửa nội dung file | Không (chỉ lọc, trừ dùng cùng redirect) | Có (`-i` sửa tại chỗ) | Có thể nhưng ít dùng cho mục đích này |
| Thống kê/tính toán (tổng, đếm, trung bình) | Không hỗ trợ trực tiếp | Không hỗ trợ trực tiếp | Hỗ trợ tốt (biến, `BEGIN/END`) |
| Khi nào dùng | Chỉ cần biết dòng nào khớp | Chỉ cần thay thế/xóa theo mẫu | Cần trích xuất cột, tính toán, định dạng lại output |

## FAQ

**Hỏi: Vì sao cùng một pattern `a+` chạy được với `grep -E` nhưng lỗi với `grep` thường?**
Trả lời: Vì `grep` mặc định dùng BRE, nơi `+` chỉ là ký tự thường (không có ý nghĩa "một hoặc nhiều"); phải escape thành `a\+` trong BRE, hoặc chuyển sang ERE bằng `-E` để `+` có ý nghĩa đặc biệt trực tiếp.

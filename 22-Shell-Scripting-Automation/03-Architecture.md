---
title: "03 - Architecture"
module: 22
tags: [linux, sysadmin, module-22, architecture, diagram]
---

# 03 — Kiến trúc & Sơ đồ

## Sơ đồ 1: Luồng thực thi script an toàn (set -euo pipefail + trap)

```
+------------------------------------+
| #!/usr/bin/env bash (shebang)      |
+------------------------------------+
                  |
                  v
+------------------------------------+
| set -euo pipefail                  |
+------------------------------------+
                  |
                  v
+------------------------------------+
| trap 'cleanup' EXIT                |
+------------------------------------+
                  |
                  v
+------------------------------------+
| Thuc thi cac lenh chinh cua script |
+------------------------------------+

+-------------------------+   +-------------------------+
| Thanh cong (exit 0)     |   | Loi - set -e thoat ngay |
+-------------------------+   +-------------------------+

+-------------------------------------------------------+
| trap chay cleanup() - LUON chay du thanh cong hay loi |
+-------------------------------------------------------+
```

Đọc sơ đồ: `trap` được đăng ký **trước khi** chạy logic chính, nên dù script kết thúc theo nhánh nào (thành công hoặc bị `set -e` dừng đột ngột), lệnh `cleanup()` vẫn luôn được thực thi trước khi tiến trình thoát hẳn — đây là cách đảm bảo file tạm, lock, kết nối luôn được dọn dẹp mà không cần lặp lại code dọn dẹp ở mọi nhánh lỗi.

## Sơ đồ 2: Vì sao `pipefail` quan trọng

```
+----------------------------------------------------------------------------+
| cmd_loi | grep pattern | sort                                              |
+----------------------------------------------------------------------------+
+----------------------------------------------------------------------------+
| KHONG co pipefail: exit code = exit code cua 'sort' (lenh CUOI) = 0        |
+----------------------------------------------------------------------------+
+----------------------------------------------------------------------------+
| => Bash nghi PIPELINE THANH CONG, du 'cmd_loi' that bai o dau              |
+----------------------------------------------------------------------------+

+----------------------------------------------------------------------------+
| CO 'set -o pipefail': exit code = exit code KHAC 0 dau tien trong pipeline |
+----------------------------------------------------------------------------+
+----------------------------------------------------------------------------+
| => Bash phat hien dung 'cmd_loi' that bai, script dung lai (voi set -e)    |
+----------------------------------------------------------------------------+
```

Đọc sơ đồ: mặc định, Bash chỉ quan tâm exit code của lệnh **cuối cùng** trong một pipeline (`|`) — nếu lệnh đầu tiên thất bại nhưng các lệnh sau (như `grep`, `sort`) vẫn chạy được (dù trên input rỗng/sai), pipeline vẫn báo "thành công". `set -o pipefail` sửa hành vi này, khiến lỗi ở bất kỳ đâu trong chuỗi pipeline đều được phát hiện — kết hợp với `set -e` sẽ dừng script ngay lập tức thay vì âm thầm tiếp tục với dữ liệu sai.

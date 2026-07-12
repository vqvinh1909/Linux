---
title: "02 - Theory"
module: 11
tags: [linux, sysadmin, module-11, theory, process, signal]
---

# 02 — Lý thuyết: Process, Signal, Job Control

## Vòng đời tiến trình: fork → exec

Mọi tiến trình mới trên Linux (trừ PID 1, đã học ở [[../04-Boot-Process/README|Module 04]]) được tạo qua hai bước:

1. **`fork()`** — tiến trình cha tự nhân bản thành tiến trình con **giống hệt** mình (cùng bộ nhớ, cùng file descriptor đang mở, cùng biến môi trường — thực chất dùng kỹ thuật copy-on-write để không copy vật lý ngay).
2. **`exec()`** — tiến trình con **thay thế hoàn toàn** hình ảnh bộ nhớ của mình bằng chương trình mới muốn chạy.

Đây là lý do khi bạn gõ một lệnh trong bash, shell `fork()` một bản sao của chính nó rồi bản sao đó `exec()` thành chương trình bạn gõ — PPID (Parent PID) của tiến trình mới luôn là PID của shell đã fork ra nó.

## Process State (trạng thái tiến trình)

| State (cột STAT trong `ps`) | Ý nghĩa |
|---|---|
| `R` (Running/Runnable) | Đang chạy trên CPU, hoặc đang chờ tới lượt trong hàng đợi scheduler |
| `S` (Interruptible Sleep) | Đang ngủ, chờ một sự kiện (I/O, timer, tín hiệu) — có thể bị đánh thức bởi signal |
| `D` (Uninterruptible Sleep) | Đang ngủ chờ I/O ở mức kernel, **không nhận signal** — đây là lý do `kill -9` đôi khi "không giết được" tiến trình đang ở state D |
| `T` (Stopped) | Bị tạm dừng bởi job control signal (`SIGSTOP`, `Ctrl+Z`) hoặc đang bị debugger trace |
| `Z` (Zombie) | Tiến trình đã kết thúc thực thi nhưng tiến trình cha **chưa gọi `wait()`** để nhận exit code — chỉ còn lại một entry trống trong bảng tiến trình, không tốn tài nguyên CPU/RAM |

> [!note] Vì sao `kill -9` không giết được zombie hay process D-state?
> Zombie process đã **chết thật sự** — không có gì để giết, vấn đề nằm ở tiến trình cha chưa dọn dẹp entry của nó (phải xử lý tiến trình cha, không phải zombie). Process ở D-state đang chờ I/O kernel-level và **không nhận bất kỳ signal nào**, kể cả `SIGKILL` — phải đợi I/O hoàn tất (hoặc đó là dấu hiệu của một vấn đề phần cứng/driver cần điều tra riêng).

## Foreground vs Background — Job Control

Khi chạy một lệnh trong shell tương tác, nó có thể ở một trong các trạng thái job:

| Thao tác | Ý nghĩa |
|---|---|
| `lenh &` | Chạy ngay ở **background**, shell trả lại quyền điều khiển ngay lập tức |
| `Ctrl+Z` | Tạm **dừng** (stop, state T) tiến trình foreground hiện tại, trả quyền điều khiển về shell |
| `bg` | Cho tiến trình vừa bị dừng (`Ctrl+Z`) tiếp tục chạy nhưng ở **background** |
| `fg` | Đưa một job background trở lại **foreground** |
| `jobs` | Liệt kê các job của phiên shell hiện tại |

**Vấn đề then chốt:** một job background bằng `&` vẫn là **con của shell hiện tại** — khi đóng phiên SSH (shell thoát), signal `SIGHUP` (Hang Up) được gửi tới mọi tiến trình con, thường khiến chúng bị kết thúc theo. `nohup` (No Hang Up) hoặc `disown` giải quyết vấn đề này bằng cách khiến tiến trình con bỏ qua `SIGHUP`.

## Signal — cơ chế giao tiếp giữa tiến trình

Signal là một tín hiệu ngắt bất đồng bộ gửi tới tiến trình, yêu cầu nó phản ứng theo một cách nào đó. Tiến trình nhận signal có thể: xử lý theo hành vi mặc định, tự định nghĩa handler riêng (`trap` trong shell script), hoặc bỏ qua (một số signal không thể bỏ qua).

| Signal | Số hiệu | Ý nghĩa | Có thể bắt/bỏ qua? |
|---|---|---|---|
| `SIGHUP` | 1 | Hang up — thường dùng để yêu cầu tiến trình **nạp lại cấu hình** (nhiều daemon override ý nghĩa gốc) | Có |
| `SIGINT` | 2 | Interrupt — gửi khi nhấn `Ctrl+C` | Có |
| `SIGKILL` | 9 | Buộc kết thúc ngay lập tức, kernel thực hiện trực tiếp | **Không** — không thể bắt, chặn, hay bỏ qua |
| `SIGTERM` | 15 | Yêu cầu kết thúc "lịch sự" (graceful) — tiến trình có cơ hội dọn dẹp trước khi thoát | Có |
| `SIGSTOP` | 19 | Tạm dừng tiến trình | **Không** — không thể bắt/bỏ qua, giống `SIGKILL` |
| `SIGCONT` | 18 | Tiếp tục tiến trình đã bị `SIGSTOP` | Có |

**Best Practice:** luôn thử `SIGTERM` (mặc định của lệnh `kill`, không cần chỉ định số) trước, chỉ dùng `SIGKILL` (`kill -9`) khi `SIGTERM` không có tác dụng sau một khoảng thời gian hợp lý — `SIGTERM` cho tiến trình cơ hội đóng file, lưu dữ liệu, ngắt kết nối database an toàn; `SIGKILL` buộc dừng ngay lập tức, có thể để lại file tạm hỏng hoặc dữ liệu chưa ghi xong.

## `nice` / `renice` — độ ưu tiên CPU

Giá trị "niceness" từ `-20` (ưu tiên cao nhất) đến `19` (ưu tiên thấp nhất, "nhường nhịn" tiến trình khác — đúng nghĩa đen của từ "nice"). Giá trị mặc định là `0`. Chỉ root mới được đặt giá trị âm (tăng độ ưu tiên).

## Ưu điểm và Nhược điểm: `cron` vs `at` vs chạy nền `&`/`nohup`

| Công cụ | Ưu điểm | Nhược điểm |
|---|---|---|
| `cron` | Chạy lặp lại theo lịch cố định, không cần phiên đăng nhập | Cú pháp lịch (`* * * * *`) khó nhớ ban đầu, môi trường biến (PATH...) khác shell tương tác |
| `at` | Chạy **một lần** vào thời điểm chỉ định trong tương lai, đơn giản hơn cron cho tác vụ đơn lẻ | Không lặp lại, cần dịch vụ `atd` chạy sẵn |
| `&` / `nohup` | Chạy ngay lập tức, đơn giản, phù hợp tác vụ tạm thời | Mất theo dõi khi đóng terminal (trừ khi dùng `nohup`/`disown`), không tự động chạy lại nếu server reboot |

## FAQ

**Hỏi: Vì sao một script chạy bằng `nohup lenh &` vẫn dừng khi đóng SSH?**
Trả lời: `nohup` chỉ khiến tiến trình **bỏ qua** `SIGHUP`, không tách nó khỏi terminal hoàn toàn nếu stdin/stdout/stderr vẫn còn gắn với phiên SSH đang đóng — cần kết hợp redirect I/O (`nohup lenh > out.log 2>&1 &`) hoặc dùng công cụ chuyên dụng hơn như `tmux`/`screen`/`systemd-run` để đảm bảo tách hoàn toàn khỏi phiên đăng nhập.

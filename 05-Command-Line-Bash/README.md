---
title: "Module 05 — Linux Command Line & Bash Basics"
tags: [linux, sysadmin, module-05, basic, bash, shell]
module: 05
part: "I - Basic"
difficulty: Basic
status: draft
created: 2026-07-12
prerequisites: ["[[../04-Boot-Process/README|Module 04]]"]
next: "[[../06-Filesystem-Hierarchy/README|Module 06]]"
---

# Module 05 — Linux Command Line & Bash Basics

> [!info] Vị trí trong giáo trình
> Part I — Basic · Module 05/28 · Tiên quyết: [[../04-Boot-Process/README|Module 04 — Boot Process]]

## Mục lục module

| File | Nội dung |
|---|---|
| [[01-Introduction]] | Giới thiệu, mục tiêu học tập, kiến thức nền cần có trước |
| [[02-Theory]] | Shell, PATH, biến môi trường, builtin vs external, redirection, pipe |
| [[03-Architecture]] | Kiến trúc shell, shell startup files, workflow pipe, internal working |
| [[04-Commands]] | `type`, `alias`, `export`, `history`, `which`, `env` |
| [[05-Labs]] | Lab Beginner ×2, Intermediate (viết `.bashrc` cá nhân hóa — Mini Project) |
| [[06-Troubleshooting]] | "command not found", alias không tồn tại lâu dài, ghi đè nhầm file |
| [[07-Interview]] | Câu hỏi phỏng vấn về shell và Bash |
| [[08-Summary]] | Tóm tắt, key takeaways, cầu nối sang Module 06 |

## Learning Objectives (tổng)

Sau khi hoàn thành module này, người học phải:

1. Giải thích được shell là gì, và vì sao Bash là shell mặc định phổ biến nhất trên distro hiện đại.
2. Phân biệt **biến shell** và **biến môi trường** (environment variable), hiểu cơ chế `export`.
3. Giải thích cơ chế `PATH` — vì sao gõ `ls` chạy được nhưng gõ `./myscript.sh` (không có `./`) thì không.
4. Phân biệt **shell builtin** và **external command**, biết dùng `type` để kiểm tra.
5. Sử dụng thành thạo redirection (`>`, `>>`, `<`, `2>`) và pipe (`|`), hiểu rõ khác biệt giữa hai cơ chế này.
6. Tùy chỉnh được `.bashrc` cá nhân với alias, PATH, prompt riêng.

## Self-Review (theo quy trình bắt buộc — xem quy tắc)

> [!note] Đánh giá nội bộ
> - **Technical Accuracy:** Nội dung dựa trên GNU Bash Reference Manual và POSIX.1-2017 Shell & Utilities — kiến thức shell/Bash cốt lõi ổn định lâu dài, không có yếu tố version-specific cần xác minh thời sự ở module này.
> - **Completeness:** Đủ Khái niệm, Kiến trúc, Thành phần, Workflow, Internal Working, Command, Parameters, Examples, Labs, Troubleshooting, Common Mistakes, Interview, Best Practices, Security Notes, Performance Notes, FAQ, Summary, Ưu điểm/Nhược điểm (redirection vs pipe; bash vs dash/sh).
> - **Enterprise Review:** Theo TOC, module này không có Enterprise Lab riêng — kỹ năng dòng lệnh là nền tảng dùng xuyên suốt mọi module còn lại, không có kịch bản "enterprise" riêng biệt ở mức module cơ bản này.
> - **Learning Review:** Không giả định người học biết trước khái niệm biến môi trường hay file descriptor — định nghĩa từ gốc trước khi dùng.
> - **ASCII Diagram Check:** Sơ đồ pipe đã đo bằng script Python trước khi đưa vào [[03-Architecture]]. Riêng sơ đồ nhánh stdout/stderr đã thử dựng bằng branch-diagram nhưng phát hiện lệch cột khi đo — quyết định dùng bảng thay vì ép một sơ đồ ASCII không đáng tin cậy, đúng tinh thần "không được bịa/không chắc thì ghi rõ" của giáo trình.

## Cấu trúc thư mục

```
05-Command-Line-Bash/
├── README.md
├── 01-Introduction.md
├── 02-Theory.md
├── 03-Architecture.md
├── 04-Commands.md
├── 05-Labs.md
├── 06-Troubleshooting.md
├── 07-Interview.md
├── 08-Summary.md
├── images/
├── labs/
└── scripts/
```

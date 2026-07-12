---
title: "05 - Labs"
module: 00
tags: [linux, sysadmin, module-00, labs]
---

# 05 — Labs

> [!warning] Ghi chú về mức độ lab trong module này
> Theo TOC đã duyệt, Module 00 là module lý thuyết/khái niệm thuần túy (lịch sử, triết lý, phân loại distro). Ở giai đoạn này người học **chưa có** kỹ năng kỹ thuật (cài đặt, cấu hình, quản trị) để thực hiện lab Advanced hoặc Enterprise một cách thực chất. Thay vì tạo ra lab hình thức không có giá trị thật, module này chỉ có **Lab 1 (Beginner)** và **Lab 2 (Intermediate)**. Lab Advanced và Enterprise bắt đầu từ Module 02 trở đi, khi người học đã có môi trường ảo hóa và kỹ năng dòng lệnh cơ bản.

## Lab 1 — Beginner: Nhận diện hệ thống đang dùng để học

**Mục tiêu:** Áp dụng các lệnh ở [[04-Commands]] trên chính máy/VM bạn có sẵn (nếu chưa có VM, có thể dùng máy Linux có sẵn, WSL trên Windows, hoặc đợi tới Module 02 để dựng VM rồi quay lại lab này).

**Các bước:**

1. Chạy `uname -a` và ghi lại: kernel release, kiến trúc CPU.
2. Chạy `cat /etc/os-release` và ghi lại: `NAME`, `ID`, `ID_LIKE`, `VERSION_ID`.
3. Chạy `hostnamectl` (nếu có) và ghi lại dòng `Virtualization`.
4. Dựa vào `ID`/`ID_LIKE` thu được, xác định hệ thống này thuộc họ distro nào (Debian family / RHEL family / SUSE family) theo bảng ở [[03-Architecture]].

**Kết quả cần đạt:** Một đoạn ghi chú ngắn xác định chính xác: tên distro, version, họ distro, kernel release, kiến trúc CPU của hệ thống đang dùng.

## Lab 2 — Intermediate: So sánh 6 distro mục tiêu (Mini Project của module)

**Mục tiêu:** Củng cố kiến thức phân loại distro family bằng cách tự nghiên cứu và lập bảng so sánh, không chỉ chép lại bảng đã có ở [[03-Architecture]] mà bổ sung thêm góc nhìn thực tế.

**Yêu cầu:** Tạo một bảng so sánh 6 distro: **Ubuntu, Debian, RHEL, Rocky Linux, AlmaLinux, SUSE (SLES/openSUSE)** theo các tiêu chí:

| Tiêu chí | Mô tả cần điền |
|---|---|
| Distro family | Debian / RHEL / SUSE |
| Package manager | APT / DNF / Zypper |
| Định dạng gói | .deb / .rpm |
| Mô hình phát hành | Fixed release / Rolling release |
| Có miễn phí hoàn toàn không | Có / Không (nếu không, mô hình subscription là gì) |
| Use case doanh nghiệp điển hình | Ví dụ: SLES cho SAP HANA |

**Nguồn tham khảo bắt buộc:** Trang "About"/"Release" chính thức của từng distro (không dùng blog cá nhân hay diễn đàn làm nguồn chính).

**Kết quả cần đạt:** Một bảng hoàn chỉnh, có thể dùng làm tài liệu tham khảo nhanh khi cần chọn distro cho một dự án thực tế sau này.

> [!tip] Gợi ý lưu trữ
> Lưu bảng này vào thư mục [[labs/README|labs/]] của module, đặt tên `lab02-distro-comparison.md`, và dùng wikilink liên kết ngược về file này để Obsidian graph view thể hiện đúng mối liên hệ.

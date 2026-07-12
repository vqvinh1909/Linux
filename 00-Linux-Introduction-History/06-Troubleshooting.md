---
title: "06 - Troubleshooting"
module: 00
tags: [linux, sysadmin, module-00, troubleshooting, common-mistakes]
---

# 06 — Troubleshooting & Common Mistakes

> [!info] Troubleshooting ở module lý thuyết nghĩa là gì
> Module này chưa có hệ thống để "sửa lỗi kỹ thuật" theo nghĩa thông thường. Troubleshooting ở đây tập trung vào **nhầm lẫn khái niệm** — loại lỗi tư duy khiến người mới học đưa ra quyết định sai ở các module sau. Ngoài ra có một tình huống chẩn đoán thực tế dùng đúng các lệnh đã học.

## Common Mistakes (nhầm lẫn khái niệm thường gặp)

### Nhầm lẫn 1: "Linux" và "distro" là một

- **Triệu chứng:** Người học nói "tôi cài Linux" mà không biết mình vừa cài Ubuntu, Debian hay distro nào khác; khi tìm hướng dẫn khắc phục lỗi, tìm kiếm chung chung "linux fix X" thay vì tìm đúng theo distro.
- **Nguyên nhân:** Không phân biệt kernel và distro như đã học ở [[02-Theory]].
- **Kiểm tra:** Tự hỏi: "Nếu ai đó hỏi tôi đang chạy distro gì, tôi có trả lời được ngay không?"
- **Khắc phục:** Luôn xác định distro cụ thể bằng lệnh ở [[04-Commands]] trước khi tìm kiếm giải pháp cho bất kỳ lỗi nào.
- **Phòng tránh:** Tập thói quen gọi tên chính xác: "Ubuntu 24.04", "RHEL 9", thay vì "Linux" chung chung khi trao đổi với đồng nghiệp hoặc khi tìm tài liệu.

### Nhầm lẫn 2: Cho rằng mọi distro dùng chung một lệnh quản lý gói

- **Triệu chứng:** Copy lệnh `apt install nginx` từ hướng dẫn Ubuntu rồi chạy trên RHEL và gặp lỗi "command not found".
- **Nguyên nhân:** Không nắm được sự khác biệt package manager giữa các distro family đã học ở [[03-Architecture]].
- **Kiểm tra:** Xác định distro family trước (Lab 1), rồi mới tra lệnh quản lý gói tương ứng (APT cho Debian family, DNF cho RHEL family, Zypper cho SUSE family — chi tiết đầy đủ ở Module 12).
- **Khắc phục:** Chuyển sang đúng package manager của distro đang dùng.
- **Phòng tránh:** Khi đọc bất kỳ hướng dẫn nào trên mạng, luôn kiểm tra hướng dẫn đó viết cho distro nào trước khi copy lệnh.

### Nhầm lẫn 3: Nghĩ rằng "miễn phí" nghĩa là "không chuyên nghiệp/không an toàn để dùng ở doanh nghiệp"

- **Triệu chứng:** Loại bỏ Debian/Rocky Linux/AlmaLinux khỏi lựa chọn cho hệ thống doanh nghiệp chỉ vì chúng miễn phí, mà không đánh giá thực tế yêu cầu hỗ trợ kỹ thuật.
- **Nguyên nhân:** Chưa hiểu rõ mô hình cấp phép và kinh doanh đã học ở [[02-Theory]].
- **Khắc phục:** Đánh giá lựa chọn distro dựa trên yêu cầu SLA/hỗ trợ thực tế của tổ chức, không dựa trên giả định "trả phí = tốt hơn".
- **Phòng tránh:** Khi tư vấn lựa chọn distro, luôn nêu rõ tiêu chí đánh giá (hỗ trợ, tương thích phần mềm, năng lực đội vận hành) thay vì quyết định theo cảm tính.

## Tình huống chẩn đoán thực tế

**Triệu chứng:** Bạn được bàn giao quyền truy cập SSH vào một máy chủ production không có tài liệu bàn giao đầy đủ. Trước khi thực hiện bất kỳ thay đổi nào, bạn cần biết chính xác đang làm việc với hệ thống gì.

**Nguyên nhân của tình huống:** Thiếu tài liệu vận hành (runbook/inventory) — vấn đề thực tế rất phổ biến trong doanh nghiệp khi bàn giao hệ thống không đầy đủ.

**Kiểm tra (quy trình chuẩn):**

```bash
# Bước 1: Xác định distro và version
cat /etc/os-release

# Bước 2: Xác định kernel và kiến trúc
uname -a

# Bước 3: Xác định có phải máy ảo không, và tổng quan hệ thống
hostnamectl
```

**Khắc phục:** Ghi lại toàn bộ thông tin thu được vào tài liệu vận hành trước khi tiến hành bất kỳ thay đổi nào — đây là bước bắt buộc, không phải tùy chọn.

**Phòng tránh:** Với vai trò sysadmin, luôn duy trì một hệ thống inventory (danh sách máy chủ kèm distro/version/vai trò) được cập nhật — chủ đề này được mở rộng ở Module 27 (Enterprise Deployment Patterns).

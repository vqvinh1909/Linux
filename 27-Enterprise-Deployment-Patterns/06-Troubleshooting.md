---
title: "06 - Troubleshooting"
module: 27
tags: [linux, sysadmin, module-27, troubleshooting]
---

# 06 — Troubleshooting

## Sự cố 1: Server tạo từ golden image nhưng cấu hình không khớp mong đợi

**Nguyên nhân gốc:** golden image đã "cũ" (build từ nhiều tháng trước), trong khi Ansible playbook dùng để cấu hình mutable server đã được cập nhật sau đó — hai kênh không còn đồng bộ.

**Khắc phục:** rebuild golden image định kỳ (không để "đóng băng" quá lâu) bằng đúng playbook mới nhất; ghi lại version/ngày build của mỗi golden image để dễ truy vết.

## Sự cố 2: `packer build` thất bại ở bước Ansible provisioner

**Chẩn đoán:**
```bash
packer build -debug golden-image.pkr.hcl        # che do debug, dung lai giua chung de kiem tra
```

**Nguyên nhân gốc thường gặp:** builder instance chưa sẵn sàng nhận kết nối SSH khi Ansible bắt đầu chạy, hoặc playbook có lỗi cú pháp/module không tương thích với OS nền.

**Khắc phục:** kiểm tra log chi tiết, thêm bước `wait` hợp lý trước khi chạy provisioner, chạy `ansible-playbook --syntax-check` riêng trước khi tích hợp vào Packer.

## Sự cố 3: `sudo` theo vai trò không hoạt động như mong đợi (quyền quá rộng hoặc quá hẹp)

**Chẩn đoán:**
```bash
sudo -l -U <username>              # xem chinh xac quyen sudo cua user
```

**Nguyên nhân gốc:** nhiều file trong `/etc/sudoers.d/` xung đột nhau, hoặc thiếu `visudo -c` kiểm tra cú pháp trước khi áp dụng dẫn đến rule không được nạp.

**Khắc phục:** luôn `visudo -c -f <file>` trước khi lưu; dùng `sudo -l` để xác minh quyền thực tế thay vì chỉ đọc file cấu hình và giả định nó đúng.

## Sự cố 4: Runbook không còn khớp với quy trình thực tế

**Triệu chứng:** thực hiện đúng theo runbook nhưng gặp lỗi ở bước không được đề cập, hoặc lệnh trong runbook không còn hoạt động (phiên bản phần mềm đã đổi).

**Nguyên nhân gốc:** runbook không được cập nhật khi hệ thống/quy trình thay đổi — giống hệt vấn đề "backup chưa từng restore-test" ở Module 23.

**Khắc phục:** đưa việc kiểm thử runbook định kỳ vào quy trình vận hành chuẩn, không để runbook trở thành tài liệu "viết một lần rồi quên".

## Common Mistakes

- Để golden image "đóng băng" quá lâu, không đồng bộ với playbook cấu hình mới nhất.
- Gán quyền `sudo` "ALL=(ALL) ALL" cho mọi nhóm vì "cho tiện", phá vỡ nguyên tắc phân tách vai trò.
- Không kiểm thử runbook định kỳ, dẫn đến tài liệu lỗi thời khi cần dùng thật.
- Chọn tuyệt đối một trong hai mô hình Mutable/Immutable mà không cân nhắc đặc thù từng tầng hạ tầng (stateless vs stateful).

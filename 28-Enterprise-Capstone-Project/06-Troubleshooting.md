---
title: "06 - Troubleshooting (Mô phỏng sự cố thực tế)"
module: 28
tags: [linux, sysadmin, module-28, troubleshooting, incident]
---

# 06 — Mô phỏng sự cố thực tế (bài kiểm tra năng lực cuối khóa)

> [!warning] Không có hướng dẫn từng bước
> Đây là bài tập khác biệt hoàn toàn với mọi phần Troubleshooting trước đó trong giáo trình — không có danh sách "Sự cố 1, 2, 3" kèm nguyên nhân/khắc phục sẵn. Bạn phải tự áp dụng quy trình chẩn đoán đã học (Module 24-25) để tìm ra nguyên nhân gốc.

## Kịch bản

Bạn nhận được báo cáo: "website trên `web01` thỉnh thoảng bị lỗi 502 Bad Gateway, không cố định, khoảng vài phút một lần." Không ai biết chính xác khi nào bắt đầu. Bạn là sysadmin trực, cần điều tra và khắc phục.

## Cách tự tạo tình huống này trong lab (để thực hành thật)

Trên `db01`, cố tình mô phỏng một trong các nguyên nhân sau (chọn ngẫu nhiên, không đọc trước — nhờ người khác chọn hộ để giữ tính bất ngờ):

**Lựa chọn A** — giới hạn dung lượng đĩa gần đầy trên `db01`:
```bash
fallocate -l 9G /tmp/fill_disk.img    # dieu chinh sao cho gan day dung luong LV
```

**Lựa chọn B** — tạo tải CPU giả trên `db01` gây query chậm:
```bash
yes > /dev/null &
yes > /dev/null &
```

**Lựa chọn C** — thêm rule firewall chặn ngắt quãng (mô phỏng bằng cron bật/tắt rule):
```bash
# Cron tren db01: chan 5432 trong 2 phut moi 10 phut (mo phong loi ngat quang)
```

## Quy trình gợi ý (tự áp dụng, không xem trước đáp án)

1. Xác nhận triệu chứng trên `web01`: `curl` health check nhiều lần, xem log Nginx (`journalctl -u nginx`, Module 14).
2. Kiểm tra `web01` có đang nghẽn tài nguyên không (Module 24): `vmstat`, `top`.
3. Nếu `web01` bình thường, kiểm tra kết nối `web01` → `db01` (Module 25): `strace -e trace=network` trên tiến trình ứng dụng, `ss -tlnp` trên `db01`.
4. Kiểm tra `db01` có nghẽn tài nguyên không (Module 24): `vmstat`, `iostat -x`.
5. Đối chiếu log tập trung trên `backup01` theo đúng khung giờ xảy ra lỗi 502 (Module 14).
6. Xác định chính xác nguyên nhân (A, B, hay C) trước khi khắc phục.

## Tự đánh giá sau khi hoàn thành

Trả lời các câu hỏi sau để tự kiểm tra mức độ hiểu quy trình (không phải đáp án của tình huống cụ thể, vì tình huống có thể khác nhau mỗi lần thực hành):

- Bạn có bắt đầu điều tra từ `web01` (điểm gần người dùng nhất) trước, hay nhảy thẳng vào `db01`?
- Bạn có dùng log tập trung trên `backup01` để đối chiếu thời gian, hay chỉ dựa vào cảm giác/đoán mò?
- Bạn có phân biệt được nguyên nhân là CPU-bound, I/O-bound, hay network (Module 24-25) trước khi kết luận, hay chỉ "restart cho chắc"?
- Sau khi khắc phục, bạn có ghi lại postmortem (Module 25) không?

> [!note] Đây chính là bài kiểm tra thực chiến cuối cùng
> Nếu bạn có thể tự tin trả lời "có" cho cả 4 câu hỏi trên, bạn đã đạt được mục tiêu cốt lõi của toàn bộ giáo trình: tư duy chẩn đoán có hệ thống, không phải chỉ ghi nhớ lệnh.

---
title: "01 - Introduction"
module: 22
tags: [linux, sysadmin, module-22, introduction]
---

# 01 — Giới thiệu

Từ Module 06 đến 21, mọi thao tác đều được thực hiện **thủ công**: gõ từng lệnh, xem kết quả, gõ lệnh tiếp theo. Cách làm này ổn với 1 server, nhưng doanh nghiệp có hàng chục, hàng trăm server — không ai kiểm tra dung lượng đĩa, dọn log, backup dữ liệu bằng tay trên từng máy mỗi ngày. Shell scripting giải quyết đúng vấn đề này: đóng gói một chuỗi lệnh thành một chương trình có thể chạy lại nhiều lần, trên nhiều máy, tự động theo lịch (cron — Module 11), với logic điều kiện và xử lý lỗi.

## Vì sao Bash, không phải ngôn ngữ khác?

Bash có sẵn trên hầu như mọi bản phân phối Linux (không cần cài thêm), tương tác trực tiếp với các lệnh hệ thống mà không cần thư viện trung gian, và là ngôn ngữ "mặc định" cho glue code trong hạ tầng (cron job, systemd `ExecStart`, CI/CD pipeline). Với các tác vụ phức tạp hơn (xử lý dữ liệu có cấu trúc, gọi API), Python thường phù hợp hơn — nhưng nắm vững Bash là điều kiện tiên quyết trước khi học tự động hóa nâng cao hơn.

## Mục tiêu học tập

- Viết script Bash có cấu trúc, dễ đọc, dễ bảo trì.
- Áp dụng các thực hành an toàn bắt buộc trong môi trường production.
- Tự động hóa được các tác vụ sysadmin lặp lại hàng ngày.

---
title: "01 - Introduction"
module: 00
tags: [linux, sysadmin, module-00, introduction]
---

# 01 — Giới thiệu

## Giới thiệu

Trước khi gõ bất kỳ lệnh Linux nào, một System Administrator cần trả lời được ba câu hỏi mà rất nhiều tài liệu bỏ qua: *Linux là gì, nó đến từ đâu, và tại sao nó lại được cấp phép và phát triển theo cách hiện tại?* Đây không phải là kiến thức "cho vui" — nó quyết định trực tiếp những việc bạn sẽ làm hàng ngày: vì sao có nhiều distro khác nhau, vì sao một số phần mềm miễn phí hoàn toàn còn một số thì không, vì sao Red Hat và Debian tổ chức file cấu hình khác nhau dù cùng chạy chung một kernel.

Module này là nền móng của toàn bộ giáo trình. Nó không dạy lệnh (trừ vài lệnh nhận diện hệ thống ở cuối), mà dạy **mô hình tư duy** (mental model) để hiểu mọi thứ sẽ học ở 28 module tiếp theo.

## Mục tiêu học tập

Sau khi hoàn thành file này và các file còn lại của module, người học có thể:

- Phân biệt rạch ròi bốn khái niệm hay bị nhầm lẫn: **Unix**, **GNU**, **Linux kernel**, **Linux distro**.
- Giải thích vì sao Linux tồn tại dưới dạng "kernel do một người khởi xướng, kết hợp với công cụ do một tổ chức khác xây dựng".
- Nêu tên và phân loại được ít nhất 6 bản phân phối Linux phổ biến trong doanh nghiệp: Ubuntu, Debian, RHEL, Rocky Linux, AlmaLinux, SUSE — theo đúng họ (family) của chúng.
- Dùng được các lệnh cơ bản để xác định: đang chạy kernel version nào, đang chạy distro nào, trên kiến trúc CPU nào.

## Kiến thức nền cần có trước

Module này là điểm khởi đầu của giáo trình nên **không yêu cầu kiến thức Linux trước đó**. Tuy nhiên, để tiếp thu tốt, người học nên có:

- Hiểu biết cơ bản về máy tính: hệ điều hành là gì, phần mềm hệ thống khác phần mềm ứng dụng ở điểm nào.
- Đã từng thấy qua giao diện dòng lệnh (Command Line Interface) ở bất kỳ hệ điều hành nào (Windows CMD/PowerShell cũng được) — không cần biết dùng, chỉ cần biết nó tồn tại.
- Môi trường thực hành: một máy tính có thể cài phần mềm ảo hóa (xem [[../02-Virtualization-Lab-Setup/README|Module 02]] — sẽ học ngay sau module này để dựng phòng lab trước khi cài Linux thật ở Module 03).

> [!tip] Ghi chú về trình tự
> Module 00 và 01 hoàn toàn lý thuyết. Bạn sẽ chưa cần máy ảo cho tới Module 02. Đừng vội cài Linux trước khi hiểu tại sao nó được thiết kế như vậy — nếu không, các lựa chọn cấu hình sau này sẽ chỉ là "làm theo hướng dẫn" chứ không phải "hiểu bản chất".

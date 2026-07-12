---
title: "08 - Summary"
module: 11
tags: [linux, sysadmin, module-11, summary]
---

# 08 — Tóm tắt

Module này trang bị năng lực quan sát và điều khiển tiến trình: mọi tiến trình sinh ra qua `fork()` (nhân bản) rồi `exec()` (thay thế bằng chương trình mới), luân chuyển qua các state R/S/D/T trước khi kết thúc và trở thành zombie chờ tiến trình cha `wait()`. Signal là cơ chế giao tiếp bất đồng bộ giữa tiến trình — `SIGTERM` nên luôn được thử trước `SIGKILL` để tiến trình có cơ hội dọn dẹp an toàn. Job control (`&`, `jobs`, `fg`/`bg`, `nohup`) quản lý tiến trình trong phiên shell tương tác, trong khi `cron`/`at` lên lịch tác vụ chạy độc lập với phiên đăng nhập.

**Điểm cần nhớ:**
- D-state không nhận bất kỳ signal nào, kể cả `SIGKILL` — khác zombie (đã chết, chỉ chờ cha dọn dẹp).
- Luôn thử `SIGTERM` trước `SIGKILL`.
- Job nền (`&`) vẫn là con của shell — cần `nohup`/`disown` để sống sót qua việc đóng SSH.
- Cron chạy với `PATH` tối giản — luôn dùng đường dẫn tuyệt đối và redirect log.

**Tiếp theo:** [[../12-Package-Management/README|Module 12 — Package Management]] chuyển sang cách cài đặt, cập nhật, gỡ bỏ phần mềm — chính là nguồn tạo ra các tiến trình mà module này vừa học cách quản lý.

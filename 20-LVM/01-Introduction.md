---
title: "01 - Introduction"
module: 20
tags: [linux, sysadmin, module-20, introduction]
---

# 01 — Giới thiệu

## Giới thiệu

Module 19 đã lộ ra một hạn chế lớn: partition truyền thống có kích thước **cố định** ngay từ lúc tạo — mở rộng sau này rất khó, đôi khi phải backup/format lại toàn bộ. LVM giải quyết đúng vấn đề này bằng cách thêm một lớp trừu tượng **giữa** partition vật lý và filesystem: gộp nhiều partition/ổ đĩa thành một "pool" dung lượng logic, rồi cắt ra các "logical volume" có thể **mở rộng linh hoạt** ngay cả khi đang sử dụng, không cần downtime.

## Mục tiêu học tập

Xem [[README]]. Tóm tắt: Physical Volume, Volume Group, Logical Volume, resize online, snapshot.

## Kiến thức nền cần có trước

- Đã hoàn thành [[../19-Storage-Fundamentals/README|Module 19]]: hiểu block device, partition, filesystem, mount.

---
title: "06 - Troubleshooting"
module: 25
tags: [linux, sysadmin, module-25, troubleshooting]
---

# 06 — Troubleshooting

## Sự cố 1: Service từ chối khởi động, log ứng dụng không rõ ràng

**Chẩn đoán:**
```bash
strace -f -o /tmp/trace.log /usr/bin/myservice --config /etc/myservice/config.yaml
grep -E "ENOENT|EACCES|EADDRINUSE" /tmp/trace.log
```

**Nguyên nhân gốc thường gặp:** file cấu hình sai đường dẫn (`ENOENT`), thiếu quyền đọc file/socket (`EACCES`), hoặc cổng đã bị chiếm bởi tiến trình khác (`EADDRINUSE`).

**Khắc phục:** dựa trực tiếp vào mã lỗi `strace` phát hiện được để xử lý đúng nguyên nhân, thay vì đoán mò.

## Sự cố 2: `strace -p <PID>` báo "Operation not permitted"

**Nguyên nhân gốc:** thiếu quyền — mặc định chỉ user sở hữu tiến trình (hoặc root) mới `ptrace` được; một số hệ thống còn giới hạn thêm qua `/proc/sys/kernel/yama/ptrace_scope`.

**Khắc phục:** chạy `strace` với `sudo`, hoặc kiểm tra `cat /proc/sys/kernel/yama/ptrace_scope` (giá trị 1 = hạn chế, cần điều chỉnh tạm thời nếu cần debug sâu, nhớ trả lại giá trị cũ sau khi xong).

## Sự cố 3: `tcpdump` không bắt được gói tin nào dù traffic chắc chắn đang chạy

**Nguyên nhân gốc:** sai interface (`-i`) — traffic có thể đi qua interface khác (ví dụ VPN, container bridge) không phải interface đang lắng nghe.

**Khắc phục:**
```bash
ip a                       # liet ke tat ca interface
sudo tcpdump -i any port <cong>    # -i any: bat tren MOI interface, huu ich khi chua chac interface nao
```

## Sự cố 4: Nhầm lẫn giữa `ECONNREFUSED` và `ETIMEDOUT` dẫn đến điều tra sai hướng

**Nguyên nhân gốc:** không phân biệt rõ hai loại lỗi — dành thời gian kiểm tra cấu hình service (khi thực chất là vấn đề firewall) hoặc ngược lại.

**Khắc phục:** luôn xác nhận loại lỗi chính xác qua `strace -T` trước khi quyết định hướng điều tra (xem [[03-Architecture]] Sơ đồ 2).

## Common Mistakes

- Chạy `strace` không có `-e trace=...` trên tiến trình I/O nặng, output quá nhiều gây khó đọc.
- Quên `sudo` khi chạy `tcpdump`/`strace -p` trên tiến trình không thuộc sở hữu của user hiện tại.
- Kết luận nguyên nhân chỉ dựa vào 1 công cụ thay vì đối chiếu cả `ss`/`strace`/`tcpdump`.
- Coi "restart service" là đã xong việc mà không tìm nguyên nhân gốc — sự cố tái diễn sau đó.

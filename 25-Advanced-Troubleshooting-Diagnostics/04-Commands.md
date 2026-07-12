---
title: "04 - Commands"
module: 25
tags: [linux, sysadmin, module-25, commands]
---

# 04 — Lệnh: strace, tcpdump, ss

## `strace` cơ bản

```bash
sudo apt install strace                        # cai dat neu chua co
strace ls /tmp                                     # theo doi 1 lenh moi chay
strace -p 1234                                      # gan vao tien trinh DANG CHAY (PID 1234)
strace -f -p 1234                                  # -f: theo doi ca cac tien trinh con (fork)
strace -o /tmp/trace.log -p 1234                # ghi output ra file thay vi in ra man hinh
```

## Lọc và đo thời gian

```bash
strace -e trace=network -p 1234                # chi hien thi syscall lien quan mang
strace -e trace=open,openat,read -p 1234       # chi theo doi cac syscall lien quan file
strace -T -p 1234                                  # do thoi gian moi syscall (phat hien treo o dau)
strace -c -p 1234                                  # thong ke tong hop: syscall nao goi nhieu nhat, ton thoi gian nhat
```

## Chẩn đoán service không khởi động được

```bash
strace -f -o /tmp/svc_trace.log /usr/bin/myapp --config /etc/myapp/config.yaml
grep -E "ENOENT|EACCES|ECONNREFUSED" /tmp/svc_trace.log   # tim nhanh cac loi pho bien
```

## `tcpdump` cơ bản

```bash
sudo tcpdump -i eth0                                  # bat toan bo goi tin tren interface eth0
sudo tcpdump -i eth0 port 443                       # chi loc theo cong 443
sudo tcpdump -i eth0 host 10.0.0.5                  # chi loc theo dia chi IP
sudo tcpdump -i eth0 -w /tmp/capture.pcap           # ghi ra file de phan tich sau (vd bang Wireshark)
sudo tcpdump -i eth0 -nn port 5432                  # -nn: khong resolve ten host/port (nhanh hon, ro rang hon)
```

## Xác nhận service đang lắng nghe đúng cổng

```bash
ss -tlnp                                                # -t: TCP, -l: listening, -n: numeric, -p: process
ss -tlnp | grep 5432                                  # loc rieng cong 5432
```

## Quy trình kết hợp cả 3 công cụ (ví dụ: web01 không kết nối được db01:5432)

```bash
# Buoc 1: xac nhan db01 co dang lang nghe dung cong khong (chay TREN db01)
ssh db01 'ss -tlnp | grep 5432'

# Buoc 2: xac nhan ung dung tren web01 co goi connect() dung khong (chay TREN web01)
strace -e trace=network -T -p <PID_cua_app>

# Buoc 3: xac nhan goi tin THUC SU co den db01 khong (chay TREN db01, trong khi web01 dang thu ket noi)
sudo tcpdump -i eth0 -nn port 5432
```

> [!note] Nếu bước 2 cho `connect()` thành công nhưng bước 3 không thấy gói tin
> Kết luận gần như chắc chắn: có thiết bị mạng trung gian (firewall — Module 18, NAT — Module 15) đang chặn hoặc định tuyến sai gói tin trước khi nó đến được `db01`.

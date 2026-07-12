---
title: "04 - Commands"
module: 16
tags: [linux, sysadmin, module-16, commands]
---

# 04 — Lệnh: ssh, ssh-keygen, scp, sftp, rsync

## `ssh-keygen` — tạo cặp khóa

```bash
ssh-keygen -t ed25519 -C "vinh@laptop"       # tao khoa Ed25519 (khuyen nghi mac dinh)
ssh-keygen -t rsa -b 4096 -C "vinh@old-system"   # chi dung khi can tuong thich he thong rat cu
```

Mặc định lưu tại `~/.ssh/id_ed25519` (private key, **không chia sẻ**) và `~/.ssh/id_ed25519.pub` (public key, chia sẻ tự do).

> [!warning] Luôn đặt passphrase cho private key
> Khi được hỏi passphrase, không nên để trống trên máy dùng chung/laptop công ty — nếu private key bị đánh cắp (USB mất, laptop bị lấy trộm), passphrase là lớp bảo vệ cuối cùng. Dùng `ssh-agent` để chỉ cần nhập passphrase một lần mỗi phiên làm việc thay vì mỗi lần SSH.

## `ssh-copy-id` — triển khai public key lên server

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub user@server_ip
```

Thao tác tương đương thủ công: nối nội dung file `.pub` vào cuối `~/.ssh/authorized_keys` trên server.

## `~/.ssh/config` — quản lý nhiều server gọn gàng

```
Host web01
    HostName 192.168.56.11
    User vinh
    IdentityFile ~/.ssh/id_ed25519
    Port 22

Host db01
    HostName 192.168.56.12
    User vinh
    ProxyJump web01
```

```bash
ssh web01              # thay vi phai go: ssh -i ~/.ssh/id_ed25519 vinh@192.168.56.11
ssh db01                 # tu dong nhay qua web01 lam jump host (ProxyJump)
```

## `scp` / `sftp` / `rsync`

```bash
scp file.txt user@server:/tmp/                    # copy 1 file len server
scp -r thumuc/ user@server:/tmp/                     # copy de quy ca thu muc
scp user@server:/tmp/file.txt .                        # tai file VE tu server

sftp user@server
sftp> put file.txt        # upload
sftp> get file.txt          # download
sftp> ls                      # liet ke file tren server
sftp> exit
```

```bash
rsync -avz thumuc/ user@server:/backup/dir/       # dong bo, chi truyen phan thay doi
rsync -avz --delete thumuc/ user@server:/backup/dir/  # dong bo, XOA file thua tren dich
rsync -avzn thumuc/ user@server:/backup/dir/        # dry-run, xem se lam gi ma KHONG thuc thi
```

| Tham số `rsync` | Ý nghĩa |
|---|---|
| `-a` | Archive mode: giữ quyền, symlink, timestamp, đệ quy |
| `-v` | Verbose |
| `-z` | Nén dữ liệu khi truyền (giảm băng thông) |
| `--delete` | Xóa trên đích các file không còn ở nguồn (đồng bộ 2 chiều "giống hệt") |
| `-n` | Dry-run, chỉ hiển thị sẽ làm gì |

## SSH Port Forwarding

```bash
ssh -L 8080:localhost:5432 user@jumphost      # local forwarding: truy cap DB noi bo qua jumphost
ssh -R 9000:localhost:3000 user@remotehost      # remote forwarding
ssh -D 1080 user@jumphost                         # dynamic forwarding (SOCKS proxy)
```

## Cấu hình `sshd_config` cơ bản (tổng quan, chi tiết ở Module 26)

```
# /etc/ssh/sshd_config
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
Port 22
```

```bash
sudo sshd -t                    # kiem tra cu phap TRUOC khi restart (bat buoc)
sudo systemctl restart sshd
```

> [!danger] Luôn `sshd -t` trước khi restart sshd
> Restart `sshd` với cấu hình sai cú pháp có thể khiến dịch vụ không khởi động lại được — nếu đang SSH từ xa và không còn cách truy cập console vật lý, bạn có thể tự khóa mình ra khỏi server hoàn toàn.

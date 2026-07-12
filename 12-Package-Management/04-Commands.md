---
title: "04 - Commands"
module: 12
tags: [linux, sysadmin, module-12, commands]
---

# 04 — Lệnh: apt, dpkg, dnf, rpm

## `apt` — Debian/Ubuntu (cấp cao)

```bash
sudo apt update                      # dong bo lai metadata index
sudo apt upgrade                       # nang cap package hien co, KHONG cai/go them
sudo apt full-upgrade                    # nang cap, cho phep cai/go them de hoan tat
sudo apt install nginx                     # cai package moi
sudo apt remove nginx                        # go package, GIU LAI file cau hinh
sudo apt purge nginx                           # go package VA xoa luon file cau hinh
sudo apt autoremove                              # don dep dependency khong con can dung
apt search nginx                                   # tim kiem package theo ten/mo ta
apt show nginx                                       # xem chi tiet thong tin package
apt list --installed                                   # liet ke package da cai
apt-cache policy nginx                                   # xem cac phien ban co san va da cai
```

## `dpkg` — Debian/Ubuntu (cấp thấp)

```bash
sudo dpkg -i package.deb        # cai truc tiep 1 file .deb da co san (khong tu tai)
dpkg -l | grep nginx               # liet ke package da cai, loc theo ten
dpkg -L nginx                        # liet ke MOI file thuoc ve package nginx
dpkg -S /usr/sbin/nginx                # tim package NAO cai dat ra file nay
sudo dpkg --configure -a                 # hoan tat cau hinh cac package bi dang do
```

**Best Practice:** nếu `dpkg -i` báo lỗi thiếu dependency, chạy `sudo apt install -f` (fix-broken) ngay sau đó để `apt` tự động tải và cài dependency còn thiếu — kết hợp cấp thấp và cấp cao.

## `dnf` — RHEL-family (cấp cao, DNF5 hiện là mặc định trên RHEL 10/Rocky 10/AlmaLinux 10/Fedora 41+)

```bash
sudo dnf check-update            # kiem tra package co ban cap nhat khong
sudo dnf upgrade                    # nang cap toan bo he thong
sudo dnf install nginx                # cai package moi
sudo dnf remove nginx                   # go package
dnf search nginx                          # tim kiem
dnf info nginx                              # xem chi tiet
dnf list installed                            # liet ke package da cai
dnf history                                     # xem lich su cac giao dich (cai/go/nang cap)
sudo dnf history undo 5                           # hoan tac giao dich so 5
sudo dnf provides */nginx                           # tim package cung cap file/lenh nay
```

## `rpm` — RHEL-family (cấp thấp)

```bash
sudo rpm -ivh package.rpm        # cai truc tiep (i=install, v=verbose, h=hash progress)
rpm -qa | grep nginx               # liet ke package da cai, loc theo ten
rpm -ql nginx                        # liet ke MOI file thuoc ve package nginx
rpm -qf /usr/sbin/nginx                # tim package nao cai dat ra file nay
rpm -qi nginx                            # xem thong tin chi tiet package da cai
```

## Quản lý GPG key

```bash
# Debian/Ubuntu
sudo apt-key list                                    # (cu, dang bi loai bo) xem key da tin cay
curl -fsSL https://repo.example.com/key.gpg | sudo gpg --dearmor -o /etc/apt/keyrings/example.gpg
echo "deb [signed-by=/etc/apt/keyrings/example.gpg] https://repo.example.com/ stable main" | sudo tee /etc/apt/sources.list.d/example.list

# RHEL-family
sudo rpm --import https://repo.example.com/RPM-GPG-KEY
rpm -qa gpg-pubkey*                                    # xem cac key da import
```

> [!note] `apt-key` đã lỗi thời
> `apt-key` bị loại bỏ dần khỏi Debian/Ubuntu hiện đại — cách chuẩn hiện nay là dùng cờ `signed-by=` trỏ tới file key riêng trong `/etc/apt/keyrings/`, tránh việc một key bị lộ ảnh hưởng tới toàn bộ hệ thống trust chung.

---
title: "03 - Architecture"
module: 12
tags: [linux, sysadmin, module-12, architecture, diagram]
---

# 03 — Kiến trúc & Sơ đồ

## Sơ đồ 1: Quy trình cài đặt một package

```
+---------------------------------------------------------------+
|              Nguoi dung chay: apt install ten-goi             |
+---------------------------------------------------------------+
                               |
                               v
+---------------------------------------------------------------+
|      Doc metadata index da cache (tu apt update truoc do)     |
+---------------------------------------------------------------+
                               |
                               v
+---------------------------------------------------------------+
|             Tinh toan dependency can them/nang cap            |
+---------------------------------------------------------------+
                               |
                               v
+---------------------------------------------------------------+
|        Tai file .deb/.rpm tu repository ve local cache        |
+---------------------------------------------------------------+
                               |
                               v
+---------------------------------------------------------------+
|              Xac minh chu ky GPG cua tung package             |
+---------------------------------------------------------------+
                               |
                               v
+---------------------------------------------------------------+
| Goi dpkg/rpm: giai nen, chay script cai dat, ghi vao he thong |
+---------------------------------------------------------------+
```

Đọc sơ đồ: bước "đọc metadata index đã cache" giải thích vì sao package mới publish trên repository chưa cài được ngay — phải chạy `apt update`/`dnf makecache` để đồng bộ lại index trước. Bước xác minh GPG luôn diễn ra **trước** khi gọi `dpkg`/`rpm` thực thi — package không qua được bước này sẽ bị từ chối cài đặt hoàn toàn, trừ khi người dùng chủ động (và sai lầm) tắt kiểm tra.

## Sơ đồ 2: Cấu trúc Client — Repository

```
+-------------------------+
|        May client       |
| (sources.list / *.repo) |
|  + local metadata cache |
+-------------------------+
             |  HTTP/HTTPS request
             v
+-----------------------------------------------------------------------+
|                     Repository server (HTTP/HTTPS)                    |
|-----------------------------------------------------------------------|
| +----------------------------------+  +-----------------------------+ |
| |          Metadata Index          |  | Package files (.deb / .rpm) | |
| | (Packages/Release hoac repodata) |  |         + chu ky GPG        | |
| +----------------------------------+  +-----------------------------+ |
+-----------------------------------------------------------------------+
```

Đọc sơ đồ: máy client không lưu trữ danh sách package đầy đủ — chỉ giữ một **bản cache của metadata index**, cần đồng bộ định kỳ. Repository server tách biệt rõ hai phần: metadata index (nhẹ, tải nhanh, chứa thông tin phiên bản/dependency) và package file thật (nặng hơn nhiều, chỉ tải khi thực sự cần cài). Đây là lý do `apt update` (chỉ tải metadata) luôn nhanh hơn nhiều so với `apt install` (tải cả package thật).

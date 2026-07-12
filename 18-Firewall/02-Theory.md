---
title: "02 - Theory"
module: 18
tags: [linux, sysadmin, module-18, theory, nftables, firewalld]
---

# 02 — Lý thuyết: netfilter, nftables, Stateful Firewall

## netfilter — framework lọc gói tin trong kernel

`netfilter` là framework tích hợp sẵn trong kernel Linux, cung cấp các "hook" (điểm móc) tại nhiều giai đoạn khác nhau khi một gói tin đi qua hệ thống mạng của kernel — cho phép chương trình userspace (như `nftables`) chèn rule kiểm tra/lọc/sửa đổi gói tin tại đúng thời điểm cần thiết.

## nftables — công nghệ lọc gói tin thế hệ hiện tại

`nftables` thay thế `iptables` làm backend chuẩn từ khoảng 2019-2020 trở đi (RHEL 8+, Debian 10+, Ubuntu 20.10+) — cú pháp thống nhất cho cả IPv4/IPv6 (khác `iptables` cần `ip6tables` riêng), hiệu năng tốt hơn nhờ cấu trúc rule tối ưu hơn.

> [!note] `iptables` hiện đại thực chất chạy trên nền `nftables`
> Trên hầu hết distro hiện đại, gõ lệnh `iptables` không còn chạm vào kernel module iptables gốc — nó đi qua lớp tương thích **`iptables-nft`**, dịch cú pháp iptables sang rule nftables tương ứng. Đây là lý do một sysadmin quen cú pháp `iptables` cũ vẫn dùng được, nhưng nên chuyển dần sang học `nftables`/`firewalld`/`ufw` trực tiếp vì đó mới là kiến trúc thật đang chạy bên dưới.

## Table, Chain, Rule — cấu trúc cơ bản của nftables

| Khái niệm | Vai trò |
|---|---|
| Table | Nhóm chain theo họ giao thức (`ip`, `ip6`, `inet` cho cả hai) |
| Chain | Nhóm rule theo điểm hook (ví dụ `input` cho gói tin đến, `output` cho gói tin đi ra, `forward` cho gói tin định tuyến qua) |
| Rule | Điều kiện cụ thể + hành động (`accept`, `drop`, `reject`) |

## Stateful vs Stateless Firewall

| Loại | Cơ chế | Ưu điểm |
|---|---|---|
| Stateless | Kiểm tra **từng gói tin độc lập**, không nhớ ngữ cảnh kết nối trước đó | Đơn giản, nhanh, nhưng phải viết rule cho cả 2 chiều thủ công |
| Stateful | Theo dõi **trạng thái kết nối** (connection tracking — `conntrack`), tự động biết gói tin nào là phản hồi hợp lệ của một kết nối đã cho phép | An toàn và tiện hơn nhiều — chỉ cần cho phép traffic đi ra, phản hồi tương ứng tự động được chấp nhận |

Hầu hết firewall hiện đại (kể cả `nftables`/`firewalld`/`ufw`) đều **stateful theo mặc định** — dùng khái niệm connection state (`NEW`, `ESTABLISHED`, `RELATED`) để quyết định.

## Zone — khái niệm của `firewalld`

`firewalld` (RHEL-family) tổ chức rule theo **zone** — mỗi zone đại diện một mức độ tin cậy khác nhau, mỗi network interface được gán vào đúng một zone:

| Zone | Mức tin cậy | Ví dụ dùng khi nào |
|---|---|---|
| `trusted` | Cao nhất, chấp nhận mọi kết nối | Mạng nội bộ hoàn toàn tin cậy |
| `public` | Mặc định cho interface mới, chỉ cho phép dịch vụ được khai báo tường minh | Server tiếp xúc Internet |
| `drop` | Chặn mọi thứ, không phản hồi gì | Môi trường cực kỳ nhạy cảm |

## Nguyên tắc Default-Deny

Chiến lược bảo mật chuẩn: **mặc định chặn mọi traffic đến**, chỉ mở tường minh những port/dịch vụ thực sự cần thiết — ngược lại với "default-allow rồi chặn từng thứ nguy hiểm" (dễ bỏ sót). `ufw`, `firewalld` (zone `public`), và cấu hình `nftables` khuyến nghị đều theo triết lý này.

## Ưu điểm và Nhược điểm: `firewalld` vs `ufw` vs `nft` trực tiếp

| Tiêu chí | `firewalld` | `ufw` | `nft` (trực tiếp) |
|---|---|---|---|
| Độ phức tạp | Trung bình (khái niệm zone) | Thấp nhất, cú pháp rất đơn giản | Cao nhất, cần hiểu table/chain/rule |
| Linh hoạt | Tốt, hỗ trợ zone đa cấp | Hạn chế cho tình huống phức tạp | Toàn quyền kiểm soát chi tiết nhất |
| Distro phổ biến | RHEL-family (mặc định) | Ubuntu/Debian (phổ biến, không phải mặc định cài sẵn nhưng chuẩn khuyến nghị) | Cả hai, khi cần rule tùy biến sâu |
| Áp dụng thay đổi không ngắt kết nối | Có (`--reload` không drop connection tracking) | Có | Cần cẩn thận với rule đang áp dụng |

## FAQ

**Hỏi: `firewalld`/`ufw` và `nftables` có xung đột nhau không nếu dùng cùng lúc?**
Trả lời: Không — `firewalld` và `ufw` đều là **frontend** sinh ra rule `nftables` bên dưới, không phải công nghệ riêng biệt cạnh tranh với `nftables`. Vấn đề chỉ phát sinh nếu bạn dùng **cả `firewalld` lẫn `ufw` cùng lúc** trên cùng một máy (hai frontend độc lập, không biết về nhau, dễ ghi đè/xung đột rule) — luôn chỉ chọn một frontend duy nhất cho mỗi server.

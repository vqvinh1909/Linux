---
title: "07 - Interview Questions"
module: 15
tags: [linux, sysadmin, module-15, interview]
---

# 07 — Câu hỏi phỏng vấn

1. Giải thích 4 tầng của mô hình TCP/IP và ví dụ giao thức mỗi tầng.
2. `192.168.1.0/26` có bao nhiêu host khả dụng? Địa chỉ mạng và broadcast là gì?
3. Phân biệt TCP và UDP. Cho ví dụ ứng dụng phù hợp với mỗi loại.
4. ARP dùng để làm gì? Vì sao nó chỉ hoạt động trong cùng mạng LAN?
5. Khi máy nguồn gửi gói tin tới đích ở mạng khác, MAC address nào thực sự được phân giải qua ARP?
6. Netplan, `systemd-networkd`, NetworkManager quan hệ với nhau thế nào trên Ubuntu hiện đại?
7. Vì sao nên dùng `netplan try` thay vì `netplan apply` khi sửa cấu hình mạng qua SSH?
8. Nêu quy trình chẩn đoán "không kết nối được Internet" theo đúng thứ tự tầng.
9. `ss -tulnp` cho biết những thông tin gì?
10. Giải thích hiện tượng xung đột IP (IP conflict) và cách chẩn đoán.

## Đáp án gợi ý (tự chấm)

1. Application (HTTP, SSH, DNS) → Transport (TCP, UDP) → Internet (IP, ICMP, ARP) → Link (Ethernet, Wi-Fi). Mỗi tầng đóng gói thêm header riêng khi dữ liệu đi xuống.
2. `/26` = 6 bit host = 2^6-2 = 62 host khả dụng. Địa chỉ mạng: `192.168.1.0`. Địa chỉ broadcast: `192.168.1.63`.
3. TCP: hướng kết nối, đảm bảo tin cậy (bắt tay 3 bước, phát lại gói mất) — dùng cho HTTP/SSH/truyền file. UDP: không kết nối, nhanh, không đảm bảo — dùng cho DNS query, streaming, game online.
4. ARP phân giải IP sang MAC address trong cùng mạng LAN. Nó dùng broadcast, mà broadcast không vượt qua router — nên chỉ hoạt động trong phạm vi một mạng LAN, không hoạt động xuyên mạng.
5. MAC address của **default gateway** (router), không phải MAC của đích thật ở mạng khác — gateway là bên tiếp tục định tuyến gói tin đi tiếp.
6. Netplan là lớp cấu hình trừu tượng đọc YAML từ `/etc/netplan/`, render ra cấu hình cho backend thực tế: `systemd-networkd` (mặc định trên server) hoặc NetworkManager (mặc định trên desktop, tích hợp hai chiều với Netplan từ Ubuntu 23.10+).
7. Vì nếu cấu hình sai làm mất kết nối SSH, `netplan try` tự động rollback về cấu hình cũ sau 120 giây nếu không có xác nhận — tránh bị khóa ngoài server hoàn toàn (locked out), phải can thiệp qua console vật lý mới sửa được.
8. Kiểm tra địa chỉ IP hợp lệ → có default gateway → ping được gateway → ping được IP ngoài Internet (loại trừ DNS) → phân giải được tên miền (kiểm tra DNS) — đi từ tầng thấp lên cao để khoanh vùng chính xác.
9. Danh sách socket TCP (`-t`) và UDP (`-u`) đang lắng nghe (`-l`), hiển thị số cổng thay vì tên (`-n`), kèm tên tiến trình sở hữu (`-p`) — dùng để kiểm tra dịch vụ nào đang mở cổng nào.
10. Hai máy trong cùng mạng LAN được gán trùng một địa chỉ IP, gây kết nối chập chờn/mất kết nối đột ngột. Chẩn đoán bằng `ip neigh show` hoặc `arping -D` để phát hiện có máy khác đang phản hồi cùng địa chỉ IP.

---
title: "07 - Interview Questions"
module: 18
tags: [linux, sysadmin, module-18, interview]
---

# 07 — Câu hỏi phỏng vấn

1. Giải thích quan hệ giữa `nftables`, `iptables-nft`, và `firewalld`/`ufw`.
2. Phân biệt firewall stateful và stateless. Vì sao stateful tiện hơn cho hầu hết trường hợp?
3. Giải thích khái niệm zone trong `firewalld`. Cho ví dụ khi nào dùng zone `public` vs `trusted`.
4. Vì sao phải mở port SSH trước khi bật firewall trên server đang truy cập từ xa?
5. `--permanent` trong `firewall-cmd` có hiệu lực ngay không? Cần thêm bước nào?
6. Phân biệt "connection timeout" và "connection refused" khi debug firewall.
7. Giải thích nguyên tắc default-deny. Vì sao nó tốt hơn default-allow?
8. Vì sao không nên cài cả `ufw` và `firewalld` cùng lúc trên một máy?
9. `ct state established,related accept` trong rule `nftables` dùng để làm gì?
10. Giải thích khái niệm "defense in depth" áp dụng vào host-based firewall.

## Đáp án gợi ý (tự chấm)

1. `nftables` là công nghệ lọc gói tin ở kernel (thay thế iptables từ ~2019-2020). `iptables-nft` là lớp tương thích dịch cú pháp iptables cũ sang rule nftables. `firewalld`/`ufw` là frontend cấp cao sinh ra rule nftables, dễ dùng hơn cho công việc hàng ngày — tất cả cuối cùng đều hội tụ về nftables trong kernel.
2. Stateless kiểm tra từng gói tin độc lập, phải viết rule cho cả hai chiều thủ công. Stateful theo dõi trạng thái kết nối (connection tracking), tự động biết gói phản hồi hợp lệ — chỉ cần cho phép traffic đi ra là đủ, tiện và an toàn hơn.
3. Zone đại diện mức độ tin cậy của một network interface. `public`: mặc định cho interface tiếp xúc mạng ngoài, chỉ mở dịch vụ khai báo tường minh. `trusted`: mạng nội bộ hoàn toàn tin cậy, chấp nhận mọi kết nối.
4. Vì bật firewall áp dụng chính sách deny-incoming ngay lập tức; nếu chưa có rule cho phép SSH, phiên SSH hiện tại (và mọi lần thử kết nối sau) sẽ bị chặn ngay, tự khóa mình ngoài server.
5. Không — `--permanent` chỉ ghi vào cấu hình lưu trữ, chưa áp dụng runtime. Cần `firewall-cmd --reload` để áp dụng.
6. Timeout: không có phản hồi gì, thường do rule `drop` hoặc dịch vụ không chạy. Connection refused: có phản hồi từ chối ngay, thường do rule `reject` hoặc không có gì lắng nghe ở port đó (không phải do firewall).
7. Default-deny: mặc định chặn mọi thứ, chỉ mở tường minh cái cần thiết — không bỏ sót vì mọi thứ ngoài danh sách cho phép đều bị chặn. Default-allow: mặc định cho phép, phải nhớ chặn từng thứ nguy hiểm — dễ bỏ sót một dịch vụ không cần thiết đang public.
8. Vì cả hai độc lập ghi rule vào cùng một nftables backend mà không biết về nhau, gây khó dự đoán/xung đột hành vi thực tế — luôn chỉ dùng một frontend duy nhất mỗi server.
9. Cho phép traffic phản hồi của một kết nối đã được thiết lập/liên quan đi qua mà không cần rule riêng cho từng chiều — tận dụng cơ chế stateful, đơn giản hóa đáng kể việc viết rule.
10. Không chỉ dựa vào một lớp phòng thủ duy nhất (ví dụ firewall trung tâm) — mỗi máy tự có firewall riêng (host-based) chỉ mở đúng port cần cho vai trò của nó, để nếu một lớp phòng thủ bị vượt qua, vẫn còn lớp khác chặn lại.

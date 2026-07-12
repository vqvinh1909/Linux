---
title: "07 - Interview Questions"
module: 23
tags: [linux, sysadmin, module-23, interview]
---

# 07 — Câu hỏi phỏng vấn

1. Giải thích quy tắc 3-2-1. Vì sao mở rộng thành 3-2-1-1-0 trong bối cảnh ransomware hiện nay?
2. Phân biệt Full, Incremental, Differential backup — đánh đổi giữa dung lượng, thời gian backup, thời gian restore.
3. Vì sao chuỗi Incremental rủi ro hơn Differential khi restore?
4. RTO và RPO là gì? Chúng ảnh hưởng như thế nào đến thiết kế chiến lược backup?
5. Giải thích cơ chế `rsync --link-dest`. Vì sao nó kết hợp được ưu điểm của cả Full và Incremental?
6. Vì sao `dd` được coi là công cụ nguy hiểm nếu dùng không cẩn thận?
7. Vì sao RAID không được coi là backup?
8. Bước nào trong quy trình backup thường bị bỏ qua nhất, và hậu quả là gì?
9. `chattr +i` có phải là giải pháp immutable backup thật sự không? Vì sao?
10. Nếu được giao thiết kế chiến lược backup cho một hệ thống 3 tầng (web, database, storage), bạn sẽ đặt RPO/RTO khác nhau cho từng tầng như thế nào và vì sao?

## Đáp án gợi ý (tự chấm)

1. 3 bản sao, 2 loại phương tiện lưu trữ, 1 bản off-site. Mở rộng thêm 1 bản immutable/air-gapped (chống ransomware xóa/mã hóa cả backup) và 0 lỗi sau kiểm thử restore (đảm bảo backup thực sự dùng được) — vì ransomware hiện đại thường tấn công thẳng vào hệ thống backup trước khi mã hóa dữ liệu chính.
2. Full: copy toàn bộ, dung lượng lớn nhất, backup lâu nhất, restore nhanh nhất. Incremental: chỉ copy thay đổi từ lần backup gần nhất, dung lượng nhỏ nhất, backup nhanh nhất, restore chậm/phức tạp nhất (cần toàn bộ chuỗi). Differential: chỉ copy thay đổi từ lần Full gần nhất, cân bằng giữa hai loại trên.
3. Vì mỗi bản Incremental phụ thuộc vào toàn bộ chuỗi trước nó (Full + mọi Incremental trung gian) — một mắt xích hỏng làm toàn bộ chuỗi từ đó trở đi không khôi phục được. Differential luôn chỉ phụ thuộc trực tiếp Full gần nhất, không có tính dây chuyền.
4. RTO (Recovery Time Objective): thời gian tối đa chấp nhận được để khôi phục hệ thống. RPO (Recovery Point Objective): lượng dữ liệu tối đa chấp nhận mất, tính theo thời gian từ bản backup gần nhất. RPO thấp đòi hỏi backup thường xuyên hơn; RTO thấp đòi hỏi chiến lược restore nhanh (ưu tiên Full/snapshot thay vì chuỗi Incremental dài).
5. `--link-dest` tạo hard link cho file không thay đổi thay vì copy lại, chỉ copy thật sự phần dữ liệu thay đổi. Kết quả: mỗi thư mục backup trông như một bản Full đầy đủ (dễ restore, chỉ cần copy nguyên thư mục) nhưng dung lượng thực tế trên đĩa chỉ tăng theo phần thay đổi (tiết kiệm như Incremental).
6. Vì `dd` ghi đè trực tiếp ở mức block, không có xác nhận, không hiểu ngữ cảnh dữ liệu — gõ nhầm `if`/`of` hoặc device path sẽ ghi đè và mất dữ liệu vĩnh viễn, không có undo.
7. Vì RAID chỉ bảo vệ khỏi lỗi phần cứng (ổ đĩa hỏng); mọi lỗi con người, bug ứng dụng, ransomware được nhân bản/ghi ngay lập tức lên toàn bộ mảng RAID, không có cách "quay lại" trạng thái trước đó.
8. Kiểm thử restore định kỳ — nhiều tổ chức chạy backup hàng đêm nhiều năm nhưng chưa từng restore-test, dẫn đến phát hiện backup hỏng/không dùng được đúng lúc cần dùng thật, khi đã quá muộn.
9. Không hoàn toàn — `chattr +i` chỉ là cờ immutable ở mức filesystem, root vẫn có thể gỡ bằng `chattr -i`. Immutable thật sự (WORM, Object Lock trên cloud) được thiết kế để không thể gỡ bỏ được kể cả bởi tài khoản có quyền quản trị cao nhất trong khoảng thời gian quy định.
10. Ví dụ đáp án: tầng database (dữ liệu giao dịch, thay đổi liên tục) cần RPO rất thấp (backup/replication gần như liên tục) và RTO thấp (ưu tiên phục hồi nhanh, có thể dùng replica). Tầng web (mã nguồn, ít thay đổi, thường có trong version control) có thể chấp nhận RPO/RTO cao hơn vì dễ triển khai lại từ source. Tầng storage/file chia sẻ tùy mức độ quan trọng của dữ liệu người dùng, thường ở giữa hai tầng trên.

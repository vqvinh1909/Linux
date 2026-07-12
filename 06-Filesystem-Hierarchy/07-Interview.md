---
title: "07 - Interview Questions"
module: 06
tags: [linux, sysadmin, module-06, interview]
---

# 07 — Câu hỏi phỏng vấn

1. Inode là gì? Nó lưu trữ những thông tin gì và không lưu trữ thông tin gì?
2. Phân biệt hard link và soft link. Cho ví dụ tình huống nên dùng loại nào.
3. Vì sao xóa file gốc không làm mất dữ liệu nếu file đó còn hard link khác?
4. Vì sao symlink có thể trỏ qua filesystem/partition khác nhưng hard link thì không?
5. `mv` trong cùng filesystem và khác filesystem khác nhau như thế nào về mặt cơ chế? Vì sao có sự khác biệt tốc độ?
6. Giải thích hiện tượng "hết dung lượng ghi được dù `df -h` báo còn trống". Cách chẩn đoán và khắc phục?
7. `/bin` và `/usr/bin` khác nhau thế nào trên distro hiện đại? "usrmerge" là gì?
8. Nêu vai trò của `/etc`, `/var`, `/opt`, `/run`. Vì sao không nên gom hết dữ liệu ứng dụng vào một thư mục duy nhất?
9. Lệnh nào dùng để tìm tất cả các hard link cùng trỏ tới một inode? Giải thích cách hoạt động.
10. Sự khác nhau giữa timestamp `Modify` và `Change` trong output của `stat` là gì?

## Đáp án gợi ý (tự chấm)

1. Inode lưu metadata (quyền, chủ sở hữu, kích thước, timestamp, con trỏ data block) và số inode; **không** lưu tên file — tên chỉ nằm trong bảng ánh xạ của thư mục.
2. Hard link: thêm tên trỏ cùng inode, cùng filesystem, an toàn khi xóa 1 tên. Soft link: file riêng chứa đường dẫn, có thể trỏ qua filesystem khác/tới thư mục, dễ gãy.
3. Vì `rm` chỉ giảm link count của inode; dữ liệu chỉ giải phóng khi link count về 0.
4. Vì hard link dựa trên số inode, mà số inode chỉ có ý nghĩa duy nhất trong phạm vi một filesystem; symlink chỉ là chuỗi văn bản nên không bị ràng buộc này.
5. Cùng filesystem: chỉ đổi entry trong bảng thư mục (metadata operation, tức thời). Khác filesystem: phải copy toàn bộ data block sang nơi mới rồi xóa bản gốc (I/O operation, chậm theo kích thước file).
6. Do cạn inode (không phải cạn byte) — thường vì có quá nhiều file nhỏ. Chẩn đoán bằng `df -i`; khắc phục bằng xóa file thừa hoặc format lại với `-N` lớn hơn.
7. Trên hệ thống dùng usrmerge, `/bin` chỉ là symlink trỏ vào `/usr/bin`; mục đích để `/usr` có thể mount read-only/chia sẻ mà lệnh cơ bản vẫn sẵn có sớm trong quá trình boot.
8. `/etc` = config, `/var` = dữ liệu biến đổi (log/cache), `/opt` = phần mềm bổ sung, `/run` = dữ liệu runtime tạm (tmpfs). Tách riêng giúp backup có chọn lọc, phân quyền đúng mức, và tuân thủ FHS để công cụ hệ thống (logrotate, backup script) hoạt động đúng như kỳ vọng.
9. `find / -inum <so_inode>` — duyệt toàn bộ cây, so khớp số inode của từng entry.
10. `Modify` = thời điểm **nội dung** file thay đổi; `Change` = thời điểm **metadata** (inode) thay đổi (bao gồm cả khi chỉ đổi quyền/chủ sở hữu mà nội dung không đổi).

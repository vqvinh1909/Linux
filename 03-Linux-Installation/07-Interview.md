---
title: "07 - Interview Questions"
module: 03
tags: [linux, sysadmin, module-03, interview]
---

# 07 — Câu hỏi phỏng vấn

## Câu hỏi Junior

1. **MBR và GPT khác nhau ở điểm nào quan trọng nhất?**
   *Đáp án tham khảo:* MBR giới hạn tối đa 2TB và 4 phân vùng chính, không có bản sao dự phòng. GPT không giới hạn 2TB thực tế, hỗ trợ tới 128 phân vùng, có bản sao dự phòng ở cuối đĩa, và yêu cầu UEFI.

2. **Filesystem mặc định của Ubuntu Server và của Rocky Linux/RHEL là gì?**
   *Đáp án tham khảo:* Ubuntu Server mặc định ext4, Rocky Linux/RHEL mặc định XFS.

3. **Netinstall ISO khác Full/DVD ISO như thế nào?**
   *Đáp án tham khảo:* Netinstall rất nhỏ, tải phần lớn gói qua internet lúc cài. Full/DVD chứa sẵn toàn bộ gói phổ biến, cài được không cần internet.

4. **Kể tên installer tương ứng với Ubuntu, Debian, và RHEL-family.**
   *Đáp án tham khảo:* Ubuntu dùng Subiquity, Debian dùng Debian-installer (d-i), RHEL/Rocky/AlmaLinux dùng Anaconda.

5. **Vì sao phải xác minh checksum SHA256 của file ISO trước khi dùng?**
   *Đáp án tham khảo:* Đảm bảo file không bị hỏng khi tải hoặc bị thay đổi bởi bên thứ ba, tránh cài đặt từ nguồn không toàn vẹn/không đáng tin.

## Câu hỏi Mid-level

6. **Kickstart, Autoinstall, Preseed dùng để làm gì và vì sao doanh nghiệp cần chúng?**
   *Đáp án tham khảo:* Đây là các cơ chế cài đặt tự động (unattended install) tương ứng của RHEL-family, Ubuntu, Debian — trả lời trước mọi câu hỏi installer qua một file cấu hình, giúp cài đặt nhất quán, nhanh, và có thể review/tái sử dụng ở quy mô nhiều máy chủ, thay vì lặp lại thao tác tay dễ sai lệch.

7. **Điều gì xảy ra trên đĩa ngay khi installer bắt đầu ghi partition table, và tại sao bước này nguy hiểm?**
   *Đáp án tham khảo:* Cấu trúc GPT/MBR mới được ghi đè lên đầu đĩa, xóa cấu trúc phân vùng cũ ngay lập tức và không thể hoàn tác — dữ liệu cũ trên đĩa mất ngay tại bước này, trước cả khi copy file hệ thống mới.

8. **Vì sao Anaconda không tự bật network như Subiquity, và điều này ảnh hưởng gì tới quy trình cài đặt?**
   *Đáp án tham khảo:* Đây là khác biệt thiết kế giữa hai installer — Anaconda yêu cầu người dùng chủ động bật interface trong màn hình Network & Hostname. Nếu bỏ qua, hệ thống cài xong sẽ không tự có mạng, ảnh hưởng tới việc cài gói qua network trong lúc cài hoặc cập nhật ngay sau khi cài.

## Câu hỏi thực chiến

9. **Bạn cần cài đặt giống hệt nhau cho 50 máy chủ mới trong một đợt triển khai. Bạn sẽ đề xuất quy trình nào, và giải thích lý do không dùng cài đặt thủ công từng máy?**
   *Đáp án tham khảo:* Đề xuất Kickstart (nếu RHEL-family) hoặc Autoinstall (nếu Ubuntu), viết một file cấu hình chuẩn hóa, review qua Git, kết hợp PXE boot nếu là phần cứng thật để không cần USB vật lý cho từng máy. Cài thủ công 50 máy vừa chậm vừa có rủi ro cao sai lệch cấu hình giữa các máy, khó audit lại đã cấu hình gì.

10. **Trong lúc cài đặt trên phần cứng thật có 2 ổ đĩa (1 ổ hệ thống cũ có dữ liệu, 1 ổ mới trống), bạn sẽ làm gì trước khi xác nhận bước phân vùng để tránh mất dữ liệu?**
    *Đáp án tham khảo:* Xác nhận kỹ serial number/kích thước của từng ổ đĩa hiển thị trong installer khớp với ổ đĩa vật lý dự định; nếu có thể, rút tạm ổ đĩa chứa dữ liệu quan trọng ra khỏi máy trong lúc cài để loại trừ hoàn toàn khả năng chọn nhầm; không bao giờ vội xác nhận bước phân vùng khi chưa chắc chắn 100%.

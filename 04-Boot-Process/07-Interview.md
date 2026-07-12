---
title: "07 - Interview Questions"
module: 04
tags: [linux, sysadmin, module-04, interview]
---

# 07 — Câu hỏi phỏng vấn

## Câu hỏi Junior

1. **Liệt kê theo đúng thứ tự các giai đoạn chính của quá trình boot Linux.**
   *Đáp án tham khảo:* Power On → POST → Firmware (BIOS/UEFI) → Bootloader (GRUB2) → Kernel + initramfs → switch_root → init/systemd (PID 1) → Target → Login prompt.

2. **BIOS và UEFI khác nhau ở điểm nào quan trọng nhất?**
   *Đáp án tham khảo:* BIOS chạy chế độ 16-bit real mode, dùng MBR, không có Secure Boot. UEFI chạy 32/64-bit, khuyến nghị dùng GPT, hỗ trợ Secure Boot, khởi tạo phần cứng nhanh hơn.

3. **initramfs là gì và tại sao cần nó?**
   *Đáp án tham khảo:* Filesystem tạm nạp vào RAM cùng kernel, chứa driver cần thiết (LVM, RAID, mã hóa...) để mount được root filesystem thật — giải quyết nghịch lý cần driver để đọc root nhưng driver lại nằm trong root.

4. **PID 1 là gì?**
   *Đáp án tham khảo:* Tiến trình đầu tiên chạy trong user space sau khi kernel khởi động xong, là tổ tiên của mọi tiến trình khác trên hệ thống, thường là systemd trên distro hiện đại.

5. **Không nên sửa file nào trực tiếp khi muốn tùy chỉnh GRUB, và nên sửa file nào thay vào đó?**
   *Đáp án tham khảo:* Không sửa `grub.cfg` (sinh tự động, sẽ bị ghi đè). Nên sửa `/etc/default/grub` rồi chạy lại lệnh sinh cấu hình (`update-grub` hoặc `grub2-mkconfig`).

## Câu hỏi Mid-level

6. **Giải thích lịch sử SysVinit → Upstart → systemd, vì sao mỗi giai đoạn ra đời.**
   *Đáp án tham khảo:* SysVinit chạy tuần tự script theo runlevel, đơn giản nhưng chậm. Upstart chuyển sang mô hình event-based, cải thiện tốc độ nhưng không được áp dụng rộng. systemd dùng mô hình dependency-based, song song hóa tối đa và socket activation, trở thành chuẩn chung của hầu hết distro lớn hiện nay.

7. **Rescue target và emergency target khác nhau ở điểm nào?**
   *Đáp án tham khảo:* Rescue target mount root (thường vẫn còn một số filesystem khác), cung cấp shell root với ít dịch vụ chạy. Emergency target tối giản hơn nữa, gần như không mount thêm gì ngoài root, dùng khi ngay cả rescue cũng không boot được — thường xảy ra tự động khi một mount bắt buộc trong fstab thất bại.

8. **Vì sao GRUB ở chế độ BIOS cần nhiều giai đoạn (boot.img, core.img) trong khi UEFI chỉ cần một file `.efi`?**
   *Đáp án tham khảo:* MBR chỉ có 446 byte cho boot code — quá nhỏ để chứa logic đọc filesystem phức tạp, nên GRUB phải chia nhiều giai đoạn, mỗi giai đoạn nạp giai đoạn tiếp theo lớn hơn. UEFI cho phép lưu trực tiếp một file `.efi` đầy đủ chức năng trong ESP (một filesystem FAT32 bình thường), không bị giới hạn không gian như MBR.

## Câu hỏi thực chiến

9. **Sau khi cập nhật kernel, server không boot được, báo lỗi không tìm thấy root filesystem. Quy trình chẩn đoán của bạn là gì?**
   *Đáp án tham khảo:* Boot tạm bằng kernel cũ hơn từ menu GRUB để vào được hệ thống; kiểm tra initramfs của kernel mới có thiếu module driver storage cần thiết không (`lsinitrd | grep <driver>`); sinh lại initramfs cho đúng kernel mới (`dracut --force` hoặc `update-initramfs -u`); khởi động lại xác nhận đã boot được bằng kernel mới.

10. **Một đồng nghiệp sửa `/etc/fstab` thêm một dòng mount sai rồi reboot, giờ hệ thống dừng ở shell tối giản không network. Bạn giải thích điều gì đang xảy ra và cách xử lý?**
    *Đáp án tham khảo:* Hệ thống đã tự chuyển sang `emergency.target` vì một mount bắt buộc trong `/etc/fstab` thất bại — đây là hành vi an toàn có chủ đích của systemd, không phải lỗi ngẫu nhiên. Xử lý: từ shell emergency, sửa lại dòng sai trong `/etc/fstab` (hoặc thêm `nofail` nếu mount đó không bắt buộc), khởi động lại.

11. **Bạn thấy dấu nhắc `grub rescue>` khi khởi động một server. Đồng nghiệp đề xuất cài lại toàn bộ hệ điều hành. Bạn có đồng ý không, vì sao?**
    *Đáp án tham khảo:* Chưa vội đồng ý — `grub rescue>` thường chỉ là lỗi ở tầng bootloader (GRUB không tìm thấy đúng vị trí cấu hình), không đồng nghĩa dữ liệu trong các phân vùng đã mất. Nên thử khôi phục bằng cách boot thủ công từ dấu nhắc rescue hoặc live environment, cài lại GRUB đúng vị trí (`grub-install`), trước khi cân nhắc phương án cài lại toàn bộ — vốn tốn thời gian và rủi ro mất dữ liệu hơn nhiều.

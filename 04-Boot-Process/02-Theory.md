---
title: "02 - Theory"
module: 04
tags: [linux, sysadmin, module-04, theory, bios, uefi, grub, initramfs, systemd]
---

# 02 — Lý thuyết: BIOS/UEFI, GRUB2, initramfs, Init

## Kiến thức nền: BIOS vs UEFI — hai thế hệ firmware khởi động

**Firmware** là phần mềm nhúng sẵn trên bo mạch chủ (mainboard), chạy đầu tiên khi bật máy, trước khi bất kỳ hệ điều hành nào được nạp. Đây là mảnh ghép đầu tiên trong chuỗi boot, đã nhắc sơ ở Module 00.

| Tiêu chí | BIOS (Legacy) | UEFI |
|---|---|---|
| Ra đời | Thập niên 1980, kiến trúc IBM PC | Đặc tả hiện đại (kế thừa từ EFI của Intel), phổ biến từ khoảng 2010 trở đi |
| Chế độ CPU khi chạy | 16-bit real mode (giới hạn nặng) | 32/64-bit, không giới hạn bởi real mode |
| Partition table yêu cầu | MBR (hỗ trợ tốt nhất) | GPT (khuyến nghị, dù vẫn hỗ trợ MBR qua chế độ CSM) |
| Cách tìm bootloader | Đọc 446 byte boot code đầu tiên của MBR, thực thi trực tiếp | Đọc file `.efi` từ **EFI System Partition** (ESP) theo đường dẫn chuẩn hoặc theo boot entry đã đăng ký |
| Bảo mật khởi động | Không có cơ chế xác thực bootloader | Hỗ trợ **Secure Boot** — chỉ chạy bootloader có chữ ký số hợp lệ |
| Tốc độ khởi tạo phần cứng | Chậm hơn (tuần tự) | Nhanh hơn (có thể khởi tạo song song) |

> [!note] "Boot Manager" của UEFI khác GRUB như thế nào
> UEFI tự nó **đã có** một boot manager tối giản (đọc được danh sách boot entry lưu trong NVRAM, mỗi entry trỏ tới một file `.efi`). Về lý thuyết, UEFI có thể tự boot thẳng kernel Linux (nếu kernel được build hỗ trợ EFISTUB) mà không cần GRUB. Trong thực tế, hầu hết distro vẫn dùng GRUB2 (đóng gói dưới dạng file `.efi` đặt trong ESP) vì GRUB cung cấp menu chọn nhiều kernel/hệ điều hành, khả năng sửa tham số boot tạm thời, và tương thích ngược tốt hơn.

## GRUB2 — GRand Unified Bootloader version 2

### Vì sao cần một bootloader thay vì kernel tự chạy thẳng

Firmware (BIOS/UEFI) chỉ biết đọc và thực thi một đoạn code rất nhỏ ở vị trí cố định — không đủ thông minh để hiểu cấu trúc filesystem phức tạp, hiển thị menu chọn kernel, hay truyền tham số boot. GRUB2 lấp khoảng trống này: nó là chương trình trung gian đủ thông minh để đọc filesystem, tìm đúng file kernel, nạp initramfs, và chuyển quyền điều khiển cho kernel kèm tham số cần thiết.

### Kiến trúc GRUB2 (chế độ BIOS/MBR — nhiều giai đoạn vì không gian 446 byte quá nhỏ)

| Giai đoạn | Vị trí lưu | Vai trò |
|---|---|---|
| **boot.img** | 446 byte đầu MBR | Cực kỳ tối giản — chỉ đủ để tìm và nạp `core.img` |
| **core.img** | Vùng trống ngay sau MBR (trước phân vùion đầu tiên) hoặc trong `/boot` | Chứa driver filesystem tối thiểu, đủ để đọc được `/boot/grub2/` |
| **Normal module + grub.cfg** | Trong filesystem `/boot` | Đọc file cấu hình, hiển thị menu, nạp kernel + initramfs thật |

Với UEFI, quy trình đơn giản hơn: file `grubx64.efi` (đã gộp sẵn phần lớn chức năng) được đặt trực tiếp trong ESP, UEFI boot manager gọi thẳng file này — không cần chuỗi boot.img/core.img nhiều giai đoạn như BIOS.

### File cấu hình `grub.cfg`

Đây là file **được sinh tự động**, không nên sửa tay trực tiếp — sửa sai sẽ mất khi file được sinh lại. Thay vào đó, sysadmin sửa file nguồn ở `/etc/default/grub` hoặc thêm script vào `/etc/grub.d/`, rồi chạy lại lệnh sinh cấu hình (khác nhau theo distro — trình bày ở [[04-Commands]]).

## initramfs (Initial RAM Filesystem) — vì sao kernel cần một filesystem tạm trước khi vào filesystem thật

Đây là khái niệm hay bị bỏ qua nhưng cực kỳ quan trọng để hiểu lỗi boot. Vấn đề: kernel cần driver để đọc filesystem thật chứa root (`/`) — nhưng nếu root nằm trên một cấu hình phức tạp (LVM, RAID phần mềm, mã hóa disk, hoặc filesystem không được build sẵn (built-in) vào kernel mà chỉ có dưới dạng module), kernel **chưa thể** đọc được root ngay từ đầu, vì driver cần thiết chính lại nằm... trong root đó — một nghịch lý con gà quả trứng.

**initramfs** giải quyết nghịch lý này: đây là một filesystem nhỏ, nén, được nạp thẳng vào RAM cùng lúc với kernel (không cần đọc từ đĩa qua driver phức tạp), chứa sẵn các kernel module cần thiết (driver LVM, RAID, mã hóa, filesystem...) và một bộ công cụ tối thiểu. Kernel boot vào initramfs trước, dùng nó để nạp đúng driver cần thiết, tìm và mount root filesystem thật, rồi thực hiện **switch_root** — chuyển hẳn sang filesystem thật và giải phóng bộ nhớ đã dùng cho initramfs.

| Distro | Công cụ sinh initramfs |
|---|---|
| RHEL-family (Rocky, AlmaLinux, RHEL) | **dracut** |
| Debian / Ubuntu | **initramfs-tools** (lệnh `update-initramfs`) |

> [!tip] Liên hệ thực tế
> Đây là lý do sau khi thêm ổ đĩa mới vào một LVM Volume Group chứa root, hoặc đổi driver storage, đôi khi cần chạy lại lệnh sinh initramfs (`dracut` hoặc `update-initramfs`) — nếu không, initramfs cũ không có driver cần thiết để nhận diện cấu hình mới, gây lỗi không boot được. Sẽ thực hành cụ thể khi học LVM ở Module 20.

## Init — Tiến trình đầu tiên, PID 1

Sau khi initramfs hoàn tất switch_root, kernel khởi chạy tiến trình đầu tiên trong không gian người dùng (user space), luôn mang **PID 1**, gọi là **init**. Đây là "tổ tiên" của mọi tiến trình khác trên hệ thống (đã nhắc khái niệm PPID ở Module 00, giờ giải thích tiến trình gốc của toàn bộ cây đó là gì).

### Lịch sử: SysVinit → Upstart → systemd

| Giai đoạn | Cơ chế | Đặc điểm |
|---|---|---|
| **SysVinit** (truyền thống, từ System V Unix) | Chạy tuần tự các script trong `/etc/init.d/` theo từng **runlevel** (0=halt, 1=single-user, 3=multi-user text, 5=multi-user graphical, 6=reboot) | Đơn giản, dễ hiểu, nhưng khởi động **chậm** (tuần tự, không song song) và không tự quản lý dependency giữa các service tốt |
| **Upstart** (giai đoạn chuyển tiếp, Canonical/Ubuntu phát triển) | Chuyển sang mô hình **event-based** (dịch vụ khởi động khi có sự kiện tương ứng xảy ra) | Cải thiện so với SysVinit nhưng không được các distro khác áp dụng rộng, dần bị thay thế |
| **systemd** (hiện tại, hầu hết distro lớn) | Mô hình **dependency-based + song song hóa tối đa**, dùng **unit** (không chỉ service mà cả socket, mount, timer...) | Khởi động nhanh hơn đáng kể nhờ song song hóa và **socket activation** (khởi động dịch vụ chỉ khi có kết nối tới, không cần chờ sẵn) |

> [!note] Vì sao chỉ giới thiệu ở đây, không học sâu ngay
> Kiến trúc unit, target, dependency đầy đủ của systemd được học chuyên sâu ở **Module 13 — systemd In-Depth**. Ở module này, chỉ cần đủ kiến thức để hiểu **target** là gì (tương đương khái niệm runlevel nhưng linh hoạt hơn) — đủ để thực hành Lab boot vào `rescue.target`/`emergency.target` khi chẩn đoán sự cố.

### Target quan trọng cần biết ngay để troubleshooting

| Target | Tương đương runlevel cũ | Vai trò |
|---|---|---|
| `rescue.target` | Runlevel 1 (single-user) | Chỉ mount root (thường ở chế độ read-only ban đầu) + shell root, tối thiểu dịch vụ chạy — dùng khi hệ thống có vấn đề nghiêm trọng cần sửa tay |
| `emergency.target` | — | Còn tối giản hơn rescue — hầu như không mount gì thêm ngoài root, dùng khi ngay cả rescue cũng không boot được |
| `multi-user.target` | Runlevel 3 | Chế độ vận hành bình thường, không giao diện đồ họa (phổ biến trên server) |
| `graphical.target` | Runlevel 5 | Chế độ vận hành bình thường có giao diện đồ họa |

## Ưu điểm và Nhược điểm: BIOS vs UEFI

| Tiêu chí | BIOS (Legacy) | UEFI |
|---|---|---|
| Tốc độ khởi tạo | Chậm hơn | Nhanh hơn |
| Bảo mật (Secure Boot) | Không có | Có |
| Giới hạn dung lượng đĩa boot | 2TB (do ràng buộc MBR) | Không giới hạn thực tế (dùng GPT) |
| Tương thích hệ thống rất cũ | Tốt hơn | Có thể cần chế độ CSM (giả lập Legacy) |
| Độ phức tạp cấu hình | Đơn giản hơn | Nhiều tùy chọn hơn (Secure Boot, boot entry NVRAM) |

## FAQ

**Hỏi: Kernel panic và lỗi GRUB khác nhau thế nào khi cùng biểu hiện "máy không boot"?**
Trả lời: Lỗi GRUB xảy ra **trước khi** kernel được nạp (ví dụ GRUB không tìm thấy file cấu hình hoặc file kernel) — thường hiện dấu nhắc `grub rescue>`. Kernel panic xảy ra **sau khi** kernel đã chạy nhưng gặp lỗi nghiêm trọng không thể phục hồi (đã học khái niệm ở Module 01) — thường kèm thông điệp kernel dài trên màn hình. Phân biệt đúng giai đoạn giúp khoanh vùng nguyên nhân nhanh hơn nhiều.

**Hỏi: Có thể có nhiều kernel cùng cài trên một hệ thống không, GRUB xử lý thế nào?**
Trả lời: Có — đây là thực hành phổ biến (giữ lại kernel cũ sau khi cập nhật, phòng trường hợp kernel mới có vấn đề). GRUB hiển thị menu liệt kê mọi kernel tìm thấy trong `/boot`, cho phép chọn boot vào kernel cụ thể, kể cả kernel không phải mặc định.

**Hỏi: initramfs và initrd có phải cùng một thứ không?**
Trả lời: Về mục đích thì có (đều là filesystem tạm trong RAM trước khi vào root thật), nhưng khác cơ chế lưu trữ nội bộ: **initrd** (cũ hơn) là một filesystem image nén hoàn chỉnh; **initramfs** (hiện đại, dùng phổ biến ngày nay) là một cpio archive nén, dùng cơ chế tmpfs — nhẹ và linh hoạt hơn. Trong giao tiếp hàng ngày, nhiều tài liệu vẫn dùng lẫn hai từ này.

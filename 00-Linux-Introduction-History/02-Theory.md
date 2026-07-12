---
title: "02 - Theory"
module: 00
tags: [linux, sysadmin, module-00, theory, history, licensing]
---

# 02 — Lý thuyết: Lịch sử và Triết lý

## Kiến thức nền: từ Unix đến GNU/Linux

### Unix (1969)

Unix ra đời năm 1969 tại Bell Labs (AT&T), do Ken Thompson, Dennis Ritchie và cộng sự phát triển. Đây không phải là chi tiết trang trí — nó là lý do vì sao Linux có cấu trúc như ngày nay:

- Unix được viết lại bằng ngôn ngữ C (thay vì Assembly) vào đầu thập niên 1970, khiến nó trở thành hệ điều hành **có thể chuyển đổi giữa các kiến trúc phần cứng khác nhau** (portable). Đây là lý do Linux ngày nay chạy được trên x86, ARM, RISC-V, v.v. mà không cần viết lại từ đầu.
- Unix thiết lập một triết lý thiết kế (trình bày chi tiết ở phần dưới) mà mọi hệ thống giống Unix (Unix-like), bao gồm Linux, đều kế thừa.
- Vì lý do pháp lý/thương mại, mã nguồn Unix gốc của AT&T **không phải phần mềm tự do**: người dùng phải trả phí bản quyền và không được tự do sửa đổi/phân phối lại mã nguồn.

### Sự phân mảnh Unix và nhu cầu về một hệ điều hành tự do

Suốt thập niên 1980, nhiều công ty phát triển các biến thể Unix của riêng mình (BSD, System V, HP-UX, AIX, SunOS...), dẫn tới tình trạng phân mảnh và các bản Unix thương mại có phí bản quyền cao. Điều này tạo ra động lực cho một phong trào xây dựng hệ điều hành **tương thích với Unix nhưng hoàn toàn tự do**.

### GNU Project (1983)

Năm 1983, Richard Stallman khởi xướng **GNU Project** (GNU là viết tắt đệ quy của "GNU's Not Unix") với mục tiêu xây dựng một hệ điều hành hoàn chỉnh, tương thích Unix, nhưng mã nguồn hoàn toàn tự do. Đến cuối thập niên 1980, GNU Project đã tạo ra hầu hết các thành phần cần thiết:

- GCC (GNU Compiler Collection) — trình biên dịch.
- GNU Coreutils (ls, cp, mv, cat, chmod...) — các lệnh cơ bản mà mọi sysadmin dùng hàng ngày.
- Bash (Bourne Again SHell) — shell mặc định của phần lớn distro hiện nay.
- GNU C Library (glibc) — thư viện chuẩn C mà hầu hết chương trình Linux liên kết tới.

> [!warning] Thiếu một mảnh ghép
> Đến đầu thập niên 1990, GNU Project có gần như đầy đủ một hệ điều hành **ngoại trừ một phần**: **kernel**. Dự án kernel của GNU (mang tên GNU Hurd) phát triển chậm và chưa hoàn thiện.

### Linux kernel (1991)

Năm 1991, Linus Torvalds, khi đó là sinh viên tại Đại học Helsinki (Phần Lan), bắt đầu viết một kernel mới, lấy cảm hứng từ MINIX (một hệ điều hành giáo dục nhỏ, giống Unix, do Andrew Tanenbaum viết ra để dạy học). Linus công bố dự án qua một bài đăng nổi tiếng trên nhóm tin Usenet `comp.os.minix` ngày 25/08/1991, ban đầu mô tả đây chỉ là "một sở thích, sẽ không lớn và chuyên nghiệp như GNU". Ông phát hành mã nguồn kernel này dưới giấy phép tự do.

Điều then chốt: **Linux (kernel) tự thân nó không phải là một hệ điều hành hoàn chỉnh.** Nó cần được kết hợp với các công cụ userland (phần lớn từ GNU Project) để trở thành một hệ điều hành có thể sử dụng được. Vì vậy, tên gọi đầy đủ và chính xác về mặt kỹ thuật là **GNU/Linux**, dù trong thực tế ngành công nghiệp thường gọi tắt là "Linux".

## Khái niệm cần phân biệt rõ ràng

| Thuật ngữ | Định nghĩa chính xác | Ví dụ |
|---|---|---|
| **Unix** | Một họ hệ điều hành có nguồn gốc từ Bell Labs 1969, và tập hợp các nguyên tắc thiết kế mà nó thiết lập. | System V, BSD, AIX |
| **GNU** | Một dự án phần mềm tự do khởi xướng 1983, cung cấp phần lớn công cụ userland (coreutils, bash, glibc, gcc). | `ls`, `bash`, `gcc` |
| **Linux (kernel)** | Nhân hệ điều hành do Linus Torvalds khởi tạo 1991, quản lý phần cứng, tiến trình, bộ nhớ, filesystem ở mức thấp nhất. | File `vmlinuz` trên đĩa |
| **Distro (bản phân phối)** | Một gói hoàn chỉnh gồm: Linux kernel + công cụ GNU/userland + package manager + trình cài đặt + cấu hình mặc định, do một tổ chức/cộng đồng đóng gói và duy trì. | Ubuntu, Debian, RHEL |

Sai lầm phổ biến: nói "cài Linux" khi thực tế đang cài "một distro dựa trên Linux kernel". Sysadmin cần dùng thuật ngữ chính xác vì trong công việc thực tế, bạn thường xuyên phải xác định: lỗi này nằm ở kernel, ở một gói GNU/userland, hay ở cấu hình riêng của distro.

## Giấy phép phần mềm (Licensing) — vì sao sysadmin cần quan tâm

Linux kernel được phát hành theo **GNU General Public License version 2 (GPLv2)**. Đây không phải chi tiết pháp lý xa vời — nó ảnh hưởng trực tiếp đến công việc vận hành:

- **Copyleft:** GPL yêu cầu bất kỳ ai phân phối lại phần mềm (hoặc bản sửa đổi của nó) cũng phải cung cấp mã nguồn kèm theo dưới cùng giấy phép. Đây là lý do các nhà cung cấp thiết bị (router, NAS, thiết bị nhúng...) dùng Linux thường phải công bố mã nguồn kernel họ dùng.
- **Miễn phí về giá (gratis) khác với tự do (libre):** Phần lớn phần mềm GNU/Linux miễn phí cả về giá lẫn quyền tự do sử dụng/sửa đổi/phân phối lại. Nhưng một số distro doanh nghiệp (ví dụ RHEL) có mô hình kinh doanh dựa trên **subscription hỗ trợ kỹ thuật**, trong khi mã nguồn vẫn tự do — đây là lý do tồn tại các bản "rebuild" miễn phí như Rocky Linux, AlmaLinux (giải thích chi tiết ở phần Distro Families).
- Với vai trò sysadmin doanh nghiệp, hiểu giấy phép giúp bạn tư vấn đúng cho tổ chức: khi nào cần mua subscription hỗ trợ (SLA, security patch cam kết), khi nào dùng bản miễn phí là đủ.

## Free Software vs Open Source — hai triết lý, không phải một từ đồng nghĩa

Đây là điểm hay bị gộp chung nhưng thực ra là hai phong trào có gốc rễ triết lý khác nhau, dù trong thực tế thường tạo ra cùng một loại giấy phép:

- **Free Software (Phần mềm tự do)** — khởi xướng bởi Richard Stallman và Free Software Foundation (FSF), đặt trọng tâm ở khía cạnh **đạo đức/quyền tự do của người dùng**: quyền chạy, nghiên cứu, sửa đổi, và chia sẻ lại phần mềm. Chữ "free" ở đây nghĩa là "tự do" (như "free speech"), không phải "miễn phí" (như "free beer") — đây là lý do cộng đồng FSF luôn nhấn mạnh câu "free as in freedom, not free as in beer".
- **Open Source (Mã nguồn mở)** — thuật ngữ ra đời năm 1998, khởi xướng bởi Open Source Initiative (OSI), đặt trọng tâm ở khía cạnh **thực dụng/kỹ thuật**: mã nguồn mở giúp phần mềm đáng tin cậy hơn, phát triển nhanh hơn nhờ nhiều người cùng đóng góp và kiểm tra.

Trong thực tế, phần lớn giấy phép (bao gồm GPL) được cả hai phong trào công nhận là hợp lệ, nên với vai trò sysadmin, hai thuật ngữ này thường dùng thay thế cho nhau. Tuy nhiên khi đọc tài liệu gốc (đặc biệt tài liệu của GNU Project hoặc FSF), cần hiểu GNU Project tự nhận mình là dự án "Free Software", không phải "Open Source" — đây là lựa chọn triết lý có chủ đích, không phải cách gọi tùy tiện.

## Triết lý thiết kế Unix/Linux

Đây là phần quan trọng nhất của module — triết lý này giải thích **vì sao** các lệnh Linux được thiết kế nhỏ, đơn giản, và kết hợp được với nhau, thay vì "vì sao lệnh A dùng cờ B" (chi tiết cờ lệnh sẽ học ở các module sau).

### 1. "Everything is a file" (Mọi thứ đều là file)

Trong Linux, không chỉ tài liệu văn bản là file. Thiết bị phần cứng (`/dev/sda`), tiến trình đang chạy (`/proc/<pid>`), thậm chí thông tin kernel (`/sys/...`) đều được biểu diễn dưới dạng file có thể đọc/ghi bằng các công cụ thông thường. Hệ quả thực tế: bạn có thể dùng `cat` để đọc thông tin CPU (`cat /proc/cpuinfo`) giống hệt cách đọc một file văn bản — không cần công cụ chuyên biệt. Chi tiết cơ chế `/proc` và `/sys` được trình bày ở [[03-Architecture]] và Module 01.

### 2. Công cụ nhỏ, làm một việc, làm tốt việc đó (Do one thing and do it well)

Thay vì một chương trình khổng lồ làm mọi việc, Unix/Linux ưu tiên nhiều chương trình nhỏ, mỗi chương trình chuyên một nhiệm vụ (`grep` chỉ tìm kiếm, `sort` chỉ sắp xếp, `cut` chỉ cắt cột). Sức mạnh nằm ở khả năng **kết hợp** các công cụ nhỏ này qua cơ chế pipe (`|`) để giải quyết bài toán phức tạp — sẽ thực hành sâu ở Module 07 (Text Processing Tools).

### 3. Ưu tiên văn bản thuần (Plain text) làm giao diện phổ quát

Cấu hình hệ thống, log, dữ liệu trao đổi giữa chương trình phần lớn là văn bản thuần, không phải định dạng nhị phân đóng kín. Điều này cho phép bất kỳ công cụ xử lý văn bản nào (grep, sed, awk) cũng có thể đọc/sửa cấu hình hoặc phân tích log — một lý do quan trọng khiến kỹ năng xử lý văn bản là kỹ năng cốt lõi của sysadmin, không phải kỹ năng phụ.

### 4. Không tự động đưa ra giả định thay người dùng root/administrator

Unix/Linux có xu hướng tin tưởng người dùng có quyền cao (root) biết họ đang làm gì, và không chặn các thao tác nguy hiểm bằng hộp thoại xác nhận rườm rà (khác với một số hệ điều hành khác). Đây là con dao hai lưỡi: linh hoạt cho tự động hóa (script chạy không cần người bấm "Yes"), nhưng cũng là lý do vì sao thao tác sai với quyền root có thể gây hậu quả nghiêm trọng ngay lập tức. Nguyên tắc **Least Privilege** (sẽ học sâu ở Module 26) ra đời một phần để kiểm soát rủi ro này.

## FAQ

**Hỏi: Vậy "Linux" tôi hay nghe nói tới thực ra là gì?**
Trả lời: Trong 99% ngữ cảnh hàng ngày, khi người ta nói "Linux", họ đang nói tới một distro GNU/Linux hoàn chỉnh (ví dụ Ubuntu), chứ không phải chỉ riêng kernel. Về mặt kỹ thuật chính xác, "Linux" chỉ là tên của kernel.

**Hỏi: Android có phải là Linux không?**
Trả lời: Android dùng Linux kernel (đã được Google sửa đổi đáng kể) nhưng không dùng phần lớn công cụ GNU userland — nó dùng bộ công cụ và runtime riêng (Bionic libc, ART...). Vì vậy gọi Android là "GNU/Linux" là không chính xác, nhưng gọi nó là "dựa trên Linux kernel" thì đúng.

**Hỏi: Vì sao không gọi hết là "Unix" luôn cho gọn?**
Trả lời: Vì lý do pháp lý, chỉ những hệ điều hành được The Open Group chứng nhận (qua bộ kiểm thử tuân thủ Single UNIX Specification) mới được dùng thương hiệu "UNIX®". Linux **tương thích về hành vi và tuân theo phần lớn chuẩn POSIX** (chi tiết ở Module 05) nhưng chưa từng được chứng nhận thương hiệu UNIX®, nên gọi chính xác là "Unix-like" (giống Unix).

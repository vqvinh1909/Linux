---
title: "02 - Theory"
module: 01
tags: [linux, sysadmin, module-01, theory, kernel, syscall]
---

# 02 — Lý thuyết: Kernel Space, User Space, System Call

## Kiến thức nền: vì sao cần một ranh giới bảo vệ trong hệ điều hành

Trước khi có các cơ chế bảo vệ hiện đại, một lỗi trong bất kỳ chương trình nào cũng có thể làm sập toàn bộ máy tính, vì mọi phần mềm đều chạy với quyền truy cập phần cứng như nhau. Unix (và sau này Linux) giải quyết vấn đề này bằng cách khai thác một tính năng có sẵn trong phần cứng CPU hiện đại: **các mức đặc quyền (privilege levels)**.

### Protection Ring — cơ chế phần cứng làm nền cho kernel space/user space

Trên kiến trúc x86/x86_64, CPU cung cấp 4 mức đặc quyền gọi là **ring** (Ring 0 đến Ring 3), trong đó Ring 0 có toàn quyền truy cập phần cứng, còn Ring 3 bị giới hạn. Linux (giống phần lớn hệ điều hành hiện đại) chỉ dùng 2 trong 4 mức này:

- **Ring 0 (kernel mode / kernel space):** Kernel chạy ở đây, có toàn quyền: truy cập trực tiếp phần cứng, quản lý bộ nhớ, thực thi bất kỳ lệnh CPU nào.
- **Ring 3 (user mode / user space):** Toàn bộ chương trình thông thường chạy ở đây — kể cả lệnh `ls`, trình duyệt, database server. Chương trình ở Ring 3 **không thể** truy cập trực tiếp phần cứng hay bộ nhớ của tiến trình khác; nó phải "xin" kernel làm hộ thông qua **system call** (trình bày chi tiết ở phần dưới).

> [!note] Trên kiến trúc khác x86 thì sao?
> Cơ chế "nhiều mức đặc quyền CPU" là phổ biến trên hầu hết kiến trúc hiện đại (ARM có Exception Levels EL0–EL3, RISC-V có Privilege Modes), tuy tên gọi khác nhau nhưng nguyên lý giống nhau: kernel chạy ở mức đặc quyền cao nhất, ứng dụng chạy ở mức thấp nhất. Linux kernel trừu tượng hóa sự khác biệt này để mã nguồn kernel phần lớn không phụ thuộc kiến trúc cụ thể.

### Memory Management Unit (MMU) — cơ chế cô lập bộ nhớ giữa các tiến trình

Ranh giới đặc quyền CPU (ring) bảo vệ *hành động* (chương trình không thể thực thi lệnh đặc quyền), còn **MMU** (một thành phần phần cứng trong CPU) bảo vệ *bộ nhớ*: mỗi tiến trình user space nhìn thấy một không gian địa chỉ ảo (virtual address space) riêng, do MMU và kernel phối hợp ánh xạ (mapping) sang địa chỉ vật lý (physical address) thực tế. Hệ quả thực tế:

- Một tiến trình bị lỗi và cố đọc/ghi vào vùng nhớ không thuộc về nó sẽ bị kernel chặn lại, sinh ra lỗi **segmentation fault** (`SIGSEGV`) — đây là cơ chế bảo vệ đang hoạt động đúng, không phải "kernel bị lỗi".
- Nhờ cách ly bộ nhớ này, một chương trình ứng dụng bị crash (ví dụ một web server) thông thường **không** làm sập toàn bộ hệ thống hay ảnh hưởng tiến trình khác — đây là lý do một sysadmin có thể `kill` một tiến trình treo mà không cần khởi động lại cả máy chủ.

## Kiến trúc kernel: Monolithic vs Microkernel vs Hybrid

Đây là một quyết định thiết kế nền tảng, ảnh hưởng trực tiếp tới hiệu năng và độ ổn định của hệ điều hành. Có ba trường phái chính:

| Kiểu kiến trúc | Nguyên lý | Đại diện |
|---|---|---|
| **Monolithic Kernel** | Toàn bộ dịch vụ hệ thống (quản lý tiến trình, bộ nhớ, filesystem, device driver, network stack) chạy chung trong **một không gian địa chỉ kernel space duy nhất**, giao tiếp nội bộ bằng lời gọi hàm trực tiếp (function call) — rất nhanh vì không cần chuyển ngữ cảnh (context switch) giữa các thành phần. | **Linux**, kernel BSD truyền thống |
| **Microkernel** | Chỉ những chức năng tối thiểu tuyệt đối (giao tiếp liên tiến trình IPC, lập lịch cơ bản, quản lý bộ nhớ cấp thấp) chạy trong kernel space. Filesystem, driver, network stack chạy như các tiến trình user space riêng biệt, giao tiếp qua IPC — cô lập lỗi tốt hơn nhưng chậm hơn do overhead chuyển ngữ cảnh liên tục. | Minix, seL4, GNU Hurd |
| **Hybrid Kernel** | Về cơ bản là monolithic nhưng có ranh giới module hóa rõ ràng hơn, một số dịch vụ có thể chạy ở user space tùy thiết kế — cố gắng cân bằng giữa hiệu năng và cô lập lỗi. | Windows NT kernel, XNU (nền tảng của macOS) |

### Linux là Monolithic Kernel — nhưng có Loadable Kernel Modules (LKM)

Linux được thiết kế theo kiến trúc **monolithic**: driver, filesystem driver, network stack đều chạy trong kernel space, chia sẻ chung không gian bộ nhớ với phần lõi kernel. Điều này khác với "monolithic thuần túy" đời đầu (như kernel Unix cổ điển, phải biên dịch lại toàn bộ kernel để thêm driver mới) nhờ cơ chế **Loadable Kernel Module (LKM)**: driver/tính năng có thể được biên dịch thành module riêng (`.ko` file) và **nạp/gỡ vào kernel đang chạy** mà không cần khởi động lại toàn hệ thống hay biên dịch lại kernel — thực hành ở [[04-Commands]].

> [!warning] Đánh đổi (trade-off) cần hiểu rõ
> Vì mọi module kernel chạy chung không gian địa chỉ với lõi kernel (không bị cô lập như microkernel), một lỗi nghiêm trọng trong driver (ví dụ driver phần cứng lỗi) **có thể làm sập toàn bộ hệ thống** (kernel panic), chứ không chỉ crash riêng driver đó. Đây là lý do vì sao driver của bên thứ ba (out-of-tree driver, ví dụ driver GPU độc quyền) luôn là rủi ro ổn định cao hơn driver đã được tích hợp và kiểm thử kỹ trong mainline kernel.

## System Call — cơ chế user space "xin" kernel làm việc hộ

Đây là cơ chế duy nhất và bắt buộc để một chương trình user space tương tác với phần cứng hoặc tài nguyên hệ thống (mở file, đọc mạng, tạo tiến trình mới...). Trình tự đầy đủ khi một chương trình C gọi `read()` để đọc một file:

```
 Ung dung        glibc wrapper         CPU               Kernel
 (user space)     (read())        (Ring3 <-> Ring0)    (kernel space)
    |                  |                  |                   |
    |-- goi read( ---->|                  |                   |
    |   fd,buf,count)  |                  |                   |
    |                  |-- lenh syscall ->|                   |
    |                  |   / trap         |                   |
    |                  |                  |-- chuyen Ring3--->|
    |                  |                  |   sang Ring0,     |
    |                  |                  |   nhay vao        |
    |                  |                  |   syscall handler |
    |                  |                  |                   |
    |                  |                  |     [Kernel: tra syscall table,
    |                  |                  |      thuc thi logic doc du lieu
    |                  |                  |      tu VFS/driver]
    |                  |                  |                   |
    |                  |                  |<-- ghi ket qua, --|
    |                  |                  |   chuyen Ring0    |
    |                  |                  |   sang Ring3      |
    |                  |<-- tra quyen ----|                   |
    |                  |   dieu khien     |                   |
    |<-- tra ve gia ---|                  |                   |
    |   tri (so byte   |                  |                   |
    |   hoac ma loi)   |                  |                   |
```

Giải thích các bước then chốt:

1. Chương trình không gọi thẳng kernel — nó gọi hàm wrapper trong **glibc** (ví dụ `read()`, `open()`, `write()`, `fork()`). Đây là các hàm chuẩn hóa theo POSIX (đã nhắc ở Module 00).
2. Wrapper trong glibc thực thi một lệnh CPU đặc biệt để chủ động chuyển từ Ring 3 sang Ring 0 một cách có kiểm soát (trên x86_64 hiện đại là lệnh `syscall`, thế hệ cũ hơn dùng ngắt mềm `int 0x80`).
3. Kernel nhận điều khiển, tra **syscall table** (bảng ánh xạ số hiệu syscall sang hàm xử lý tương ứng trong kernel) để biết cần thực thi logic nào.
4. Kernel thực thi logic (ví dụ đọc dữ liệu thật từ đĩa qua tầng VFS và driver filesystem), rồi trả kết quả lại, chuyển CPU về Ring 3.
5. Chương trình user space nhận lại kết quả như một lời gọi hàm bình thường — toàn bộ quá trình chuyển đổi Ring diễn ra trong suốt (transparent) với người viết chương trình ứng dụng thông thường.

> [!tip] Vì sao sysadmin cần biết điều này
> Công cụ `strace` (học chi tiết ở Module 25) hoạt động bằng cách "nghe lén" chính xác luồng system call này. Hiểu cơ chế syscall giúp đọc output của `strace` có ý nghĩa thay vì chỉ thấy một danh sách tên hàm khó hiểu.

## Ưu điểm và Nhược điểm: Monolithic vs Microkernel

| Tiêu chí | Monolithic (Linux) | Microkernel |
|---|---|---|
| Hiệu năng | Cao hơn (gọi hàm trực tiếp trong cùng không gian địa chỉ, không cần IPC/context switch) | Thấp hơn (driver/dịch vụ giao tiếp qua IPC, nhiều lần chuyển ngữ cảnh) |
| Cô lập lỗi | Thấp hơn (một driver lỗi có thể gây kernel panic toàn hệ thống) | Cao hơn (một dịch vụ lỗi thường chỉ crash riêng nó, kernel lõi vẫn sống) |
| Độ phức tạp phát triển | Thấp hơn để thêm tính năng mới (không cần thiết kế giao thức IPC phức tạp) | Cao hơn (mọi giao tiếp giữa thành phần phải qua IPC có kiểm soát) |
| Use case điển hình | Server, desktop, thiết bị cần hiệu năng cao | Hệ thống cần độ tin cậy cực cao (hàng không, y tế — ví dụ seL4 dùng trong hệ thống an toàn) |

## FAQ

**Hỏi: "Kernel panic" là gì và vì sao nó liên quan tới kiến trúc monolithic?**
Trả lời: Kernel panic là trạng thái kernel phát hiện một lỗi nghiêm trọng không thể phục hồi an toàn (ví dụ truy cập bộ nhớ không hợp lệ trong kernel space) và buộc phải dừng toàn bộ hệ thống để tránh hỏng dữ liệu thêm. Vì kiến trúc monolithic cho driver chạy chung không gian địa chỉ với lõi kernel, lỗi trong driver có nhiều khả năng dẫn tới kernel panic hơn so với kiến trúc microkernel.

**Hỏi: Loadable Kernel Module có làm Linux trở thành microkernel không?**
Trả lời: Không. LKM chỉ thay đổi cách *nạp* code vào kernel (linh hoạt hơn, không cần biên dịch lại), nhưng code trong module vẫn chạy trong **cùng không gian địa chỉ kernel space, cùng mức đặc quyền Ring 0** như lõi kernel — đây vẫn là đặc điểm cốt lõi của monolithic kernel, khác hoàn toàn với microkernel (nơi driver chạy như tiến trình user space riêng biệt).

**Hỏi: Vì sao chương trình không gọi thẳng kernel mà phải qua glibc?**
Trả lời: glibc cung cấp một lớp trừu tượng hóa (abstraction) ổn định và chuẩn hóa theo POSIX, giúp chương trình ứng dụng không cần biết chi tiết cơ chế chuyển Ring cụ thể của từng kiến trúc CPU (x86_64 dùng lệnh khác ARM). Về lý thuyết một chương trình có thể tự thực hiện syscall trực tiếp (một số ngôn ngữ hệ thống làm vậy), nhưng tuyệt đại đa số phần mềm dùng qua glibc để đảm bảo tính di động (portability) và tương thích.

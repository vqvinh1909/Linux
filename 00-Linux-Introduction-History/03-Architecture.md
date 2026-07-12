---
title: "03 - Architecture"
module: 00
tags: [linux, sysadmin, module-00, architecture, distro-families]
---

# 03 — Khái niệm, Kiến trúc, Thành phần

## Khái niệm

Một hệ thống GNU/Linux hoàn chỉnh không phải một khối duy nhất, mà là **nhiều lớp xếp chồng lên nhau**, mỗi lớp có trách nhiệm riêng biệt. Hiểu đúng các lớp này giúp sysadmin biết chính xác "lỗi này nên sửa ở đâu" thay vì thử ngẫu nhiên.

## Kiến trúc phân lớp (tổng quan — chi tiết nội bộ ở Module 01)

```
+------------------------------------------------------+
| Phan cung (CPU, RAM, Disk, NIC...)                   |
+------------------------------------------------------+
                            |
                            v
+------------------------------------------------------+
| Linux Kernel                                         |
| (quan ly process, memory, filesystem, device driver) |
+------------------------------------------------------+
                            |
                            v
+------------------------------------------------------+
| System Libraries (glibc)                             |
| (cau noi giua chuong trinh va kernel)                |
+------------------------------------------------------+
                            |
                            v
+------------------------------------------------------+
| Shell & Userland Tools                               |
| (bash, coreutils, systemd...)                        |
+------------------------------------------------------+
                            |
                            v
+------------------------------------------------------+
| Ung dung                                             |
| (nginx, mysql, docker, script cua ban...)            |
+------------------------------------------------------+
```

Giải thích từng lớp:

1. **Phần cứng:** CPU, RAM, ổ đĩa, card mạng — tài nguyên vật lý thực tế.
2. **Linux Kernel:** Lớp phần mềm chạy với quyền cao nhất (kernel space — khái niệm chi tiết ở Module 01), trực tiếp điều khiển phần cứng. Kernel chịu trách nhiệm: lập lịch tiến trình (process scheduling), quản lý bộ nhớ, quản lý filesystem, device driver, network stack.
3. **System Libraries (glibc):** Chương trình ứng dụng không gọi thẳng kernel theo cách tuỳ tiện — chúng gọi qua các hàm chuẩn hoá trong thư viện C (ví dụ hàm `open()`, `read()`), và thư viện này chuyển thành **system call** tới kernel. Đây là ranh giới an toàn giữa user space và kernel space.
4. **Shell & Userland Tools:** Đây là nơi phần lớn công cụ GNU sống — bash, coreutils (ls, cp, cat...), systemd (init system hiện đại — giới thiệu sơ ở Module 04, học sâu ở Module 13).
5. **Ứng dụng:** Phần mềm bạn cài đặt và vận hành hàng ngày với vai trò sysadmin — web server, database, container runtime, script tự viết.

> [!note] Vì sao phân lớp này quan trọng
> Khi một lệnh báo lỗi, câu hỏi đầu tiên một sysadmin có kinh nghiệm tự hỏi là: "Lỗi này ở lớp nào?" — lỗi cú pháp lệnh (lớp Shell), lỗi quyền truy cập file (ranh giới Kernel/Libc), hay lỗi phần cứng thực sự (lớp Hardware, thường thấy qua `dmesg`). Kỹ năng này được rèn sâu ở Module 25 (Advanced Troubleshooting).

## Thành phần của một "Distro" hoàn chỉnh

Một bản phân phối Linux (distro) đóng gói các thành phần sau thành một sản phẩm có thể cài đặt và sử dụng:

| Thành phần | Vai trò | Ví dụ |
|---|---|---|
| Linux Kernel | Nhân hệ điều hành | Kernel mainline hiện hành (7.x tại 07/2026 — luôn kiểm tra bằng `uname -r` thay vì nhớ số cố định, xem Module 01) |
| GNU Userland / Coreutils | Lệnh cơ bản | ls, cp, mv, cat, grep |
| Shell | Giao diện dòng lệnh | bash, zsh, dash |
| Init System | Tiến trình khởi tạo, quản lý dịch vụ | systemd (đa số distro hiện đại) |
| Package Manager | Cài đặt/gỡ/cập nhật phần mềm | APT (Debian/Ubuntu), DNF (RHEL-family) |
| Trình cài đặt (Installer) | Công cụ cài hệ điều hành lên máy | Debian Installer, Anaconda |
| Cấu hình mặc định & Chính sách | Quy ước tổ chức file, security default | SELinux mặc định bật trên RHEL |

## Workflow (mức tổng quan — preview)

Khi bạn gõ một lệnh trong terminal, chuỗi sự kiện tổng quát diễn ra như sau (chi tiết cơ chế nội bộ ở Module 01 và Module 05):

```
  User            Shell (bash)         Kernel           Phan cung
   |                   |                   |                 |
   |-- go "ls -l" ---->|                   |                 |
   |                   |-- parse, tim -    |                 |
   |                   |   PATH (noi bo)   |                 |
   |                   |                   |                 |
   |                   |-- syscall ------->|                 |
   |                   |   fork/exec       |                 |
   |                   |                   |-- cap CPU, ---->|
   |                   |                   |   doc dia neu   |
   |                   |                   |   can           |
   |                   |                   |<-- ket qua -----|
   |                   |<-- tra ket qua ---|                 |
   |                   |   thuc thi        |                 |
   |<-- hien thi ------|                   |                 |
   |    output         |                   |                 |
```

Đây chỉ là bức tranh tổng quan để định hướng — các khái niệm "system call", "fork/exec", "PATH" sẽ được giải thích đầy đủ ở Module 05 (Command Line & Bash) và Module 11 (Process Management).

## Internal Working (sơ lược)

Ở mức module giới thiệu, cần nắm nguyên lý sau, sẽ được đào sâu ở Module 01:

- Kernel chạy ở chế độ đặc quyền gọi là **kernel mode** (hay kernel space), có toàn quyền truy cập phần cứng.
- Chương trình thông thường (ứng dụng, kể cả lệnh `ls`) chạy ở **user mode** (user space), bị giới hạn quyền truy cập trực tiếp phần cứng — phải "xin phép" kernel qua system call.
- Ranh giới này là cơ chế bảo vệ hệ thống: một ứng dụng lỗi ở user space thông thường không thể làm sập toàn bộ hệ thống, vì nó không có quyền truy cập trực tiếp phần cứng hay bộ nhớ của tiến trình khác.

## So sánh các họ Distro (Distro Families)

Đây là bảng so sánh bắt buộc theo yêu cầu chương trình — vì các distro trong cùng một họ chia sẻ package manager và nhiều quy ước cấu hình, trong khi khác họ thì khác biệt đáng kể.

### Debian Family

| Distro | Đặc điểm | Use case điển hình |
|---|---|---|
| **Debian** | Distro gốc của họ này, nổi tiếng về tính ổn định (stability) và tuân thủ triết lý Free Software nghiêm ngặt (Debian Free Software Guidelines). Release chậm nhưng rất ổn định. | Server cần độ ổn định cao, ít thay đổi. |
| **Ubuntu** | Dựa trên Debian, do Canonical phát triển, tối ưu trải nghiệm người dùng và có chu kỳ release rõ ràng (LTS mỗi 2 năm, hỗ trợ 5 năm). Phổ biến nhất trong môi trường cloud/doanh nghiệp hiện nay. | Server, cloud (AWS/Azure image phổ biến), desktop. |

Package manager chung: **APT** (Advanced Package Tool), định dạng gói: **.deb** (quản lý ở tầng thấp bởi **DPKG**).

### RHEL Family (Red Hat Enterprise Linux family)

| Distro | Đặc điểm | Use case điển hình |
|---|---|---|
| **RHEL (Red Hat Enterprise Linux)** | Distro thương mại của Red Hat (thuộc IBM), yêu cầu subscription để nhận cập nhật/hỗ trợ chính thức. Chuẩn de-facto trong nhiều tổ chức doanh nghiệp lớn, đặc biệt các ngành yêu cầu hỗ trợ có SLA (tài chính, chính phủ). | Enterprise server cần hỗ trợ kỹ thuật chính thức. |
| **Rocky Linux** | Bản rebuild miễn phí, tương thích nhị phân (binary-compatible) với RHEL, ra đời sau khi CentOS chuyển hướng mô hình (CentOS Stream) năm 2020. Do cộng đồng dẫn dắt (đồng sáng lập bởi một trong những người sáng lập CentOS ban đầu). | Thay thế CentOS cũ, cần tương thích RHEL nhưng miễn phí. |
| **AlmaLinux** | Tương tự Rocky Linux về mục đích — bản rebuild miễn phí, tương thích RHEL — do AlmaLinux OS Foundation duy trì. | Thay thế CentOS cũ, cần tương thích RHEL nhưng miễn phí. |

Package manager chung: **DNF** (Dandified YUM, kế thừa YUM) trên các phiên bản hiện đại, định dạng gói: **.rpm** (quản lý ở tầng thấp bởi **RPM**).

> [!note] Vì sao có tới hai bản rebuild miễn phí (Rocky và AlmaLinux)?
> Cả hai ra đời gần như cùng thời điểm để lấp khoảng trống mà CentOS để lại khi CentOS chuyển từ "bản rebuild ổn định của RHEL" sang CentOS Stream (một bản đi trước RHEL, dùng để phát triển). Với vai trò sysadmin, hiểu điều này giúp bạn tư vấn đúng: nếu tổ chức muốn thứ giống RHEL ổn định miễn phí, Rocky/AlmaLinux là lựa chọn hợp lý; nếu muốn thứ nghiêng về thử nghiệm trước khi lên RHEL, CentOS Stream mới phù hợp.

### SUSE Family

| Distro | Đặc điểm | Use case điển hình |
|---|---|---|
| **openSUSE** | Bản cộng đồng, có hai nhánh: Leap (ổn định, theo chu kỳ release) và Tumbleweed (rolling release, luôn cập nhật mới nhất). | Phát triển, thử nghiệm, người dùng muốn phần mềm mới nhất. |
| **SUSE Linux Enterprise Server (SLES)** | Bản thương mại tương ứng, phổ biến mạnh ở châu Âu và trong các hệ thống doanh nghiệp lớn (đặc biệt SAP HANA — SLES là distro được SAP chính thức khuyến nghị). Từ **SLES 16** (11/2025), framework bảo mật mặc định đổi từ AppArmor sang SELinux — xem phần Security Notes bên dưới. | Enterprise server, đặc biệt hệ thống chạy SAP. |

Package manager: **Zypper**, định dạng gói: **.rpm** (cùng định dạng RPM với họ RHEL, nhưng Zypper và DNF là hai công cụ quản lý khác nhau, không tương thích trực tiếp giữa hai họ).

## Ưu điểm và Nhược điểm

### Mô hình mã nguồn mở nói chung (áp dụng cho hầu hết distro)

| Ưu điểm | Nhược điểm |
|---|---|
| Minh bạch: có thể tự kiểm tra mã nguồn, không phụ thuộc hoàn toàn vào một nhà cung cấp duy nhất (tránh vendor lock-in). | Cần năng lực nội bộ để tự đánh giá/vá lỗi nếu không mua hỗ trợ thương mại — không phải tổ chức nào cũng có đội ngũ đủ mạnh. |
| Chi phí bản quyền phần mềm thấp hoặc bằng không (khác với chi phí vận hành/nhân sự). | Trách nhiệm hỗ trợ khi có sự cố có thể không rõ ràng nếu dùng bản cộng đồng thuần túy, không có subscription. |
| Cộng đồng lớn, nhiều tài liệu, phát hiện lỗi bảo mật nhanh nhờ nhiều người cùng xem xét mã nguồn. | Một số phần mềm/driver độc quyền của hãng phần cứng có thể hỗ trợ Linux chậm hơn hoặc kém đầy đủ hơn so với hệ điều hành thương mại phổ biến khác. |

### Distro thương mại có subscription (RHEL, SLES) so với distro miễn phí thuần túy (Debian, Rocky Linux, AlmaLinux, openSUSE)

| Tiêu chí | Thương mại (RHEL, SLES) | Miễn phí thuần túy (Debian, Rocky, Alma, openSUSE) |
|---|---|---|
| Chi phí | Có phí subscription định kỳ | Miễn phí |
| Hỗ trợ kỹ thuật chính thức, SLA | Có | Không (chỉ có cộng đồng, trừ khi mua dịch vụ hỗ trợ từ bên thứ ba) |
| Chứng thực từ nhà cung cấp phần mềm doanh nghiệp (SAP, Oracle...) | Thường được chứng thực chính thức | Thường không được chứng thực chính thức dù tương thích kỹ thuật (trường hợp Rocky/AlmaLinux tương thích nhị phân với RHEL) |
| Phù hợp nhất với | Tổ chức cần cam kết hỗ trợ, tuân thủ compliance, hệ thống mission-critical | Tổ chức có đội vận hành đủ năng lực tự xử lý sự cố, ngân sách hạn chế, hoặc môi trường không yêu cầu chứng thực nhà cung cấp |

> [!note] Đây không phải lựa chọn "cái nào tốt hơn tuyệt đối"
> Quyết định đúng phụ thuộc vào ngữ cảnh tổ chức (đã nêu ở phần Best Practices bên dưới), không có câu trả lời đúng cho mọi trường hợp — đây chính là lý do câu hỏi phỏng vấn thực chiến thường yêu cầu ứng viên *giải thích lý do lựa chọn* thay vì chỉ nêu tên distro.

## Best Practices

- Khi chọn distro cho một hệ thống doanh nghiệp, không chọn theo thói quen cá nhân — chọn dựa trên: yêu cầu hỗ trợ kỹ thuật (SLA), phần mềm ứng dụng có được nhà cung cấp chứng thực trên distro đó không (ví dụ SAP chứng thực SLES/RHEL), và năng lực đội vận hành hiện có (đội quen APT hay quen DNF).
- Luôn xác minh một hệ thống đang chạy distro/kernel version nào trước khi thao tác (xem [[04-Commands]]) — đừng giả định dựa trên "trông giống" giao diện.

## Security Notes

- Việc một distro là "miễn phí" (Rocky, AlmaLinux, Debian) không đồng nghĩa nó kém an toàn hơn bản thương mại. Bảo mật phụ thuộc vào việc **có được cập nhật vá lỗi (patch) thường xuyên hay không**, không phụ thuộc vào việc có trả phí subscription hay không — subscription trả phí ở RHEL chủ yếu mua sự hỗ trợ kỹ thuật và SLA, không phải "mua thêm bảo mật" theo nghĩa kỹ thuật thuần túy.
- Distro khác nhau có framework bảo mật mặc định khác nhau, và điều này **đã thay đổi gần đây** nên cần cập nhật đúng theo version: RHEL-family (RHEL, Rocky, AlmaLinux) bật **SELinux** mặc định từ trước tới nay. Ubuntu vẫn dùng **AppArmor** mặc định. Riêng SUSE: openSUSE và **SLES 15.x trở về trước** dùng AppArmor mặc định, nhưng kể từ **SLES 16 (phát hành 04/11/2025)**, SUSE đã chuyển sang dùng **SELinux làm MAC framework mặc định, ở chế độ enforcing** (gỡ bỏ AppArmor), theo đúng tài liệu "What's New in SUSE Linux Enterprise Server 16" chính thức của SUSE. Đây là ví dụ thực tế cho thấy vì sao sysadmin phải luôn kiểm tra đúng version đang chạy (xem [[04-Commands]]) thay vì ghi nhớ "quy tắc chung" một cách máy móc — điểm này sẽ được thực hành trực tiếp ở Module 26.

## Performance Notes

- Ở cấp độ module giới thiệu, chưa có thao tác nào ảnh hưởng hiệu năng. Ghi chú duy nhất: rolling release (như openSUSE Tumbleweed) thường xuyên cập nhật kernel/thư viện mới nhất, có thể ảnh hưởng tính ổn định hiệu năng trong môi trường production so với bản release cố định (Debian, RHEL, Ubuntu LTS).

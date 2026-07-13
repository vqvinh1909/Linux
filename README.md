---
title: "Linux System Administrator — Master Table of Contents"
tags: [linux, sysadmin, toc, curriculum, rhcsa, lfcs]
status: draft-for-review
created: 2026-07-12
course: SysOps-DevOps/Linux-System-Administrator
---

# Linux System Administrator — Master Table of Contents (TOC)

> [!info] Mục đích tài liệu
> Đây là bản thiết kế khung chương trình (TOC) cho bộ giáo trình **Linux System Administrator**, chuẩn bị cho việc viết nội dung chi tiết từng module. Chưa có nội dung học thuật ở giai đoạn này — chỉ có cấu trúc, phạm vi và ước lượng khối lượng.

> [!warning] Trạng thái
> TOC này **chưa được duyệt**. Không module nào được viết cho tới khi có xác nhận.

## Mục tiêu đầu ra của toàn bộ giáo trình

Sau khi hoàn thành, người học có nền tảng để:

- Làm việc thực tế ở vị trí Linux System Administrator / SysOps Engineer.
- Đủ nền để học tiếp DevOps Engineer, Site Reliability Engineer (SRE).
- Đủ kiến thức nền để theo học và thi RHCSA, RHCE, LFCS.
- Đủ nền tảng OS để học Docker, Kubernetes, Cloud (Azure/AWS).

## Nguyên tắc thiết kế

- Trình tự bắt buộc: **Basic → Intermediate → Advanced → Enterprise**, không nhảy cóc.
- Mỗi khái niệm được giải thích từ gốc (nguyên lý, kiến trúc, cơ chế nội bộ) trước khi vào lệnh.
- Distro được đề cập tường minh: Ubuntu, Debian, RHEL, Rocky Linux, AlmaLinux, SUSE. Khi có khác biệt giữa các distro, trình bày riêng.
- Tài liệu tham chiếu ưu tiên: Linux Kernel Docs, GNU Docs, POSIX, Red Hat Docs, Debian Docs, Ubuntu Docs, SUSE Docs, man pages, RFC liên quan, systemd Docs, OpenSSH Docs.

---

## Tổng quan cấu trúc (29 module, 4 Part)

| Part | Phạm vi | Số module |
|---|---|---|
| I — Basic | Nền tảng: khái niệm, kiến trúc, cài đặt, dòng lệnh | 00–08 (9 module) |
| II — Intermediate | Quản trị hệ thống hàng ngày | 09–18 (10 module) |
| III — Advanced | Storage, automation, hiệu năng, bảo mật | 19–26 (8 module) |
| IV — Enterprise | Triển khai và vận hành cấp doanh nghiệp | 27–28 (2 module) |

---

## PART I — BASIC (Nền tảng)

### Module 00 — Linux Introduction & History
- **Learning Objectives:** Hiểu nguồn gốc Unix → Linux, triết lý GNU/Linux, sự khác biệt Kernel vs Distro vs Shell, các họ distro chính (Debian family, RHEL family, SUSE family).
- **Prerequisites:** Không có.
- **Difficulty:** Basic
- **Est. Pages:** 12–18
- **Est. Labs:** 2 (Beginner)
- **Mini Project:** So sánh và lập bảng phân loại 6 distro mục tiêu theo package manager, release model, use case.
- **Enterprise Lab:** Không áp dụng ở module này.
- **Interview Questions:** ~8
- **References:** GNU.org (GNU Project, Free Software philosophy), kernel.org, Debian/Ubuntu/Red Hat/SUSE "About" documentation chính thức.

### Module 01 — Linux Architecture
- **Learning Objectives:** Kiến trúc phân lớp (hardware → kernel → system libraries → shell/application), kernel space vs user space, monolithic kernel, system call interface, cấu trúc thư mục /proc, /sys.
- **Prerequisites:** Module 00
- **Difficulty:** Basic
- **Est. Pages:** 15–20
- **Est. Labs:** 2 (Beginner)
- **Mini Project:** Khảo sát /proc và /sys trên một máy thật, lập báo cáo ánh xạ thông tin phần cứng.
- **Enterprise Lab:** Không áp dụng.
- **Interview Questions:** ~10
- **References:** Linux Kernel Documentation (kernel.org/doc), man 5 proc.

### Module 02 — Virtualization & Lab Environment Setup
- **Learning Objectives:** Vì sao cần lab ảo hóa trước khi cài Linux thật, kiến trúc Hypervisor Type 1 vs Type 2, cài đặt VMware Workstation/Player, VirtualBox, giới thiệu Vagrant để tự động hoá dựng VM.
- **Prerequisites:** Module 01
- **Difficulty:** Basic
- **Est. Pages:** 15–20
- **Est. Labs:** 3 (Beginner ×2, Intermediate ×1: dựng VM bằng Vagrantfile)
- **Mini Project:** Dựng sẵn 3 VM trống (dùng cho các Enterprise Lab về sau) bằng Vagrant.
- **Enterprise Lab:** Không áp dụng (chuẩn bị hạ tầng cho các module sau).
- **Interview Questions:** ~6
- **References:** VMware official documentation, VirtualBox User Manual (virtualbox.org), Vagrant Documentation (vagrantup.com).

### Module 03 — Linux Installation
- **Learning Objectives:** Quy trình cài đặt trên các bản hiện hành tại thời điểm biên soạn (07/2026): Ubuntu Server 26.04 LTS, Debian 13 ("Trixie"), Rocky Linux 10, AlmaLinux 10, RHEL 10, SLES 16 — đồng thời ghi chú các bản LTS/major trước đó (Ubuntu 24.04 LTS, Debian 12, Rocky/AlmaLinux 9, RHEL 9, SLES 15) vì đây vẫn là các bản đang được vận hành rộng rãi trong doanh nghiệp và còn trong vòng hỗ trợ; phân vùng đĩa lúc cài, lựa chọn filesystem, network config lúc cài.
- **Prerequisites:** Module 02
- **Difficulty:** Basic
- **Est. Pages:** 20–25 (mỗi distro có phần riêng)
- **Est. Labs:** 4 (Beginner ×3 theo từng distro, Intermediate ×1: cài kiểu minimal/text-mode)
- **Mini Project:** Cài đặt song song 2 distro (1 Debian-family, 1 RHEL-family) để đối chiếu.
- **Enterprise Lab:** Không áp dụng.
- **Interview Questions:** ~8
- **References:** Ubuntu Server Installation Guide, Debian Installation Guide, Red Hat/Rocky/AlmaLinux Installation Guide, SUSE Deployment Guide.

### Module 04 — Boot Process
- **Learning Objectives:** BIOS vs UEFI, Master Boot Record vs GPT, GRUB2 (cấu trúc, cấu hình, sửa lỗi boot), initramfs/initrd (vai trò, cách sinh ra), khái niệm init là gì, PID 1, lịch sử SysVinit → Upstart → systemd và vì sao systemd ra đời (giới thiệu — kiến trúc chi tiết thuộc Module 13).
- **Prerequisites:** Module 03
- **Difficulty:** Basic
- **Est. Pages:** 20–28
- **Est. Labs:** 3 (Beginner ×1, Intermediate ×1: sửa GRUB bị lỗi, Advanced ×1: boot vào rescue/emergency target)
- **Mini Project:** Ghi lại toàn bộ trình tự boot của một VM từ power-on đến login prompt kèm giải thích từng bước.
- **Enterprise Lab:** Không áp dụng (nền tảng cho Enterprise Lab ở Part IV).
- **Interview Questions:** ~12
- **References:** GRUB Manual (gnu.org/software/grub), systemd.io (System and Service Manager), UEFI Specification (tổng quan), Red Hat "Booting Process" documentation.

### Module 05 — Linux Command Line & Bash Basics
- **Learning Objectives:** Shell là gì, Bash là gì, prompt, biến môi trường, PATH, shell builtin vs external command, lịch sử lệnh, alias, redirection (`>`, `>>`, `<`), pipe.
- **Prerequisites:** Module 04
- **Difficulty:** Basic
- **Est. Pages:** 18–25
- **Est. Labs:** 3 (Beginner ×2, Intermediate ×1)
- **Mini Project:** Viết .bashrc cá nhân hoá với alias, PATH, prompt tuỳ chỉnh.
- **Enterprise Lab:** Không áp dụng.
- **Interview Questions:** ~10
- **References:** GNU Bash Reference Manual, man 1 bash, POSIX.1-2017 Shell & Utilities.

### Module 06 — Filesystem Hierarchy Standard & File Operations
- **Learning Objectives:** FHS chi tiết (/etc, /var, /usr, /opt, /home, /tmp...), inode là gì, hard link vs soft link, các lệnh ls/cp/mv/rm/find/stat, wildcard, quyền sở hữu sơ bộ (chi tiết ACL ở Module 10).
- **Prerequisites:** Module 05
- **Difficulty:** Basic
- **Est. Pages:** 20–28
- **Est. Labs:** 3 (Beginner ×2, Intermediate ×1)
- **Mini Project:** Xây dựng cây thư mục ứng dụng mẫu tuân thủ FHS và giải thích lý do đặt từng phần ở đâu.
- **Enterprise Lab:** Không áp dụng.
- **Interview Questions:** ~10
- **References:** Filesystem Hierarchy Standard (Linux Foundation, refspecs.linuxfoundation.org/FHS), man 1 ln/find/stat.

### Module 07 — Text Processing Tools
- **Learning Objectives:** grep (regex cơ bản/mở rộng), sed (stream editor, cơ chế xử lý theo dòng), awk (mô hình pattern-action, field processing), cut, sort, uniq, tr, xargs, kết hợp qua pipeline.
- **Prerequisites:** Module 06
- **Difficulty:** Basic → Intermediate
- **Est. Pages:** 25–35
- **Est. Labs:** 4 (Beginner ×1, Intermediate ×2, Advanced ×1: pipeline xử lý log nhiều bước)
- **Mini Project:** Viết pipeline trích xuất và thống kê dữ liệu từ một file log Apache/Nginx mẫu.
- **Enterprise Lab:** Không áp dụng (áp dụng thực chiến ở Module 14, 25).
- **Interview Questions:** ~12
- **References:** GNU Grep/Sed/Gawk Manual, POSIX Utilities, man 1 tương ứng từng lệnh.

### Module 08 — Archive & Compression
- **Learning Objectives:** Khác biệt archive vs compression, tar (định dạng, cờ, block), gzip/bzip2/xz (thuật toán, mức nén, hiệu năng), zip/unzip, use case backup liên hệ Module 23.
- **Prerequisites:** Module 07
- **Difficulty:** Basic
- **Est. Pages:** 12–16
- **Est. Labs:** 2 (Beginner ×1, Intermediate ×1)
- **Mini Project:** So sánh dung lượng/thời gian nén cùng một bộ dữ liệu bằng gzip, bzip2, xz.
- **Enterprise Lab:** Không áp dụng.
- **Interview Questions:** ~6
- **References:** GNU Tar Manual, gzip.org, tukaani.org (xz), man 1 tương ứng.

---

## PART II — INTERMEDIATE

### Module 09 — User & Group Management
- **Learning Objectives:** /etc/passwd, /etc/shadow, /etc/group cấu trúc từng trường, UID/GID, useradd/usermod/userdel, groupadd, sudo vs su, cơ chế PAM ở mức tổng quan.
- **Prerequisites:** Module 08
- **Difficulty:** Intermediate
- **Est. Pages:** 18–24
- **Est. Labs:** 3 (Beginner ×1, Intermediate ×2)
- **Mini Project:** Thiết lập hệ thống người dùng phân nhóm theo phòng ban (mô phỏng doanh nghiệp nhỏ).
- **Enterprise Lab:** Không áp dụng (mở rộng ở Module 27–28).
- **Interview Questions:** ~10
- **References:** man 5 passwd/shadow/group, Red Hat System Administrator's Guide (User and Group Management), Debian Administrator's Handbook.

### Module 10 — Permission, ACL, umask
- **Learning Objectives:** rwx octal vs symbolic, SUID/SGID/Sticky bit, umask cơ chế tính toán, ACL (getfacl/setfacl) khi permission truyền thống không đủ, security implication của từng loại quyền.
- **Prerequisites:** Module 09
- **Difficulty:** Intermediate
- **Est. Pages:** 22–28
- **Est. Labs:** 3 (Beginner ×1, Intermediate ×1, Advanced ×1: ACL cho thư mục chia sẻ nhiều nhóm)
- **Mini Project:** Thiết kế phân quyền thư mục dùng chung cho 2 phòng ban với yêu cầu truy cập chéo có kiểm soát bằng ACL.
- **Enterprise Lab:** Không áp dụng.
- **Interview Questions:** ~12
- **References:** man 1 chmod/chown/setfacl, man 5 acl, Red Hat "Access Control Lists" documentation.

### Module 11 — Process Management, Job Control, Signals
- **Learning Objectives:** Process là gì, PID/PPID, process states, ps/top, foreground/background job, signal là gì (SIGTERM/SIGKILL/SIGHUP...), trap, nice/renice.
- **Prerequisites:** Module 10
- **Difficulty:** Intermediate
- **Est. Pages:** 20–26
- **Est. Labs:** 3 (Beginner ×1, Intermediate ×2)
- **Mini Project:** Viết script giám sát và tự kill tiến trình vượt ngưỡng CPU/RAM.
- **Enterprise Lab:** Không áp dụng (mở rộng ở Module 24).
- **Interview Questions:** ~10
- **References:** man 1 ps/kill, man 7 signal, Linux Kernel Documentation (process management).

### Module 12 — Package Management
- **Learning Objectives:** Khái niệm package/dependency, DPKG vs RPM (định dạng thấp), APT vs DNF/YUM (trình quản lý ở tầng cao), repository, GPG key verification, so sánh APT vs DNF chi tiết.
- **Prerequisites:** Module 11
- **Difficulty:** Intermediate
- **Est. Pages:** 20–26
- **Est. Labs:** 3 (Beginner ×1, Intermediate ×2: build local repo)
- **Mini Project:** Dựng local package repository nội bộ cho một trong hai họ distro.
- **Enterprise Lab:** Không áp dụng (liên hệ patch management ở Module 26).
- **Interview Questions:** ~10
- **References:** Debian Policy Manual (APT/DPKG), DNF/RPM documentation (Red Hat, Fedora Project docs), man 8 apt/dnf.

### Module 13 — systemd In-Depth
- **Learning Objectives:** Kiến trúc systemd đầy đủ, unit types (service, socket, target, timer, mount, device...), dependency (Wants/Requires/After/Before), cgroups liên hệ, systemctl toàn diện, viết custom unit file.
- **Prerequisites:** Module 12 (và kiến thức init từ Module 04)
- **Difficulty:** Intermediate → Advanced
- **Est. Pages:** 30–40
- **Est. Labs:** 4 (Beginner ×1, Intermediate ×2, Advanced ×1: viết service + timer thay cron)
- **Mini Project:** Đóng gói một ứng dụng tự viết thành systemd service chạy nền, tự khởi động cùng hệ thống.
- **Enterprise Lab:** Không áp dụng (dùng lại ở Module 27–28).
- **Interview Questions:** ~15
- **References:** systemd.io / freedesktop.org systemd documentation, man 1 systemctl, man 5 systemd.unit.

### Module 14 — Logging (journald, rsyslog, logrotate)
- **Learning Objectives:** journald kiến trúc và binary log, journalctl truy vấn nâng cao, rsyslog vai trò khi cần log tập trung/gửi remote, logrotate cơ chế xoay vòng log tránh đầy đĩa.
- **Prerequisites:** Module 13
- **Difficulty:** Intermediate
- **Est. Pages:** 18–24
- **Est. Labs:** 3 (Beginner ×1, Intermediate ×2)
- **Mini Project:** Cấu hình gửi log từ 1 VM client đến 1 VM rsyslog server tập trung.
- **Enterprise Lab:** Không áp dụng (dùng lại ở Module 28).
- **Interview Questions:** ~10
- **References:** systemd-journald documentation, rsyslog.com official docs, man 8 logrotate.

### Module 15 — Networking Fundamentals
- **Learning Objectives:** Mô hình TCP/IP liên hệ OSI, địa chỉ IP/subnet/CIDR, cấu hình interface qua NetworkManager (nmcli) và netplan (Ubuntu), ip command thay thế ifconfig, routing cơ bản.
- **Prerequisites:** Module 14
- **Difficulty:** Intermediate
- **Est. Pages:** 25–32
- **Est. Labs:** 3 (Beginner ×1, Intermediate ×2)
- **Mini Project:** Cấu hình static IP, default gateway, DNS resolver thủ công trên cả Ubuntu (netplan) và RHEL-family (nmcli).
- **Enterprise Lab:** Không áp dụng.
- **Interview Questions:** ~12
- **References:** RFC 791 (IP), RFC 793 (TCP), Red Hat Networking Guide, Netplan.io Documentation, man 8 ip/nmcli.

### Module 16 — Remote Access & File Transfer
- **Learning Objectives:** Kiến trúc SSH (client-server, key exchange, host key), SSH key-based authentication, SCP/SFTP giao thức, rsync thuật toán đồng bộ delta, SSH tunneling giới thiệu.
- **Prerequisites:** Module 15
- **Difficulty:** Intermediate
- **Est. Pages:** 22–28
- **Est. Labs:** 3 (Beginner ×1, Intermediate ×2: rsync incremental backup qua SSH)
- **Mini Project:** Thiết lập SSH key-based login không mật khẩu giữa 3 VM, đồng bộ dữ liệu định kỳ bằng rsync + cron.
- **Enterprise Lab:** Không áp dụng (dùng lại ở Module 28).
- **Interview Questions:** ~12
- **References:** OpenSSH Documentation (openssh.com), RFC 4251–4254 (SSH Protocol Architecture), rsync.samba.org documentation.

### Module 17 — DNS & Name Resolution
- **Learning Objectives:** Cơ chế phân giải tên miền phía client (/etc/hosts, /etc/resolv.conf, nsswitch.conf), công cụ dig/nslookup/host, giới thiệu vai trò DNS server (bind9/unbound) ở mức khái niệm cho sysadmin (không đi sâu vận hành DNS server — thuộc phạm vi phần Networking riêng nếu cần mở rộng).
- **Prerequisites:** Module 16
- **Difficulty:** Intermediate
- **Est. Pages:** 14–18
- **Est. Labs:** 2 (Beginner ×1, Intermediate ×1)
- **Mini Project:** Chẩn đoán và sửa lỗi phân giải tên miền trên một VM bị cấu hình sai resolv.conf.
- **Enterprise Lab:** Không áp dụng.
- **Interview Questions:** ~8
- **References:** RFC 1034/1035 (DNS), man 5 resolv.conf/nsswitch.conf, man 1 dig.

### Module 18 — Firewall
- **Learning Objectives:** Netfilter kiến trúc trong kernel, iptables (legacy, vẫn cần hiểu để đọc hệ thống cũ), nftables (chuẩn hiện tại), firewalld (frontend quản lý zone trên RHEL-family), so sánh iptables vs nftables vs firewalld.
- **Prerequisites:** Module 17
- **Difficulty:** Intermediate → Advanced
- **Est. Pages:** 22–28
- **Est. Labs:** 3 (Beginner ×1, Intermediate ×1, Advanced ×1: rule set nftables cho web server)
- **Mini Project:** Viết bộ rule firewall bảo vệ 1 VM web server chỉ mở cổng 22/80/443.
- **Enterprise Lab:** Không áp dụng (dùng lại ở Module 26, 28).
- **Interview Questions:** ~12
- **References:** nftables.org Wiki, firewalld.org documentation, Netfilter/iptables project documentation.

---

## PART III — ADVANCED

### Module 19 — Storage Fundamentals: Partitioning & Filesystem
- **Learning Objectives:** MBR vs GPT, fdisk/parted/gdisk, tạo filesystem (mkfs), ext4 kiến trúc (journaling, inode table), XFS kiến trúc (B+tree, extent-based), so sánh ext4 vs XFS use case.
- **Prerequisites:** Module 18
- **Difficulty:** Advanced
- **Est. Pages:** 24–30
- **Est. Labs:** 3 (Intermediate ×2, Advanced ×1)
- **Mini Project:** Phân vùng một ổ đĩa mới, tạo cả ext4 và XFS trên các phân vùng khác nhau, benchmark I/O đơn giản.
- **Enterprise Lab:** Không áp dụng.
- **Interview Questions:** ~10
- **References:** man 8 mkfs.ext4/mkfs.xfs, kernel.org Documentation/filesystems, Red Hat Storage Administration Guide.

### Module 20 — LVM (Logical Volume Management)
- **Learning Objectives:** Kiến trúc LVM (Physical Volume → Volume Group → Logical Volume), lợi ích so với partition tĩnh, resize online, snapshot cơ chế copy-on-write.
- **Prerequisites:** Module 19
- **Difficulty:** Advanced
- **Est. Pages:** 20–26
- **Est. Labs:** 3 (Intermediate ×1, Advanced ×2: mở rộng LV online, tạo/restore snapshot)
- **Mini Project:** Thiết kế hệ thống LVM cho môi trường cần mở rộng dung lượng /var thường xuyên mà không downtime.
- **Enterprise Lab:** Không áp dụng (dùng lại ở Module 28).
- **Interview Questions:** ~10
- **References:** man 8 lvcreate/vgcreate/pvcreate, Red Hat LVM Administration Guide.

### Module 21 — RAID, Swap, Quota
- **Learning Objectives:** RAID levels (0/1/5/6/10) nguyên lý và trade-off, mdadm phần mềm RAID, swap cơ chế và khi nào cần, disk quota theo user/group.
- **Prerequisites:** Module 20
- **Difficulty:** Advanced
- **Est. Pages:** 18–24
- **Est. Labs:** 3 (Intermediate ×1, Advanced ×2)
- **Mini Project:** Dựng RAID 1 phần mềm bằng mdadm cho phân vùng dữ liệu quan trọng, cấu hình quota cho user.
- **Enterprise Lab:** Không áp dụng.
- **Interview Questions:** ~10
- **References:** man 8 mdadm, kernel.org RAID documentation, Red Hat Storage Guide (Quota).

### Module 22 — Shell Scripting & Bash Automation
- **Learning Objectives:** Cấu trúc script (shebang, biến, điều kiện, vòng lặp, hàm), exit code, xử lý tham số dòng lệnh, kết hợp với các lệnh ở Module 07 để tự động hoá tác vụ vận hành thực tế.
- **Prerequisites:** Module 21 (và Module 07, 11)
- **Difficulty:** Advanced
- **Est. Pages:** 28–36
- **Est. Labs:** 4 (Intermediate ×2, Advanced ×2)
- **Mini Project:** Viết bộ script vận hành: kiểm tra sức khoẻ hệ thống, cảnh báo qua log khi vượt ngưỡng, tự dọn log cũ.
- **Enterprise Lab:** Không áp dụng (dùng lại ở Module 27–28).
- **Interview Questions:** ~14
- **References:** GNU Bash Reference Manual, POSIX Shell Command Language, Google Shell Style Guide (tham khảo thực hành, không phải chuẩn chính thức).

### Module 23 — Backup & Restore Strategy
- **Learning Objectives:** Chiến lược backup (full/incremental/differential), quy tắc 3-2-1, công cụ (tar, rsync, dd cho image-level), kiểm thử phục hồi (restore test) — vì sao backup chưa test là chưa hoàn chỉnh.
- **Prerequisites:** Module 22 (và Module 08, 16)
- **Difficulty:** Advanced
- **Est. Pages:** 18–24
- **Est. Labs:** 3 (Intermediate ×1, Advanced ×2)
- **Mini Project:** Thiết kế và thực thi kịch bản backup + restore đầy đủ cho một VM dữ liệu, có kiểm thử khôi phục thành công.
- **Enterprise Lab:** Không áp dụng (dùng lại ở Module 28).
- **Interview Questions:** ~10
- **References:** man 1 rsync/tar/dd, Red Hat "Backup and Restore" documentation.

### Module 24 — Performance Monitoring & Tuning
- **Learning Objectives:** Chỉ số hiệu năng cốt lõi (CPU load, memory, I/O wait, context switch), top/htop, vmstat, iostat, sar (thu thập lịch sử), lsof, cách đọc và diễn giải số liệu để ra quyết định tuning.
- **Prerequisites:** Module 23 (và Module 11)
- **Difficulty:** Advanced
- **Est. Pages:** 24–30
- **Est. Labs:** 3 (Intermediate ×1, Advanced ×2)
- **Mini Project:** Chẩn đoán một VM bị giả lập quá tải CPU/I/O, xác định tiến trình gây nghẽn bằng bộ công cụ trên.
- **Enterprise Lab:** Không áp dụng (dùng lại ở Module 28).
- **Interview Questions:** ~12
- **References:** man 1 top/vmstat/iostat/sar/lsof, sysstat project documentation, kernel.org Documentation (performance).

### Module 25 — Advanced Troubleshooting & Diagnostics
- **Learning Objectives:** Phương pháp troubleshooting có hệ thống (triệu chứng → giả thuyết → kiểm chứng → khắc phục → phòng tránh), strace (theo dõi system call), tcpdump (bắt gói tin, đọc header cơ bản), dmesg, journalctl -k, phân biệt lỗi ứng dụng vs lỗi hệ thống vs lỗi mạng.
- **Prerequisites:** Module 24
- **Difficulty:** Advanced
- **Est. Pages:** 24–30
- **Est. Labs:** 3 (Advanced ×3: lỗi khởi động dịch vụ, lỗi mạng, lỗi hiệu năng)
- **Mini Project:** Chẩn đoán một dịch vụ web bị lỗi kết nối (giả lập) bằng strace + tcpdump + log, viết báo cáo RCA (Root Cause Analysis).
- **Enterprise Lab:** Không áp dụng (dùng lại ở Module 28).
- **Interview Questions:** ~12
- **References:** man 1 strace/tcpdump, kernel.org Documentation, tcpdump.org official documentation.

### Module 26 — Security Hardening
- **Learning Objectives:** Nguyên tắc Least Privilege, SELinux (kiến trúc MAC, context, mode Enforcing/Permissive) trên RHEL-family, AppArmor trên Ubuntu/SUSE (profile-based MAC) — so sánh SELinux vs AppArmor, Fail2ban chống brute-force, OpenSSH hardening (disable root login, key-only auth, port/protocol hardening), patch management liên hệ Module 12.
- **Prerequisites:** Module 25 (và Module 18)
- **Difficulty:** Advanced
- **Est. Pages:** 28–36
- **Est. Labs:** 4 (Intermediate ×1, Advanced ×3)
- **Mini Project:** Hardening toàn diện một VM: SSH, firewall, Fail2ban, SELinux/AppArmor enforcing, kiểm thử bằng thử tấn công brute-force giả lập.
- **Enterprise Lab:** Không áp dụng (dùng lại ở Module 28).
- **Interview Questions:** ~15
- **References:** SELinux Project Documentation (selinuxproject.org), AppArmor Wiki (gitlab.com/apparmor), Fail2ban official documentation, OpenSSH Documentation, CIS Benchmarks (tham khảo thực hành ngành).

---

## PART IV — ENTERPRISE

### Module 27 — Enterprise Deployment Patterns
- **Learning Objectives:** Golden image / templating, kiến trúc tách vai trò server (web/app/db/backup/monitoring), quản lý cấu hình nhất quán qua nhiều máy (giới thiệu tư duy, không đi sâu công cụ CM cụ thể — thuộc phạm vi DevOps riêng), tài liệu hoá hạ tầng (runbook, inventory).
- **Prerequisites:** Module 26 (tổng hợp toàn bộ Part I–III)
- **Difficulty:** Enterprise
- **Est. Pages:** 20–26
- **Est. Labs:** 2 (Advanced ×2)
- **Mini Project:** Viết runbook triển khai chuẩn hoá cho một server role bất kỳ, đủ để người khác làm theo mà không cần hỏi lại.
- **Enterprise Lab:** Chuẩn bị 3 VM (Web/DB/Backup) theo golden image thống nhất cho Module 28.
- **Interview Questions:** ~10
- **References:** Red Hat "Enterprise Linux Deployment" documentation, tổng hợp best practice từ các module trước.

### Module 28 — Enterprise Capstone Project
- **Learning Objectives:** Tích hợp toàn bộ kiến thức Part I–III vào một hệ thống nhiều máy hoàn chỉnh.
- **Prerequisites:** Toàn bộ Module 00–27
- **Difficulty:** Enterprise
- **Est. Pages:** 35–50
- **Est. Labs:** 1 dự án lớn, chia nhiều giai đoạn (tương đương 6–8 lab nhỏ)
- **Mini Project:** (không áp dụng — đây là dự án tổng)
- **Enterprise Lab:** Triển khai 3 VM: **Web** (Nginx + firewall + SSH hardening), **DB** (lưu trữ dữ liệu qua LVM, backup định kỳ), **Backup** (nhận rsync từ 2 VM còn lại, log tập trung qua rsyslog). Bao gồm: quản trị user tập trung, giám sát hiệu năng, log tập trung, chính sách firewall giữa các VM, kịch bản backup/restore có kiểm thử, checklist hardening bảo mật, và bài troubleshooting mô phỏng sự cố thực tế (một trong các dịch vụ ngừng hoạt động, người học phải tự chẩn đoán).
- **Interview Questions:** ~15 (dạng tình huống/case study)
- **References:** Tổng hợp toàn bộ tài liệu tham chiếu từ Module 00–27.

---

## Tự kiểm tra TOC (Self-Check)

| Hạng mục | Đã bao phủ? | Ghi chú |
|---|---|---|
| Kiến thức nền (lịch sử, kiến trúc, boot) | Có | Module 00–04 |
| Dòng lệnh & xử lý văn bản | Có | Module 05–08 |
| Quản trị người dùng/quyền | Có | Module 09–10 |
| Process & dịch vụ hệ thống | Có | Module 11, 13 |
| Package management | Có | Module 12 |
| Logging | Có | Module 14 |
| Networking & remote access | Có | Module 15–18 |
| Storage nâng cao | Có | Module 19–21 |
| Automation | Có | Module 22 |
| Backup/Restore | Có | Module 23 |
| Performance | Có | Module 24 |
| Troubleshooting | Có | Module 25 (và phần Troubleshooting riêng trong mọi module) |
| Security | Có | Module 10, 18, 26 |
| Enterprise / Best Practices tổng hợp | Có | Module 27–28 |
| Virtualization / môi trường lab | Có | Module 02 |

Không phát hiện khoảng trống kiến thức nền so với yêu cầu ban đầu. Các chủ đề DNS server chuyên sâu (BIND9 authoritative/recursive resolver vận hành) và Configuration Management (Ansible...) được ghi nhận là **ngoài phạm vi** giáo trình Linux System Administrator thuần — có thể đề xuất thành giáo trình riêng (đã có sẵn folder "DevOps Automation CI-CD" trong SysOps-DevOps cho phần đó).

---

## Bước tiếp theo

TOC này cần được duyệt trước khi viết nội dung. Sau khi xác nhận, sẽ bắt đầu viết **Module 00** theo đúng cấu trúc file đã thống nhất (README.md, 01-Introduction.md ... 08-Summary.md, images/, labs/, scripts/), không viết nhiều module cùng lúc.

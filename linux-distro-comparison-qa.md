# Linux Distro — So sánh & Hỏi đáp

> Tài liệu ôn tập: So sánh các distro Linux phổ biến, câu hỏi và câu trả lời thực tế cho sysadmin/DevOps.

---

## 1. Bảng so sánh Distro Linux

| Tiêu chí | Ubuntu | RHEL / AlmaLinux / Rocky | SUSE / openSUSE | Kali Linux | Debian |
|---|---|---|---|---|---|
| **Mục đích chính** | Dev, Cloud, SME | Enterprise, Production | Công nghiệp, SAP | Security, Pentest | Stable server |
| **Chi phí** | Free | RHEL trả phí / AlmaLinux & Rocky Free | Trả phí (SLES) / Free (openSUSE) | Free | Free |
| **Lifecycle** | LTS: 5 năm (+10 ESM) | 10+ năm | 10+ năm | Rolling | 5+ năm |
| **Package manager** | apt (deb) | dnf/yum (rpm) | zypper (rpm) | apt (deb) | apt (deb) |
| **Vendor support** | Canonical | Red Hat | SUSE | Offensive Security | Community |
| **Phù hợp cloud** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐ | ⭐⭐⭐⭐ |
| **Bảo mật / Compliance** | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| **CI/CD / DevOps** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐ |
| **Độ khó sử dụng** | Dễ | Trung bình | Trung bình | Khó | Trung bình |

---

## 2. Chọn Distro theo loại doanh nghiệp

### 🏦 Ngân hàng, Chứng khoán, Y khoa, Cơ quan Nhà nước
**→ RHEL (trả phí) hoặc AlmaLinux / Rocky Linux (free)**

- Lifecycle 10+ năm → ổn định lâu dài
- Compliance bắt buộc (ISO, PCI-DSS, HIPAA...)
- Vendor support + SLA đảm bảo
- Ecosystem: Oracle DB, SAP tích hợp tốt
- Audit và security cực kỳ chặt chẽ

### 🏭 Nhà máy, Tập đoàn sản xuất (giày da, may mặc...)
**→ SUSE Linux Enterprise (SLES)**

- Rất mạnh trong môi trường công nghiệp và SAP
- Quản lý hệ thống tốt với YaST
- Linh hoạt hơn RHEL trong triển khai on-premise
- Nhược: ít phổ biến, ecosystem nhỏ hơn

### 💻 Công ty IT, Thương mại điện tử, Startup, SME
**→ Ubuntu Server (LTS)**

- Dev-friendly, tài liệu phong phú
- Tương thích tốt với AWS, GCP, Azure
- CI/CD (Jenkins, GitLab CI) dễ build
- Community lớn, dễ tuyển dụng nhân sự

### 🔐 Công ty bảo mật, Pentest
**→ Kali Linux**

- Tích hợp sẵn 600+ công cụ bảo mật
- Dùng cho kiểm thử xâm nhập, forensics, CTF

---

## 3. Kiến trúc Linux

```
User → Shell (bash) → Kernel → Hardware
```

| Thành phần | Vai trò |
|---|---|
| **Kernel** | Quản lý CPU, RAM, Disk, Process |
| **Shell** | Nhận lệnh từ user, truyền xuống kernel |
| **Applications** | nginx, mysql, docker, ssh... |

---

## 4. Q&A Ôn tập

### Q1: Linux khác Ubuntu như thế nào?

**A:** Linux là **hệ điều hành nhân mở (kernel)** do Linus Torvalds tạo ra năm 1991. Ubuntu là một **distro (bản phân phối)** được xây dựng dựa trên Linux kernel, kèm thêm giao diện, package manager (apt), và phần mềm mặc định. Linux là "cha", Ubuntu là "con".

---

### Q2: Khi nào cần upgrade kernel?

**A:**
- Có lỗ hổng bảo mật nghiêm trọng (Critical CVE)
- Cần hỗ trợ hardware mới
- Bug ảnh hưởng đến production
- Cần tính năng kernel mới (eBPF, io_uring...)

---

### Q3: Upgrade kernel an toàn, giảm downtime như thế nào?

**A — 3 chiến lược:**

**1. Upgrade truyền thống** (có downtime):
```bash
sudo apt update && sudo apt install linux-image-generic
# reboot để áp dụng
```

**2. Live patching** (zero downtime):
- `kpatch` — Red Hat
- `ksplice` — Oracle
- `livepatch` — Ubuntu

**3. Rolling upgrade** (Cluster):
- Upgrade từng node một, không tắt toàn bộ hệ thống

**Quy trình an toàn:**
```bash
# 1. Kiểm tra kernel hiện tại
uname -r
cat /etc/os-release

# 2. Backup & Snapshot VM trước khi upgrade

# 3. Giữ kernel cũ làm fallback
awk -F\' '$1=="menuentry " {print $2}' /boot/grub/grub.cfg
```

---

### Q4: Luồng xử lý khi gõ lệnh `ls` là gì?

**A:**
1. User gõ `ls` vào terminal
2. **Shell (bash)** nhận lệnh, tìm binary tại `/bin/ls`
3. Shell gọi **system call** xuống Kernel
4. **Kernel** đọc filesystem từ Disk (Hardware)
5. Kết quả trả về Shell → hiển thị ra màn hình

---

### Q5: Chia disk như thế nào khi cài Linux cho production?

**A — Option A (Production chuẩn):**

| Partition | Dung lượng | Lý do |
|---|---|---|
| `/boot` | 1 GB | Chứa kernel, nhỏ là đủ |
| `/` (root) | 20–30 GB | Chỉ chứa OS, giữ gọn |
| `/var` | 20–100+ GB | Logs, Docker, Kafka, DB... |
| `/home` | Phần còn lại | Dữ liệu user |
| `swap` | 2–8 GB | Backup RAM |

> ⚠️ **Tránh để đầy `/var` hoặc `/`** — đây là nguyên nhân server crash phổ biến nhất.

**Option B (DevOps / Lab):** Thêm `/opt` 20–100 GB cho Minikube, Elasticsearch, Docker volumes.

**Option C (VM nhỏ / lab nhanh):** Gộp tất cả vào `/` 40–60 GB + swap 2 GB.

---

### Q6: Kể tên doanh nghiệp lớn đang dùng Linux?

**A:**
- **Google** — toàn bộ infrastructure, Android
- **Amazon (AWS)** — Amazon Linux, EC2
- **Facebook/Meta** — custom Linux kernel
- **NASA, CERN** — tính toán khoa học
- **Ngân hàng lớn (Vietcombank, BIDV...)** — RHEL/AlmaLinux
- **Samsung, Tesla** — embedded Linux

---

## 5. Lệnh cơ bản kiểm tra hệ thống

```bash
whoami          # User hiện tại
uname -r        # Phiên bản kernel
uname -a        # Toàn bộ thông tin hệ thống
cat /etc/os-release   # Distro đang dùng
lsblk           # Xem phân vùng disk
df -h           # Dung lượng disk đã dùng
free -h         # RAM và swap
```

---

## 6. Cheat sheet — Nhớ nhanh

```
Dev / Cloud / Startup     → Ubuntu
Ngân hàng / Chính phủ    → RHEL / AlmaLinux / Rocky
Nhà máy / SAP            → SUSE
Security / Pentest        → Kali Linux
Stable / Minimal          → Debian
```

---

*Tài liệu học tập — Linux Basic OS | SAP Bootcamp 2026*

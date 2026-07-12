---
title: "04 - Commands"
module: 02
tags: [linux, sysadmin, module-02, commands, vagrant, vboxmanage]
---

# 04 — Command: Vagrant CLI

> [!info] Chạy ở đâu
> Toàn bộ lệnh `vagrant` chạy trên **máy host** (Windows/macOS/Linux của bạn), không phải bên trong VM — Vagrant là công cụ điều phối từ bên ngoài. Chỉ sau khi `vagrant ssh` bạn mới thực sự ở bên trong VM.

## `vagrant init` — Khởi tạo Vagrantfile

### Nguyên lý

Sinh ra một file `Vagrantfile` mẫu trong thư mục hiện tại, dùng làm điểm bắt đầu để chỉnh sửa. Đây là bước tương đương "khai báo ý định" trước khi tạo VM thật.

### Examples

```bash
mkdir lab-web01 && cd lab-web01

# Khởi tạo Vagrantfile dùng box Ubuntu 24.04 LTS (Bento — xem ghi chú bên dưới)
vagrant init bento/ubuntu-24.04
```

> [!warning] Vì sao dùng `bento/ubuntu-24.04` thay vì `ubuntu/noble64`
> Trước đây `ubuntu/noble64` là box chính thức do Canonical phát hành. Từ Ubuntu 24.04 (Noble) trở đi, Canonical **ngừng phát hành box Vagrant chính thức** (do Vagrant bị gỡ khỏi Ubuntu archive sau khi HashiCorp đổi giấy phép Vagrant sang Business Source License năm 2023). Namespace cộng đồng `generic/*` (Roboxes) cũng không còn được cập nhật đầy đủ sau khi Vagrant Cloud chuyển sang HCP. Tại thời điểm biên soạn (07/2026), **`bento/ubuntu-24.04`** (dự án Chef Bento, mã nguồn mở, cập nhật thường xuyên, hỗ trợ cả VirtualBox/VMware/Parallels) là lựa chọn được HashiCorp khuyến nghị thay thế. Luôn kiểm tra lại trên `portal.cloud.hashicorp.com/vagrant/discover` trước khi dùng, vì đây là mảng thay đổi nhanh.

### Best Practice

- Mỗi VM/dự án lab nên có một thư mục riêng chứa Vagrantfile của nó — tránh gộp nhiều VM không liên quan vào cùng một Vagrantfile trừ khi cố ý dựng multi-machine lab (dùng ở Mini Project [[05-Labs]]).

## `vagrant up` — Tạo và khởi động VM

### Nguyên lý

Đọc `Vagrantfile`, tải box được khai báo (nếu chưa có sẵn trong cache local), gọi tới provider (VirtualBox/VMware) để tạo VM theo đúng cấu hình (RAM, CPU, network, thư mục đồng bộ), rồi khởi động VM.

### Parameters

| Cờ | Ý nghĩa |
|---|---|
| (không cờ) | Tạo/khởi động toàn bộ VM khai báo trong Vagrantfile |
| `<tên-máy>` | Chỉ tạo/khởi động một máy cụ thể trong Vagrantfile multi-machine |
| `--provider=<tên>` | Chỉ định rõ provider muốn dùng (ví dụ `virtualbox`, `vmware_desktop`) nếu máy có nhiều provider cài sẵn |

### Examples

```bash
# Tạo và khởi động VM theo Vagrantfile trong thư mục hiện tại
vagrant up

# Chỉ định rõ provider (hữu ích khi cài cả VirtualBox lẫn VMware)
vagrant up --provider=virtualbox

# Với Vagrantfile multi-machine, chỉ khởi động máy "db01"
vagrant up db01
```

### Troubleshooting

- **Triệu chứng:** `vagrant up` báo lỗi liên quan tới VT-x/AMD-V ngay khi khởi động VM.
  - **Nguyên nhân:** Tính năng ảo hóa phần cứng chưa được bật trong BIOS/UEFI (đã giải thích ở [[02-Theory]]).
  - **Khắc phục:** Vào BIOS/UEFI, bật Intel VT-x/AMD-V (tên gọi cụ thể tùy hãng mainboard, thường nằm trong mục CPU Configuration/Advanced).
- **Triệu chứng:** `vagrant up` treo lâu ở bước "Downloading box".
  - **Kiểm tra:** Kết nối internet, hoặc box đã đổi tên/ngừng phát hành trên Vagrant Cloud.
  - **Khắc phục:** Kiểm tra tên box chính xác trên `app.vagrantup.com/boxes/search`, hoặc dùng `vagrant box add` thủ công trước.

## `vagrant ssh` — Kết nối vào VM

### Nguyên lý

Vagrant tự động cấu hình SSH key khi tạo VM (không cần bạn tự quản lý key/password thủ công như SSH thông thường — cơ chế SSH đầy đủ học ở Module 16), nên `vagrant ssh` chỉ cần chạy trong đúng thư mục có Vagrantfile tương ứng.

### Examples

```bash
vagrant ssh

# Với multi-machine, chỉ định rõ máy cần vào
vagrant ssh web01
```

## `vagrant halt` / `vagrant destroy` / `vagrant status`

### Nguyên lý và khác biệt cốt lõi

| Lệnh | Hành động | Ổ đĩa ảo còn giữ không? | `vagrant up` sau đó |
|---|---|---|---|
| `vagrant halt` | Tắt VM (giống shutdown máy thật) | Còn | Khởi động lại đúng VM cũ, còn nguyên dữ liệu |
| `vagrant destroy` | Xóa hẳn VM khỏi provider | **Mất** | Tạo VM hoàn toàn mới từ Vagrantfile |
| `vagrant suspend` | Tạm dừng, lưu trạng thái RAM ra đĩa (giống ngủ đông) | Còn (kèm state RAM) | Khôi phục đúng trạng thái đang dừng, nhanh hơn halt |

### Examples

```bash
# Xem trạng thái VM hiện tại
vagrant status

# Tắt VM, giữ lại để dùng tiếp sau
vagrant halt

# Xóa hẳn VM (cẩn trọng — mất toàn bộ thay đổi bên trong)
vagrant destroy -f

# Xem trạng thái tất cả VM Vagrant từng tạo trên toàn máy host
vagrant global-status
```

> [!warning] `vagrant destroy -f` không có bước xác nhận lại
> Cờ `-f` (force) bỏ qua câu hỏi xác nhận. Trên VM đang chứa dữ liệu lab quan trọng chưa backup, luôn chạy `vagrant destroy` **không** có `-f` trước để được hỏi xác nhận lại — nguyên tắc này áp dụng chung với mọi lệnh phá hủy dữ liệu trong toàn giáo trình.

### Best Practice

- Dùng `vagrant halt` cho công việc tạm dừng ngắn ngày (qua đêm, nghỉ giữa buổi học).
- Chỉ dùng `vagrant destroy` khi thực sự muốn bắt đầu lại từ đầu — đây là điểm mạnh cốt lõi của mô hình "infrastructure as code": phá hủy không đáng sợ vì `vagrant up` sẽ tái tạo chính xác từ Vagrantfile.

## `VBoxManage` — Điều khiển VirtualBox qua dòng lệnh (bổ trợ, không thay thế Vagrant)

### Nguyên lý

Trong khi Vagrant làm việc ở tầng khai báo (declarative, không cần biết chi tiết provider), `VBoxManage` là công cụ dòng lệnh gốc của VirtualBox, thao tác trực tiếp ở tầng thấp hơn — hữu ích khi cần chỉnh cấu hình mà Vagrant không hỗ trợ sẵn qua Vagrantfile.

### Examples

```bash
# Liệt kê toàn bộ VM VirtualBox đang có trên máy (kể cả VM tạo ngoài Vagrant)
VBoxManage list vms

# Xem chi tiết cấu hình một VM cụ thể
VBoxManage showvminfo "lab-web01_default_..."
```

### Enterprise Usage

Trong thực tế, `VBoxManage` (hoặc tương đương phía VMware là `vmrun`) thường được gọi từ trong khối `config.vm.provider` của Vagrantfile để tinh chỉnh thông số nâng cao (ví dụ bật nested virtualization, giới hạn CPU cụ thể) mà cú pháp Vagrantfile chuẩn chưa hỗ trợ trực tiếp.

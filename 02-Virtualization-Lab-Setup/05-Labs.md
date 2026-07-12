---
title: "05 - Labs"
module: 02
tags: [linux, sysadmin, module-02, labs]
---

# 05 — Labs

## Lab 1 — Beginner: Cài đặt hypervisor và kiểm tra hỗ trợ ảo hóa

**Mục tiêu:** Có một hypervisor Type 2 hoạt động trên máy host.

**Các bước:**

1. Kiểm tra CPU có hỗ trợ ảo hóa phần cứng không: Windows dùng Task Manager → tab Performance → mục "Virtualization"; Linux dùng `egrep -c '(vmx|svm)' /proc/cpuinfo` (kết quả > 0 nghĩa là CPU hỗ trợ — lưu ý đây chỉ xác nhận CPU hỗ trợ, không xác nhận đã bật trong BIOS).
2. Nếu chưa bật, vào BIOS/UEFI bật Intel VT-x/AMD-V (xem [[06-Troubleshooting]] nếu không tìm thấy tùy chọn).
3. Tải và cài đặt **VirtualBox** (virtualbox.org) hoặc **VMware Workstation Pro** (qua tài khoản Broadcom, miễn phí — xem [[02-Theory]]).
4. Tạo thử một VM trống qua giao diện đồ họa (chưa cần cài OS) để xác nhận hypervisor hoạt động: cấp 2GB RAM, 1 vCPU, 20GB ổ đĩa ảo.

**Kết quả cần đạt:** Một hypervisor cài đặt thành công, tạo được VM trống qua GUI không lỗi.

## Lab 2 — Intermediate: Cài Vagrant và dựng VM đầu tiên bằng Vagrantfile

**Mục tiêu:** Thay thế thao tác GUI ở Lab 1 bằng quy trình khai báo qua Vagrant.

**Các bước:**

1. Cài Vagrant từ developer.hashicorp.com/vagrant/install.
2. Tạo thư mục lab, chạy `vagrant init bento/ubuntu-24.04` (xem ghi chú lý do dùng box Bento thay vì `ubuntu/noble64` ở [[04-Commands]]).
3. Mở `Vagrantfile` vừa sinh ra, đọc qua các dòng comment có sẵn để hiểu cấu trúc (chưa cần sửa gì).
4. Chạy `vagrant up`, quan sát toàn bộ quá trình (tải box, tạo VM, khởi động).
5. `vagrant ssh` vào VM, chạy `hostnamectl` (đã học ở Module 00) để xác nhận đang ở trong Ubuntu.
6. Thoát ra (`exit`), chạy `vagrant halt` rồi `vagrant up` lại — xác nhận VM khởi động lại đúng trạng thái cũ.

**Kết quả cần đạt:** Một VM Ubuntu hoạt động hoàn toàn qua Vagrant, không cần chạm vào giao diện đồ họa của hypervisor.

## Lab 3 — Advanced: Multi-machine Vagrantfile — dựng 3 VM trống (Mini Project của module)

**Mục tiêu:** Đây chính là Mini Project được định nghĩa trong Master TOC: chuẩn bị sẵn hạ tầng 3 VM cho các Enterprise Lab về sau.

**Yêu cầu:** Viết một Vagrantfile duy nhất định nghĩa 3 máy: `web01`, `db01`, `backup01`, mỗi máy dùng box `bento/ubuntu-24.04`, network mode **Private Network** (tương đương Host-only, cho phép 3 VM này thấy nhau) với dải IP tĩnh tự chọn (ví dụ `192.168.56.11`, `.12`, `.13`).

```ruby
Vagrant.configure("2") do |config|
  machines = {
    "web01"    => "192.168.56.11",
    "db01"     => "192.168.56.12",
    "backup01" => "192.168.56.13"
  }

  machines.each do |name, ip|
    config.vm.define name do |node|
      node.vm.box = "bento/ubuntu-24.04"
      node.vm.hostname = name
      node.vm.network "private_network", ip: ip
      node.vm.provider "virtualbox" do |vb|
        vb.memory = 1024
        vb.cpus = 1
      end
    end
  end
end
```

**Các bước:**

1. Lưu Vagrantfile trên vào một thư mục riêng (ví dụ `enterprise-lab/`).
2. Chạy `vagrant up` — cả 3 VM sẽ được tạo tuần tự.
3. `vagrant ssh web01`, từ trong VM này thử `ping 192.168.56.12` (db01) để xác nhận 3 VM thấy nhau qua Private Network.
4. `vagrant status` để xem trạng thái cả 3 máy cùng lúc.

**Kết quả cần đạt:** 3 VM trống, đặt tên và IP tĩnh theo đúng vai trò dự kiến, thấy nhau qua mạng nội bộ cô lập, sẵn sàng để các module sau cài đặt OS/dịch vụ thật lên (Module 03 trở đi sẽ dùng lại 3 VM này).

## Lab 4 — Enterprise: Không áp dụng ở module này

> [!note] Vì sao không có Enterprise Lab ở đây
> Theo đúng TOC đã duyệt và quy tắc tự kiểm tra: 3 VM dựng ở Lab 3 hiện vẫn là hạ tầng trống, chưa có OS được cấu hình đầy đủ (việc cài đặt chi tiết là nội dung Module 03), chưa có dịch vụ nào chạy. Một "Enterprise Lab" ở giai đoạn này sẽ chỉ là hình thức. 3 VM này sẽ được cài Linux ở Module 03, cấu hình dần vai trò thật (web server, database, backup) qua các module tiếp theo, và hoàn thiện thành Enterprise Lab thật sự ở **Module 27–28**.

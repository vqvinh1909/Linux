---
title: "05 - Labs"
module: 27
tags: [linux, sysadmin, module-27, labs]
---

# 05 — Labs

## Lab 1 (Beginner): Viết Ansible playbook tái sử dụng từ Module 26

```bash
mkdir -p ~/golden-image-lab/playbooks
cat > ~/golden-image-lab/playbooks/hardening.yml << 'EOF'
---
- hosts: all
  become: true
  tasks:
    - name: Tat root login qua SSH
      lineinfile:
        path: /etc/ssh/sshd_config
        regexp: '^PermitRootLogin'
        line: 'PermitRootLogin no'
      notify: restart sshd
  handlers:
    - name: restart sshd
      service:
        name: sshd
        state: restarted
EOF
```

## Lab 2 (Intermediate): Chạy playbook lên server mutable đang có (mô phỏng "kênh 2")

```bash
ansible-playbook -i "backup01," -u vinh --become playbooks/hardening.yml
ssh backup01 grep PermitRootLogin /etc/ssh/sshd_config      # xac nhan da ap dung
```

## Lab 3 (Intermediate): Viết Runbook cho quy trình restart dịch vụ có kiểm tra

Dựa theo mẫu ở [[04-Commands]], viết một runbook đầy đủ cho quy trình "restart PostgreSQL trên db01 khi phát hiện memory leak" — bao gồm điều kiện tiên quyết, các bước, tiêu chí thành công, và rollback.

## Lab 4 (Advanced): Phân tách quyền `sudo` theo vai trò

```bash
sudo groupadd dba
sudo usermod -aG dba <user_lab>
sudo visudo -f /etc/sudoers.d/dba-role
# them: %dba ALL=(root) NOPASSWD: /usr/bin/systemctl restart postgresql
# (chay duoi quyen root vi restart mot systemd unit la thao tac toan he thong,
#  khong phai thao tac tren du lieu cua rieng user postgres)

sudo visudo -c -f /etc/sudoers.d/dba-role      # kiem tra cu phap
su - <user_lab>
sudo systemctl restart postgresql                  # ky vong: THANH CONG (dung quyen)
sudo useradd hacker                                    # ky vong: THAT BAI (ngoai pham vi quyen dba)
```

## Lab 5 (Mini Project — Enterprise): Xây dựng quy trình Golden Image hoàn chỉnh cho `web01`

Kịch bản: chuẩn hóa `web01` thành golden image, đảm bảo mọi web server mới trong tương lai đều khởi tạo nhất quán.

```bash
# Buoc 1: viet Ansible playbook tong hop moi hardening + cau hinh chuan (tu Module 18, 24, 26)
# Buoc 2: viet Packer template goi playbook nay (xem 04-Commands)
packer init golden-image.pkr.hcl
packer validate golden-image.pkr.hcl
packer build golden-image.pkr.hcl

# Buoc 3: xac nhan image duoc tao, ghi lai version/checksum vao tai lieu quan ly image
```

Câu hỏi tự kiểm: nếu 6 tháng sau cần vá một lỗ hổng bảo mật mới trên mọi server đã tạo từ golden image này, quy trình Immutable đòi hỏi bạn làm gì khác so với quy trình Mutable truyền thống?

## Lab 6 (Enterprise)

> [!note] Ghi chú phạm vi
> Lab 5 là mô hình thu nhỏ của pipeline CI/CD xây dựng golden image thực tế trong doanh nghiệp — thường được tự động hóa hoàn toàn (build lại định kỳ, quét lỗ hổng bảo mật tự động trên image mới trước khi phát hành) chứ không chạy thủ công như trong lab.

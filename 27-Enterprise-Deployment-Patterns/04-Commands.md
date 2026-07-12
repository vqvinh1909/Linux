---
title: "04 - Commands"
module: 27
tags: [linux, sysadmin, module-27, commands]
---

# 04 — Cấu hình mẫu: Packer, Ansible, Runbook, sudoers

## Packer template tối giản (khái niệm)

```hcl
# golden-image.pkr.hcl
source "vmware-iso" "base" {
  iso_url      = "ubuntu-24.04-server.iso"
  ssh_username = "packer"
}

build {
  sources = ["source.vmware-iso.base"]

  provisioner "ansible" {
    playbook_file = "./playbooks/hardening.yml"    # dung LAI playbook cua Module 26
  }
}
```

```bash
packer init golden-image.pkr.hcl
packer validate golden-image.pkr.hcl
packer build golden-image.pkr.hcl
```

## Ansible playbook dùng chung cho cả golden image và server mutable

```yaml
# playbooks/hardening.yml
---
- hosts: all
  become: true
  roles:
    - ssh_hardening        # tu Module 26
    - fail2ban_setup           # tu Module 26
    - sysstat_enable           # tu Module 24
```

```bash
# Ap dung LEN server mutable dang chay (khong qua Packer)
ansible-playbook -i inventory.ini playbooks/hardening.yml
```

## Phân tách quyền `sudo` theo vai trò

```bash
# /etc/sudoers.d/sysadmin-role
%sysadmins ALL=(ALL) ALL

# /etc/sudoers.d/dba-role - CHI quyen lien quan database, KHONG full sudo
%dba ALL=(postgres) NOPASSWD: /usr/bin/systemctl restart postgresql, /usr/bin/pg_ctl

# /etc/sudoers.d/audit-role - CHI quyen doc, khong sua
%audit ALL=(ALL) NOPASSWD: /usr/bin/journalctl, /usr/bin/cat /var/log/*, /usr/sbin/ausearch
```

```bash
sudo visudo -c -f /etc/sudoers.d/dba-role     # LUON kiem tra cu phap truoc khi ap dung
```

## Mẫu Runbook (Markdown)

```markdown
# Runbook: Trien khai ban va bao mat khan cap len web01

## Muc dich
Vá lỗ hổng CVE-XXXX-YYYY trên nginx, mức độ nghiêm trọng cao.

## Dieu kien tien quyet
- [ ] Đã backup /etc/nginx (Module 23)
- [ ] Đã thông báo maintenance window cho team liên quan

## Cac buoc
1. `sudo apt update && sudo apt list --upgradable | grep nginx`
2. `sudo apt install --only-upgrade nginx`
3. `sudo nginx -t` (kiểm tra cấu hình trước khi reload)
4. `sudo systemctl reload nginx`

## Tieu chi thanh cong
- `curl -I https://web01.internal` trả về `200 OK`
- `nginx -v` hiển thị phiên bản đã vá

## Rollback (neu that bai)
1. `sudo apt install nginx=<phien_ban_cu>`
2. `sudo systemctl restart nginx`
3. Xác nhận lại tiêu chí thành công ở trên
```

> [!note] Runbook không phải là tài liệu "viết một lần rồi bỏ"
> Runbook cần được cập nhật mỗi khi quy trình thực tế thay đổi, và lý tưởng nên được kiểm thử định kỳ (tương tự kiểm thử restore ở Module 23) để đảm bảo các bước vẫn còn đúng.

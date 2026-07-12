---
title: "06 - Troubleshooting"
module: 12
tags: [linux, sysadmin, module-12, troubleshooting]
---

# 06 — Troubleshooting

## Sự cố 1: "Unable to lock the administration directory" / "Could not get lock"

**Triệu chứng:** `apt`/`dpkg` báo file lock đang bị giữ bởi tiến trình khác.

**Chẩn đoán:**
```bash
sudo lsof /var/lib/dpkg/lock-frontend      # xem tien trinh nao dang giu lock
ps aux | grep -i apt                          # kiem tra co tien trinh apt/unattended-upgrade khac dang chay
```

**Nguyên nhân thường gặp:** một tiến trình `apt`/`unattended-upgrades` khác (thường chạy tự động nền) đang hoạt động, hoặc một phiên `apt` trước đó bị kill giữa chừng để lại lock file "mồ côi".

**Khắc phục:** đợi tiến trình đang chạy hoàn tất (an toàn nhất); chỉ xóa lock file thủ công (`rm /var/lib/dpkg/lock*`) nếu **chắc chắn** không có tiến trình nào thật sự đang giữ nó, sau đó chạy `sudo dpkg --configure -a` để hoàn tất trạng thái dang dở.

## Sự cố 2: Lỗi GPG "NO_PUBKEY" hoặc "signatures couldn't be verified"

**Chẩn đoán:**
```bash
sudo apt update 2>&1 | grep NO_PUBKEY     # tim ma key con thieu
```

**Khắc phục:**
```bash
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys <ma_key>   # cach cu
# hoac cach hien dai hon:
curl -fsSL https://repo-url/key.gpg | sudo gpg --dearmor -o /etc/apt/keyrings/repo.gpg
```

**Nguyên nhân thường gặp:** thêm repository bên thứ ba mà chưa import public key tương ứng, hoặc key đã hết hạn (repository thay key mới nhưng client chưa cập nhật).

## Sự cố 3: Dependency conflict ("held broken packages" / "conflicting requests")

**Chẩn đoán:**
```bash
apt-cache policy ten-goi         # xem cac phien ban co san, phien ban da cai
sudo apt install -f                # thu de apt tu de xuat huong giai quyet
```

**Nguyên nhân gốc:** một package đã cài yêu cầu phiên bản dependency khác với package mới muốn cài — thường xảy ra khi trộn package từ nhiều repository không tương thích (ví dụ thêm PPA bên thứ ba không dành cho đúng phiên bản distro).

**Khắc phục:** ưu tiên gỡ bỏ repository không tương thích thay vì ép cài bằng `--force` (dễ làm hỏng hệ thống nghiêm trọng hơn); kiểm tra kỹ nguồn gốc mọi repository bên thứ ba trước khi thêm vào production.

## Sự cố 4: Package bị "hold", không nâng cấp được dù có bản mới

**Chẩn đoán:**
```bash
apt-mark showhold                # (Debian/Ubuntu) xem danh sach package dang bi giu
dnf versionlock list                # (RHEL-family, can plugin versionlock)
```

**Nguyên nhân:** package bị chủ động đánh dấu "hold"/"versionlock" — thường có chủ đích (ví dụ tránh nâng cấp kernel gây mất tương thích driver) nhưng bị quên, gây hiểu lầm là lỗi.

**Khắc phục:** `sudo apt-mark unhold ten-goi` để bỏ giữ, cân nhắc kỹ trước khi bỏ nếu không rõ lý do ban đầu package bị hold.

## Common Mistakes

- Quên `apt update` trước khi `apt install`, cài nhầm phiên bản đã lỗi thời trong cache.
- Dùng `apt purge` khi chỉ định dùng lại package sau này — mất luôn file cấu hình đã tùy chỉnh.
- Trộn package từ nhiều PPA/repository bên thứ ba không tương thích trên cùng một hệ thống production.
- Bỏ qua cảnh báo GPG bằng cờ "trusted" trên repository kết nối Internet thật (chỉ chấp nhận được trong lab nội bộ cô lập).

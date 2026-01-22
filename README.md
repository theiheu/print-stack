Ok, tao viết **README.md hoàn chỉnh – copy là dùng**, đúng chuẩn GitHub / nội bộ công ty.
Nội dung **rõ ràng – có cảnh báo – có sơ đồ – có lệnh chạy**.

---

```md
# 🖨️ Docker All-in-One Print Server (CUPS + Web Print)

Hệ thống **Print Server nội bộ** cho phép:

- 📱 Điện thoại / 💻 PC **quét QR**
- 🌐 Upload file (PDF / JPG / PNG)
- 🖨️ In trực tiếp qua máy in USB
  👉 **Không cần cài driver trên client**

---

## 🧠 Kiến trúc hệ thống
```

📱 Phone / 💻 PC
|
QR Code
|
🌐 Web Print (Flask)
|
🧾 CUPS (Docker)
|
🖨️ Máy in USB

```

---

## ✅ Tính năng
- Quét QR → upload → in
- Hỗ trợ Android / iOS / PC
- Không phụ thuộc hãng máy in
- Chạy 100% trong Docker
- Deploy 1 lệnh là xong

---

## ⚠️ CẢNH BÁO BẢO MẬT (RẤT QUAN TRỌNG)
- Container chạy `privileged: true`
- Chỉ sử dụng **trong mạng LAN**
- ❌ KHÔNG expose ra Internet
- Nên dùng firewall để giới hạn IP

---

## 📦 Yêu cầu hệ thống
- Ubuntu 20.04+
- Docker + Docker Compose
- Máy in USB (Canon / HP / Epson…)
- Mạng LAN nội bộ

---

## 📁 Cấu trúc project

```

print-stack/
├── app.py # Web upload & in
├── requirements.txt # Python deps
├── start.sh # Start CUPS + Web
├── Dockerfile
├── docker-compose.yml
└── uploads/ # File upload

````

---

## 🚀 Cài đặt & chạy

### 1️⃣ Clone project
```bash
git clone <repo-url>
cd print-stack
````

---

### 2️⃣ Build & chạy

```bash
docker compose up -d --build
```

---

### 3️⃣ Kiểm tra container

```bash
docker ps
```

---

## 🧾 Cấu hình máy in (chỉ 1 lần)

Mở trình duyệt:

```
http://IP_SERVER:631
```

- Administration → Add Printer
- Chọn **USB Printer**
- Chọn driver phù hợp
- In test → OK

📌 Cấu hình **được lưu trong container**, restart không mất

---

## 🌐 Web In & QR Code

### Link Web In

```
http://IP_SERVER:8080
```

👉 Tạo QR Code trỏ tới link này
📱 Quét QR → upload file → in

---

## 🧪 Debug nhanh

### Xem log

```bash
docker logs print-server
```

### Vào container

```bash
docker exec -it print-server bash
```

### Kiểm tra máy in

```bash
lpstat -p
lsusb
```

---

## 🔒 Gợi ý nâng cấp

- 🔐 Thêm mật khẩu / token QR
- 📄 Chọn số bản in / khổ giấy
- 🧾 Log người in & thời gian
- 📱 Giao diện mobile đẹp
- ⏱️ Giới hạn số trang / file size

---

## 📌 Ghi chú

- Hệ thống phù hợp cho:

  - Văn phòng
  - Xưởng sản xuất
  - Quán dịch vụ
  - Nội bộ công ty

- Không khuyến nghị dùng cho Internet công cộng

---

## 🏁 Kết luận

✔ Một stack – một lệnh chạy
✔ Điện thoại quét QR là in
✔ Chuẩn mô hình print service nội bộ

---

🔥 Built with:

- Docker
- CUPS
- Flask
- Python

```

---

👉 Nếu mày muốn, tao có thể:
- ✍️ Viết README **song ngữ Việt / Anh**
- 🔐 Bổ sung **Security section chi tiết**
- 🧩 Tách thành **monorepo chuyên nghiệp**
- 🏷️ Thêm badge (Docker, Python, Linux)

Chọn tiếp 👉 tao làm luôn 💪
```

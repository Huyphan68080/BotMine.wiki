## 2. TRANG 2: Kết nối & Cài đặt (Tên trang: Ket-noi-va-cai-dat)

> [!TIP]
> Tạo một trang Wiki mới trên GitHub với tên **Ket-noi-va-cai-dat**, sau đó dán nội dung dưới đây vào.

```markdown
# 🌐 Hướng Dẫn Cài Đặt & Kết Nối

<p align="center">
  <img src="https://img.shields.io/badge/Environment-Node.js_v18+-green?style=flat-square&logo=node.js" />
  <img src="https://img.shields.io/badge/Minecraft-All_Versions-blue?style=flat-square&logo=minecraft" />
</p>

---

## ┌────────────────────────────────────────┐
## │ 1. CÀI ĐẶT & KHỞI CHẠY HỆ THỐNG        │
## └────────────────────────────────────────┘

### 🚀 Bước 1: Cài đặt thư viện phụ thuộc
Mở terminal/dòng lệnh tại thư mục `backend/` và thực thi:
```bash
npm install
```

### ⚙️ Bước 2: Chạy Server Backend
```bash
node server.js
```
```diff
+ [Backend Server] Lắng nghe tại cổng 3000 (Socket.io)
+ [Viewer 3D Server] Stream tại cổng 3001 (Prismarine Viewer)
```

### 💻 Bước 3: Khởi chạy Client
Mở file `frontend/index.html` bằng bất kỳ trình duyệt web nào.

---

## ┌────────────────────────────────────────┐
## │ 2. THAM SỐ CẤU HÌNH KẾT NỐI BOT        │
## └────────────────────────────────────────┘

```diff
! Cần cấu hình đúng IP và Port để bot tìm thấy máy chủ Minecraft.
```

| Tham số | Chức năng | Định dạng mẫu |
| :--- | :--- | :--- |
| **IP Máy chủ** | Địa chỉ máy chủ Minecraft cần kết nối | `mc.server.com` hoặc `localhost` |
| **Cổng (Port)** | Cổng kết nối game TCP | `25565` hoặc `54321` |
| **Tên người dùng** | Tên nhân vật hiển thị trong game | `BotPlayer` (3-16 ký tự) |
| **Mật khẩu** | Mật khẩu dùng cho `/login` AuthMe | `your_password` |
| **Xác thực** | Loại tài khoản kết nối | `Offline` (Cracked) hoặc `Microsoft` |

---

<p align="center">
  <b>© 2026 Huy Phan. All rights reserved.</b><br>
  <sub>Sản phẩm được tối ưu hóa và phát triển bởi Huy Phan.</sub>
</p>

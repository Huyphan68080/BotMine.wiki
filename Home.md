# ❖ Cyberpunk BotMine Client - Hướng Dẫn Sử Dụng ❖

<p align="center">
  <img src="https://img.shields.io/badge/BotMine_Client-v2.1-purple?style=for-the-badge&logo=minecraft&logoColor=white" />
  <img src="https://img.shields.io/badge/Aesthetic-Cyberpunk_Neon-ff69b4?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Developer-Huy_Phan-blueviolet?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge" />
</p>

---

> [!NOTE]
> Tài liệu hướng dẫn sử dụng chính thức và đầy đủ nhất dành cho **BotMine Client** – Hệ thống quản lý Minecraft Bot thế hệ mới với giao diện web Cyberpunk (Onion / Salarixi theme), hỗ trợ luồng Camera 3D thời gian thực và tự động giải quyết Captcha/AuthMe thông minh.

---

## 📌 MỤC LỤC CHI TIẾT
1. [Sơ đồ hoạt động hệ thống](#-sơ-đồ-hệ-thống-architecture-)
2. [Cài đặt & Khởi chạy dự án](#-cài-đặt--khởi-chạy-dự-án)
3. [Cấu hình kết nối bot](#-cấu-hình-kết-nối-bot)
4. [Điều khiển & Phím tắt bàn phím](#-điều-khiển--phím-tắt-bàn-phím)
5. [Hệ thống Console Chat & Nhắn riêng](#-hệ-thống-console-chat--nhắn-riêng)
6. [Tính năng tự động & Bảo mật chống dụ dỗ](#-tính-năng-tự-động--bảo-mật-chống-dụ-dỗ)
7. [Quản lý Hòm đồ (Inventory)](#-quản-lý-hòm-đồ-inventory-management)

---

## ─── ❖ SƠ ĐỒ HỆ THỐNG (ARCHITECTURE) ───

Mô hình hoạt động đa tầng giúp đảm bảo độ trễ thấp nhất và hiển thị camera realtime mượt mà:

```mermaid
graph TD
    User([Người dùng / Web Browser]) <-->|Socket.io Realtime| BE[Node.js Backend Server]
    BE <-->|Mineflayer API| MC[Minecraft Server Game]
    BE -->|Prismarine-Viewer| VM[Viewer 3D Server :3001]
    VM <-->|IFrame Stream| User
```

---

## ─── ❖ CÀI ĐẶT & KHỞI CHẠY DỰ ÁN ───

### 1. Yêu Cầu Hệ Thống
*   Đã cài đặt **Node.js** (Phiên bản khuyến nghị: từ v18 trở lên).
*   Trình duyệt hỗ trợ WebGL (Chrome, Edge, Firefox, Brave).

### 2. Cài Đặt Thư Viện (Dependencies)
Mở terminal/dòng lệnh tại thư mục `backend/` và chạy lệnh sau:
```bash
cd backend
npm install
```

### 3. Khởi Động Server
Khởi chạy backend server điều khiển:
```bash
node server.js
```
*   **Backend Server Port**: `3000` (Socket.io)
*   **Camera 3D Stream Port**: `3001` (Prismarine Viewer)

### 4. Mở Giao Diện Web
Mở trực tiếp file `frontend/index.html` trong trình duyệt web của bạn để bắt đầu sử dụng.

---

## ─── ❖ CẤU HÌNH KẾT NỐI BOT ───

Khi mở Web Panel, bạn sẽ thấy khung **KẾT NỐI BOT** với các tham số:

| Tham số | Ý nghĩa | Lưu ý |
| :--- | :--- | :--- |
| **IP Máy chủ** | Địa chỉ IP của server Minecraft. | Ví dụ: `soravn.xyz` |
| **Cổng (Port)** | Cổng kết nối TCP của máy chủ. | Mặc định: `25565` |
| **Tên người dùng** | Tên nhân vật của bot trong game. | Độ dài từ 3-16 ký tự. |
| **Mật khẩu** | Mật khẩu dùng cho hệ thống AuthMe. | Để trống nếu server không yêu cầu. |
| **Cơ chế xác thực** | Chọn kiểu tài khoản kết nối. | `Offline` (Cracked) hoặc `Microsoft` (Premium). |
| **Tự động kết nối lại** | Tự động kết nối khi bị kick. | Sẽ đợi một khoảng cooldown để tránh bị chặn IP. |

---

## ─── ❖ ĐIỀU KHIỂN & PHÍM TẮT BÀN PHÍM ───

> [!IMPORTANT]
> Khi nhấn chuột vào một khu vực trống trên Web Control Panel (đảm bảo không focus vào ô nhập liệu), bạn có thể sử dụng các phím tắt sau:

> [!TIP]
> Các phím tắt sẽ tự động bị tạm ngắt kích hoạt khi bạn đang gõ trong các ô nhập như `Khung Chat` hoặc `Mật khẩu` để tránh xung đột phím.

### 🏃 Cụm Di Chuyển (Movement)
*   <kbd>W</kbd> : Đi thẳng (*Forward*)
*   <kbd>S</kbd> : Đi lùi (*Backward*)
*   <kbd>A</kbd> : Đi ngang sang trái (*Strafe Left*)
*   <kbd>D</kbd> : Đi ngang sang phải (*Strafe Right*)
*   <kbd>Space</kbd> (Dấu cách) : Nhảy lên (*Jump*)
*   <kbd>Shift</kbd> : Cúi người / Đi chậm (*Sneak*)
*   <kbd>Control</kbd> : Chạy nhanh (*Sprint*)

### 👁️ Cụm Xoay Góc Nhìn (Camera Rotation)
*   <kbd>▲</kbd> (Arrow Up) : Quay đầu nhìn lên trên
*   <kbd>▼</kbd> (Arrow Down) : Quay đầu nhìn xuống dưới
*   <kbd>◀</kbd> (Arrow Left) : Quay đầu nhìn sang trái
*   <kbd>▶</kbd> (Arrow Right) : Quay đầu nhìn sang phải

*Bạn cũng có thể nhấn giữ chuột trực tiếp vào cụm phím ảo ở góc phải giao diện để xoay nhìn và di chuyển.*

---

## ─── ❖ HỆ THỐNG CONSOLE CHAT & NHẮN RIÊNG ───

Bảng Console Chat được thiết kế với phong cách Cyberpunk để hiển thị nhật ký tin nhắn trực quan, hỗ trợ chia kênh và cảnh báo tin nhắn riêng.

### 1. Phân Loại Kênh Chat (Tabs)
*   🌐 **TẤT CẢ**: Hiển thị toàn bộ tin nhắn nhận được từ server.
*   💬 **KÊNH CHUNG**: Chỉ hiển thị các tin nhắn trò chuyện công khai của người chơi khác và của bot.
*   💗 **NHẮN RIÊNG**: Chỉ hiển thị các tin nhắn riêng (Whisper/PM/Direct Message).
*   ⚙️ **HỆ THỐNG**: Hiển thị các thông báo từ server, log đăng nhập, bossbar, và thông điệp hành động.

### 2. Định Dạng Tin Nhắn Riêng (Whisper)
*   **Thông báo nhấp nháy (Unread Badge)**: Nếu bạn đang ở các tab khác, nút tab **NHẮN RIÊNG** sẽ hiển thị một huy hiệu màu hồng chứa số lượng tin nhắn chưa đọc nhấp nháy liên tục để cảnh báo.
*   **Định dạng**: Tin nhắn riêng được vẽ với màu hồng neon nổi bật, bao quanh bởi viền hồng và ghi rõ nguồn gửi-nhận: `[Nhắn riêng: Huyphan -> Tôi] hello`.

### 3. Popup Bản Đồ Captcha (Map Captcha)
*   Khi server game gửi một gói dữ liệu bản đồ captcha hình ảnh, giao diện sẽ kích hoạt hiển thị lớp phủ popup chứa ảnh captcha trực tiếp trên màn hình chat để bạn dễ dàng nhìn thấy và tự nhập tay mã xác nhận giải captcha.

---

## ─── ❖ TÍNH NĂNG TỰ ĐỘNG & BẢO MẬT CHỐNG DỤ DỖ ───

### 1. Tự Động Giải Captcha & Đăng Nhập
*   **Tự động AuthMe**: Tự động đăng nhập/đăng ký bằng mật khẩu đã thiết lập sau 1.5 giây.
*   **Tự động giải Captcha chữ**: Backend sử dụng Regex phát hiện các mẫu captcha chat như `/captcha <code>`, `/verify <code>`, `/confirm <code>` và tự động phản hồi lại server sau 1 giây.

### 2. Bảo Mật Chống Dụ Dỗ (Spoofing Protection)
> [!CAUTION]
> Một số người chơi có thể gửi tin nhắn riêng hoặc chat công khai chứa các cú pháp dụ dỗ bot như `/login <mật khẩu>` hoặc yêu cầu giải mã xác thực để lấy cắp mật khẩu.

*   **Bộ lọc bảo mật**: Mọi tin nhắn sẽ đi qua bộ lọc `parsePublicChatMessage` và `parseWhisperMessage`. Nếu thông báo được xác định là xuất phát từ chat của một người chơi khác (hoặc tin nhắn riêng), hệ thống sẽ **bỏ qua ngay lập tức**, không thực hiện bất kỳ lệnh tự động gửi mật khẩu hay mã nào, đảm bảo bot không bao giờ bị lừa.

### 3. Các Chức Năng Sinh Tồn Tự Động
*   🍏 **Tự động ăn (Auto-Eat)**: Ăn thức ăn ở tay phải hoặc tay trái khi thanh thức ăn (hunger) giảm xuống dưới 15.
*   🛡️ **Tự động mặc giáp (Armor Manager)**: Tự chọn và trang bị những món đồ bảo vệ mạnh nhất trong kho đồ lên người.
*   ⚔️ **Killaura / PVP**: Tự động tấn công liên tục các quái vật hoặc người chơi đứng trong phạm vi 4 blocks xung quanh.
*   🗺️ **Tự tìm đường (Pathfinder)**: Kích hoạt thuật toán A* tìm đường thông minh né tránh chướng ngại vật khi gõ lệnh `/goto x y z`.
*   🚪 **Tự chuyển cụm (Lobby Auto-Jump)**: Tự động chọn cụm máy chủ `Survival Chill` khi bot vào sảnh chờ.

---

## ─── ❖ QUẢN LÝ HÒM ĐỒ (INVENTORY MANAGEMENT) ───

Giao diện quản lý kho đồ hiển thị trực quan toàn bộ các vật phẩm bot đang sở hữu theo dạng lưới chuẩn của game Minecraft.

### 1. Giao Diện Lưới Vật Phẩm
*   **Kho đồ chính (Main Inventory)**: Lưới 3x9 ở phía trên hiển thị các vật phẩm cất trong balo.
*   **Thanh công cụ nhanh (Hotbar)**: Lưới 1x9 ở phía dưới hiển thị các vật phẩm có thể trang bị nhanh lên tay.

### 2. Vứt Bỏ Vật Phẩm (Drop Items)
*   Để dọn dẹp kho đồ của bot từ xa, bạn chỉ cần **Nhấp chuột** vào slot vật phẩm bất kỳ trong lưới kho đồ trên Web Panel.
*   Một cửa sổ xác nhận nhỏ sẽ hiện ra. Nhấp **Xác nhận (Drop)**, giao diện sẽ yêu cầu bot ném vật phẩm đó ra ngoài thế giới thực trong game ngay lập tức.

---

<p align="center">
  <b>© 2026 Huy Phan. All rights reserved.</b><br>
  <sub>Sản phẩm được tối ưu hóa và phát triển bởi Huy Phan.</sub>
</p>

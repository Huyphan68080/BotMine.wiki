## 1. TRANG 1: Trang Chủ (Đặt tên trang là: Home)

> [!TIP]
> Nhấn nút **Copy** ở góc trên bên phải của khung mã nguồn bên dưới, sau đó dán vào trang **Home** của Wiki.

```markdown
# ❖ Cyberpunk BotMine Wiki ❖

<p align="center">
  <img src="https://img.shields.io/badge/BotMine_Client-v2.1-purple?style=for-the-badge&logo=minecraft&logoColor=white" />
  <img src="https://img.shields.io/badge/Aesthetic-Cyberpunk_Neon-ff69b4?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Developer-Huy_Phan-blueviolet?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge" />
</p>

---

> [!NOTE]
> Chào mừng bạn đến với trang tài liệu chính thức của **BotMine Client** – Hệ thống quản lý Minecraft Bot thế hệ mới với giao diện web Cyberpunk (Onion / Salarixi theme) cực kỳ cao cấp.

### ─── ❖ CÁC TRANG TÀI LIỆU HƯỚNG DẪN ❖ ───

*   📖 **[[Hướng dẫn sử dụng chi tiết|Huong-dan-chi-tiet]]**
*   💻 **[Trang chủ Repository](https://github.com/Huyphan68080/BotMine)**

---

<p align="center">
  <b>© 2026 Huy Phan. All rights reserved.</b><br>
  <sub>Sản phẩm được tối ưu hóa và phát triển bởi Huy Phan.</sub>
</p>
```

---

## 2. TRANG 2: Trang Chi Tiết (Đặt tên trang là: Huong-dan-chi-tiet)

> [!TIP]
> Tạo một trang mới trên Wiki, đặt tiêu đề trang là **Huong-dan-chi-tiet**, copy nội dung khung bên dưới dán vào và nhấn **Save Page**.

```markdown
# ❖ Hướng Dẫn Sử Dụng Chi Tiết ❖

<p align="center">
  <img src="https://img.shields.io/badge/Documentation-Detailed_Guide-blueviolet?style=flat-square&logo=gitbook&logoColor=white" />
  <img src="https://img.shields.io/badge/Minecraft_Version-Auto_Detect-orange?style=flat-square" />
  <img src="https://img.shields.io/badge/Security-Hardened-red?style=flat-square&logo=snyk&logoColor=white" />
</p>

Trang này cung cấp thông tin chi tiết về sơ đồ hệ thống, phím tắt điều khiển, và các cơ chế bảo mật tự động của **BotMine Client**.

---

## ─── ❖ SƠ ĐỒ HỆ THỐNG (ARCHITECTURE) ❖ ───

> [!NOTE]
> Dưới đây là mô hình hoạt động đa tầng của dự án, đảm bảo độ trễ thấp và giao diện hiển thị realtime mượt mà:

```mermaid
graph TD
    User([Người dùng / Web Browser]) <-->|Socket.io Realtime| BE[Node.js Backend Server]
    BE <-->|Mineflayer API| MC[Minecraft Server Game]
    BE -->|Prismarine-Viewer| VM[Viewer 3D Server :3001]
    VM <-->|IFrame Stream| User
```

---

## ─── ❖ PHÍM TẮT ĐIỀU KHIỂN (KEYBOARD SHORTCUTS) ❖ ───

> [!IMPORTANT]
> Khi nhấn chuột vào một khu vực trống trên Web Control Panel (đảm bảo không focus vào ô nhập liệu), bạn có thể sử dụng các phím tắt sau:

> [!TIP]
> Các phím tắt sẽ tự động bị tạm ngắt kích hoạt khi bạn đang gõ trong các ô nhập như `Khung Chat` hoặc `Mật khẩu` để tránh xung đột phím.

### 🏃 Cụm Di chuyển (Movement)
*   <kbd>W</kbd> : Đi thẳng (*Forward*)
*   <kbd>S</kbd> : Đi lùi (*Backward*)
*   <kbd>A</kbd> : Đi ngang sang trái (*Strafe Left*)
*   <kbd>D</kbd> : Đi ngang sang phải (*Strafe Right*)
*   <kbd>Space</kbd> (Dấu cách) : Nhảy lên (*Jump*)
*   <kbd>Shift</kbd> : Cúi người / Đi chậm (*Sneak*)
*   <kbd>Control</kbd> : Chạy nhanh (*Sprint*)

### 👁️ Cụm Xoay Góc Nhìn (Camera Look)
*   <kbd>▲</kbd> (Arrow Up) : Quay đầu lên trên
*   <kbd>▼</kbd> (Arrow Down) : Quay đầu xuống dưới
*   <kbd>◀</kbd> (Arrow Left) : Quay đầu sang trái
*   <kbd>▶</kbd> (Arrow Right) : Quay đầu sang phải

---

## ─── ❖ HƯỚNG DẪN BẢO MẬT & AUTO-SOLVE ❖ ───

> [!WARNING]
> Mặc dù hệ thống được trang bị tính năng **Tự Động Đăng Nhập** và **Tự Động Giải Captcha**, bạn cần lưu ý:

1.  🛡️ **Chống dụ dỗ (Spoofing Protection):**
    *   Hệ thống sẽ quét cấu trúc tin nhắn bằng các bộ lọc regex nâng cao. Nếu một người chơi khác gửi tin nhắn riêng (Whisper) hoặc chat công khai chứa các cú pháp dạng `/login <mã>` hoặc yêu cầu giải mã xác thực, hệ thống sẽ **bỏ qua ngay lập tức** để tránh việc bị lừa tiết lộ thông tin mật.
2.  **Captcha bằng Hình ảnh Bản đồ (Map Captcha):**
    *   Khi bot nhận được bản đồ chứa ảnh captcha từ server Minecraft, một lớp phủ popup ảnh sẽ tự động hiện lên trên giao diện web. Hãy quan sát ảnh đó và nhập mã vào khung chat bên dưới để giải quyết thủ công nếu regex không nhận dạng được.
3.  **Lobby Auto-Jump:**
    *   Hệ thống sẽ tự động quét menu "Chọn máy chủ" khi bot vào sảnh chờ (Lobby) và click vào Survival Chill để đưa bot vào máy chủ chính mà không cần bạn can tiệp thủ công.

---

<p align="center">
  <b>© 2026 Huy Phan. All rights reserved.</b><br>
  <sub>Sản phẩm được tối ưu hóa và phát triển bởi Huy Phan.</sub>
</p>
```

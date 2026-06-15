# ❖ Tài Liệu Hướng Dẫn GitHub Wiki Hoàn Chỉnh (6 Trang) ❖

Dưới đây là tài liệu Wiki đầy đủ của dự án **BotMine Client**, được chia thành 6 trang chuyên biệt. Bạn chỉ cần copy nội dung trong từng khung mã nguồn dán vào trang tương ứng trên GitHub Wiki.

---

## ─── ❖ DANH SÁCH CÁC TRANG WIKI ❖ ───

1. **[[Trang 1: Home (Trang Chủ)|Home]]**
2. **[[Trang 2: Kết nối & Cài đặt|Ket-noi-va-cai-dat]]**
3. **[[Trang 3: Điều khiển & Phím tắt|Dieu-khien-va-phim-tat]]**
4. **[[Trang 4: Console Chat & Nhắn riêng|Console-chat-va-nhan-rieng]]**
5. **[[Trang 5: Tính năng tự động & Bảo mật|Tu-dong-va-bao-mat]]**
6. **[[Trang 6: Quản lý Hòm đồ|Quan-ly-hom-do]]**

---

### 1. TRANG 1: Trang Chủ (Tên trang: Home)
```markdown
# ❖ Cyberpunk BotMine Wiki ❖

<p align="center">
  <img src="https://img.shields.io/badge/BotMine_Client-v2.1-purple?style=for-the-badge&logo=minecraft&logoColor=white" />
  <img src="https://img.shields.io/badge/Aesthetic-Cyberpunk_Neon-ff69b4?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Developer-Huy_Phan-blueviolet?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge" />
</p>

---

Chào mừng bạn đến với Wiki chính thức của **BotMine Client** – Hệ thống quản lý Minecraft Bot thế hệ mới. Dự án sở hữu giao diện web Cyberpunk (Onion / Salarixi theme) cực kỳ cao cấp, hỗ trợ luồng Camera 3D thời gian thực và tự động giải quyết Captcha/AuthMe thông minh.

## 📖 DANH MỤC TÀI LIỆU HƯỚNG DẪN

> [!NOTE]
> Vui lòng bấm vào các liên kết bên dưới để xem chi tiết từng chủ đề hướng dẫn:

*   🌐 **[[Trang 2: Kết nối & Cài đặt|Ket-noi-va-cai-dat]]** - Hướng dẫn chạy backend, kết nối bot vào server (Offline/Microsoft).
*   🎮 **[[Trang 3: Điều khiển & Phím tắt|Dieu-khien-va-phim-tat]]** - Danh sách phím tắt WASD, cụm xoay góc nhìn, nhảy, cúi, chạy nhanh.
*   💬 **[[Trang 4: Console Chat & Nhắn riêng|Console-chat-va-nhan-rieng]]** - Hệ thống lọc 4 tab chat, cơ chế nhận dạng whisper và popup captcha.
*   🤖 **[[Trang 5: Tính năng tự động & Bảo mật|Tu-dong-va-bao-mat]]** - Auto AuthMe, Auto Captcha, Auto Eat, Armor Manager, PVP & Killaura.
*   🎒 **[[Trang 6: Quản lý Hòm đồ|Quan-ly-hom-do]]** - Cách tương tác với giao diện túi đồ (Inventory) và vứt bỏ vật phẩm.

---

<p align="center">
  <b>© 2026 Huy Phan. All rights reserved.</b><br>
  <sub>Sản phẩm được tối ưu hóa và phát triển bởi Huy Phan.</sub>
</p>
```

---

### 2. TRANG 2: Kết nối & Cài đặt (Tên trang: Ket-noi-va-cai-dat)
```markdown
# 🌐 Kết Nối & Cài Đặt Dự Án

Trang này hướng dẫn bạn cách cài đặt các thư viện phụ thuộc, khởi chạy máy chủ backend và kết nối bot vào các server Minecraft.

---

## 1. Yêu Cầu Hệ Thống
*   **Node.js**: Phiên bản khuyến nghị từ v18 trở lên.
*   **Minecraft Server**: Hỗ trợ hầu hết các phiên bản (tự động nhận diện giao thức).
*   **Trình duyệt**: Hỗ trợ WebGL để hiển thị Camera 3D.

## 2. Khởi Chạy Hệ Thống

### Bước 1: Cài đặt Dependencies
Mở terminal/dòng lệnh tại thư mục `backend/` và chạy:
```bash
cd backend
npm install
```

### Bước 2: Chạy Server
Khởi chạy backend server điều khiển:
```bash
node server.js
```
*   **Cổng Backend (Websocket)**: `3000`
*   **Cổng Camera 3D Stream**: `3001`

### Bước 3: Truy cập giao diện
Mở trực tiếp file `frontend/index.html` bằng trình duyệt web.

---

## 3. Cấu Hình Kết Nối Trên Giao Diện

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

<p align="center">
  <b>© 2026 Huy Phan. All rights reserved.</b><br>
  <sub>Sản phẩm được tối ưu hóa và phát triển bởi Huy Phan.</sub>
</p>
```

---

### 3. TRANG 3: Điều khiển & Phím tắt (Tên trang: Dieu-khien-va-phim-tat)
```markdown
# 🎮 Điều Khiển & Phím Tắt Bàn Phím

Hệ thống cho phép bạn điều khiển bot di chuyển và xoay góc nhìn camera thời gian thực thông qua các phím bấm ảo trên màn hình hoặc phím tắt bàn phím.

---

## 1. Kích Hoạt Phím Tắt
Để sử dụng các phím tắt bàn phím, bạn chỉ cần **nhấp chuột vào bất kỳ vùng trống nào trên giao diện web** (đảm bảo con trỏ không nhấp nháy trong ô gõ chat hay ô mật khẩu).

> [!TIP]
> Hệ thống sẽ tự động vô hiệu hóa phím tắt khi bạn focus vào ô Chat Input để tránh việc di chuyển nhân vật khi đang gõ chữ.

---

## 2. Danh Sách Phím Tắt

### 🏃 Cụm Di Chuyển (Movement)
*   <kbd>W</kbd> : Đi thẳng (*Forward*)
*   <kbd>S</kbd> : Đi lùi (*Backward*)
*   <kbd>A</kbd> : Đi ngang sang trái (*Strafe Left*)
*   <kbd>D</kbd> : Đi ngang sang phải (*Strafe Right*)
*   <kbd>Space</kbd> (Dấu cách) : Nhảy lên (*Jump*)
*   <kbd>Shift</kbd> : Cúi người / Đi chậm (*Sneak*)
*   <kbd>Control</kbd> : Chạy nhanh (*Sprint*)

### 👁️ Cụm Xoay Nhìn (Camera Rotation)
*   <kbd>▲</kbd> (Arrow Up) : Quay đầu nhìn lên trên
*   <kbd>▼</kbd> (Arrow Down) : Quay đầu nhìn xuống dưới
*   <kbd>◀</kbd> (Arrow Left) : Quay đầu nhìn sang trái
*   <kbd>▶</kbd> (Arrow Right) : Quay đầu nhìn sang phải

---

## 3. Bảng Điều Khiển Trên Giao Diện (On-Screen D-Pads)
Nếu không dùng bàn phím, bạn có thể nhấn giữ chuột trực tiếp vào cụm phím ảo ở góc phải giao diện:
*   **Cụm bên trái**: Di chuyển WASD ảo.
*   **Cụm bên phải**: Phím điều hướng góc nhìn ảo (▲, ▼, ◀, ▶) hỗ trợ nhấn giữ để quay liên tục.
*   **Cụm hành động nhanh**: Nhảy (Spc), Cúi (Shf), Chạy (Ctrl) và phím **DỪNG** để phanh khẩn cấp mọi di chuyển/xoay góc nhìn.

---

<p align="center">
  <b>© 2026 Huy Phan. All rights reserved.</b><br>
  <sub>Sản phẩm được tối ưu hóa và phát triển bởi Huy Phan.</sub>
</p>
```

---

### 4. TRANG 4: Console Chat & Nhắn riêng (Tên trang: Console-chat-va-nhan-rieng)
```markdown
# 💬 Hệ Thống Console Chat & Nhắn Riêng

Bảng Console Chat được thiết kế với phong cách Cyberpunk để hiển thị nhật ký tin nhắn trực quan, hỗ trợ chia kênh và cảnh báo tin nhắn riêng.

---

## 1. Phân Loại 4 Kênh Chat (Tabs)

Bạn có thể nhấp chuột vào các nút tab ở phía trên cùng của ô chat để lọc nội dung hiển thị:

*   🌐 **TẤT CẢ**: Hiển thị toàn bộ tin nhắn nhận được từ server (bao gồm chat công khai, nhắn riêng và hệ thống).
*   💬 **KÊNH CHUNG**: Chỉ hiển thị các tin nhắn trò chuyện công khai của người chơi khác và của bot.
*   💗 **NHẮN RIÊNG**: Chỉ hiển thị các tin nhắn riêng (Whisper/PM/Direct Message) giữa bot và người chơi khác.
*   ⚙️ **HỆ THỐNG**: Hiển thị các thông báo từ server, log đăng nhập, bossbar, và thông điệp hành động.

---

## 2. Nhận Diện & Định Dạng Tin Nhắn Riêng (Whisper)

> [!NOTE]
> Khi có một tin nhắn riêng gửi tới bot (ví dụ: `Huyphan whispers to you: hello` hoặc `[Huyphan -> Tôi] hello`):

1.  **Thông báo nhấp nháy (Unread Badge)**: Nếu bạn đang ở các tab khác (Kênh chung, Hệ thống), nút tab **NHẮN RIÊNG** sẽ hiển thị một huy hiệu màu hồng chứa số lượng tin nhắn chưa đọc nhấp nháy liên tục để cảnh báo. Huy hiệu này sẽ tự biến mất khi bạn click vào tab Nhắn riêng.
2.  **Định dạng cao cấp**: Tin nhắn riêng được vẽ với màu hồng neon nổi bật, bao quanh bởi viền hồng và ghi rõ nguồn gửi-nhận: `[Nhắn riêng: Huyphan -> Tôi] hello`.

---

## 3. Popup Bản Đồ Captcha (Map Captcha)
*   Khi server game gửi một gói dữ liệu bản đồ captcha hình ảnh, giao diện sẽ kích hoạt hiển thị lớp phủ popup chứa ảnh captcha trực tiếp trên màn hình chat.
*   Hệ thống sẽ in một log thông báo màu tím trong tab Hệ thống yêu cầu bạn đọc mã và gửi phản hồi. Bạn có thể nhấn nút **Đóng (X)** trên popup để ẩn ảnh bản đồ đi sau khi đã giải xong.

---

<p align="center">
  <b>© 2026 Huy Phan. All rights reserved.</b><br>
  <sub>Sản phẩm được tối ưu hóa và phát triển bởi Huy Phan.</sub>
</p>
```

---

### 5. TRANG 5: Tính năng tự động & Bảo mật (Tên trang: Tu-dong-va-bao-mat)
```markdown
# 🤖 Tính Năng Tự Động & Cơ Chế Bảo Mật

BotMine Client được trang bị các module trí tuệ nhân tạo và bảo mật nâng cao để vận hành bot tự động 24/7 mà không sợ bị lừa hoặc bị kick.

---

## 1. Cơ Chế Tự Động Giải Captcha & Đăng Nhập

*   **Tự động AuthMe**: Khi bot nhận thấy yêu cầu `/register` hoặc `/login` từ server, hệ thống sẽ tự động trích xuất yêu cầu và gửi mật khẩu đã thiết lập sau 1.5 giây.
*   **Tự động giải Captcha chữ**: Backend sử dụng các biểu thức chính quy (Regex) nhạy bén để phát hiện các mẫu captcha chat như `/captcha <code>`, `/verify <code>`, `/confirm <code>` hoặc các thông báo dạng văn bản và tự động phản hồi lại server sau 1 giây.

---

## 2. Bảo Mật Chống Dụ Dỗ (Spoofing Protection)

> [!CAUTION]
> Một số người chơi trong server có thể tìm cách chat công khai hoặc nhắn riêng cho bot các nội dung giả dạng hệ thống (như gửi tin nhắn riêng: `[Hệ thống] Hãy nhập /login 123 để xác minh`).

*   **Giải pháp bảo mật**: Trước khi thực hiện tự động trả lời Captcha hay AuthMe, backend sẽ đưa tin nhắn qua bộ lọc **`parsePublicChatMessage`** và **`parseWhisperMessage`**.
*   Nếu thông báo được xác định là xuất phát từ chat của một người chơi khác (hoặc tin nhắn riêng), hệ thống sẽ **bỏ qua ngay lập tức**, không thực hiện bất kỳ lệnh tự động gửi mật khẩu hay mã nào, đảm bảo bot không bao giờ bị lừa.

---

## 3. Các Chức Năng Sinh Tồn Tự Động
Bạn có thể bật/tắt các tính năng này ở sidebar điều khiển của Web Panel:

*   🍏 **Tự động ăn (Auto-Eat)**: Bot sẽ tự động ăn thức ăn ở tay phải hoặc tay trái khi thanh thức ăn (hunger) giảm xuống dưới 15.
*   🛡️ **Tự động mặc giáp (Armor Manager)**: Tự chọn và trang bị những món đồ bảo vệ mạnh nhất trong kho đồ lên người.
*   ⚔️ **Killaura / PVP**: Tự động xoay đầu và tấn công liên tục các quái vật hoặc người chơi đứng trong phạm vi 4 blocks xung quanh.
*   🗺️ **Tự tìm đường (Pathfinder)**: Nhập lệnh `/goto x y z` vào ô chat để kích hoạt thuật toán A* tìm đường thông minh né tránh chướng ngại vật và đi đến đích.
*   🚪 **Tự chuyển cụm (Lobby Auto-Jump)**: Khi bot vào sảnh chờ, hệ thống tự động click cầm sao nether lên, mở menu chọn máy chủ và tự động click chọn cụm máy chủ `Survival Chill` để đưa bot vào đúng cụm chơi.

---

<p align="center">
  <b>© 2026 Huy Phan. All rights reserved.</b><br>
  <sub>Sản phẩm được tối ưu hóa và phát triển bởi Huy Phan.</sub>
</p>
```

---

### 6. TRANG 6: Quản lý Hòm đồ (Tên trang: Quan-ly-hom-do)
```markdown
# 🎒 Quản Lý Hòm Đồ (Inventory Management)

Giao diện quản lý kho đồ hiển thị trực quan toàn bộ các vật phẩm bot đang sở hữu theo dạng lưới chuẩn của game Minecraft.

---

## 1. Giao Diện Lưới Vật Phẩm
Màn hình kho đồ được chia làm 2 cụm lưới chính:
*   **Kho đồ chính (Main Inventory)**: Lưới 3x9 ở phía trên hiển thị các vật phẩm cất trong balo.
*   **Thanh công cụ nhanh (Hotbar)**: Lưới 1x9 ở phía dưới hiển thị các vật phẩm có thể trang bị nhanh lên tay.

Mỗi vật phẩm được hiển thị kèm theo:
*   Tên vật phẩm chuẩn (ví dụ: `Diamond Sword`, `Iron Ore`).
*   Số lượng chồng vật phẩm (stack count) màu trắng ở góc dưới bên phải slot.

---

## 2. Vứt Bỏ Vật Phẩm (Drop Items)

> [!IMPORTANT]
> Để dọn dẹp kho đồ của bot từ xa:

1.  **Nhấp chuột** vào slot vật phẩm bất kỳ trong lưới kho đồ trên Web Panel.
2.  Một cửa sổ xác nhận nhỏ sẽ hiện ra hỏi bạn có muốn vứt vật phẩm này không.
3.  Nhấp **Xác nhận (Drop)**, giao diện sẽ gửi lệnh qua socket yêu cầu bot ném vật phẩm đó ra ngoài thế giới thực trong game ngay lập tức. Lưới kho đồ sẽ tự động tải lại trạng thái mới.

---

<p align="center">
  <b>© 2026 Huy Phan. All rights reserved.</b><br>
  <sub>Sản phẩm được tối ưu hóa và phát triển bởi Huy Phan.</sub>
</p>
```

# ❖ TÀI LIỆU WIKI BOTMINE CLIENT HOÀN CHỈNH (GUI ĐẸP) ❖

Dưới đây là nội dung tài liệu Wiki đã được tối ưu hóa giao diện đồ họa (GUI) với các huy hiệu màu sắc, khối thông báo nổi bật và phân loại khối văn bản có màu (sử dụng cú pháp `diff` để hiển thị màu Xanh/Đỏ/Tím trên GitHub).

---

## 1. TRANG 1: Trang Chủ (Tên trang: Home)

> [!TIP]
> Copy toàn bộ nội dung trong khung bên dưới và dán vào trang **Home** trên GitHub Wiki.

```markdown
# ❖ Cyberpunk BotMine Wiki ❖

<p align="center">
  <img src="https://img.shields.io/badge/Client_Version-v2.1-blueviolet?style=for-the-badge&logo=github" />
  <img src="https://img.shields.io/badge/Aesthetic-Neon_Cyberpunk-ff69b4?style=for-the-badge&logo=css3" />
  <img src="https://img.shields.io/badge/Developer-Huy_Phan-00ffff?style=for-the-badge&logo=node.js" />
  <img src="https://img.shields.io/badge/Security-Protected-brightgreen?style=for-the-badge&logo=snyk" />
</p>

---

```diff
+ [HỆ THỐNG] Khởi tạo thành công tài liệu hướng dẫn BotMine Client.
+ [PHIÊN BẢN] v2.1 (Tối ưu hóa luồng di chuyển, xoay màn hình và lọc chat).
```

Chào mừng bạn đến với Wiki chính thức của **BotMine Client** – Trình quản lý Minecraft Bot đa nhiệm từ xa qua giao diện Web cao cấp.

## 📖 HỆ THỐNG MENU TÀI LIỆU

> [!NOTE]
> Nhấp vào các liên kết bên dưới để truy cập tài liệu chi tiết:

*   🌐 **[[Trang 2: Kết nối & Cài đặt|Ket-noi-va-cai-dat]]** - Cài đặt Node.js và kết nối Bot.
*   🎮 **[[Trang 3: Điều khiển & Phím tắt|Dieu-khien-va-phim-tat]]** - Cụm di chuyển WASD và Look D-Pad ảo.
*   💬 **[[Trang 4: Console Chat & Nhắn riêng|Console-chat-va-nhan-rieng]]** - Hệ thống lọc 4 tab chat & giải captcha.
*   🤖 **[[Trang 5: Tính năng tự động & Bảo mật|Tu-dong-va-bao-mat]]** - Auto AuthMe, Anti-Spoofing & Auto Eat.
*   🎒 **[[Trang 6: Quản lý Hòm đồ|Quan-ly-hom-do]]** - Xem lưới balo và vứt vật phẩm nhanh.

---

<p align="center">
  <b>© 2026 Huy Phan. All rights reserved.</b><br>
  <sub>Sản phẩm được tối ưu hóa và phát triển bởi Huy Phan.</sub>
</p>
```

---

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
```

---

## 3. TRANG 3: Điều khiển & Phím tắt (Tên trang: Dieu-khien-va-phim-tat)

```markdown
# 🎮 Điều Khiển Bot & Phím Tắt Bàn Phím

<p align="center">
  <img src="https://img.shields.io/badge/Keyboard-Enabled-brightgreen?style=flat-square" />
  <img src="https://img.shields.io/badge/D--Pad-Virtual-orange?style=flat-square" />
</p>

---

> [!IMPORTANT]
> Nhấn chuột vào vùng trống bất kỳ trên Web Control Panel để bắt đầu sử dụng phím tắt bàn phím. Hệ thống sẽ tự động ngắt phím tắt khi bạn đang focus vào ô gõ chat.

## ┌────────────────────────────────────────┐
## │ 1. PHÍM TẮT DI CHUYỂN (WASD PAD)       │
## └────────────────────────────────────────┘

*   <kbd>W</kbd> : Đi thẳng (*Move Forward*)
*   <kbd>S</kbd> : Đi lùi (*Move Backward*)
*   <kbd>A</kbd> : Đi ngang trái (*Strafe Left*)
*   <kbd>D</kbd> : Đi ngang phải (*Strafe Right*)
*   <kbd>Space</kbd> : Nhảy lên (*Jump*)
*   <kbd>Shift</kbd> : Đi chậm/Cúi người (*Sneak*)
*   <kbd>Control</kbd> : Chạy nhanh (*Sprint*)

---

## ┌────────────────────────────────────────┐
## │ 2. PHÍM TẮT XOAY NHÌN (LOOK PAD)       │
## └────────────────────────────────────────┘

*   <kbd>▲</kbd> (Arrow Up) : Quay đầu nhìn lên
*   <kbd>▼</kbd> (Arrow Down) : Quay đầu nhìn xuống
*   <kbd>◀</kbd> (Arrow Left) : Quay đầu nhìn sang trái
*   <kbd>▶</kbd> (Arrow Right) : Quay đầu nhìn sang phải

---

## ┌────────────────────────────────────────┐
## │ 3. BẢNG PHÍM ẢO TRÊN GIAO DIỆN (GUI)   │
## └────────────────────────────────────────┘

```diff
+ [WASD D-Pad] Hỗ trợ điều khiển di chuyển trực quan bằng chuột.
+ [Look D-Pad] Nút mũi tên hỗ trợ nhấn giữ để xoay đầu camera mượt mà.
- [Nút DỪNG] Click để dừng ngay mọi hoạt động di chuyển và xoay của bot.
```

---

<p align="center">
  <b>© 2026 Huy Phan. All rights reserved.</b><br>
  <sub>Sản phẩm được tối ưu hóa và phát triển bởi Huy Phan.</sub>
</p>
```

---

## 4. TRANG 4: Console Chat & Nhắn riêng (Tên trang: Console-chat-va-nhan-rieng)

```markdown
# 💬 Console Chat & Nhắn Riêng (Whisper)

<p align="center">
  <img src="https://img.shields.io/badge/Chat_Tabs-4_Channels-pink?style=flat-square" />
  <img src="https://img.shields.io/badge/Whisper-Highlighted-ff69b4?style=flat-square" />
  <img src="https://img.shields.io/badge/Map_Captcha-Visual-blueviolet?style=flat-square" />
</p>

---

## ┌────────────────────────────────────────┐
## │ 1. PHÂN LOẠI TAB CHAT CYBERPUNK        │
## └────────────────────────────────────────┘

Bảng chat được thiết kế hiện đại hỗ trợ lọc nhanh 4 kênh thông tin:

*   🌐 **TẤT CẢ**: Hiện tất cả nhật ký từ server game.
*   💬 **KÊNH CHUNG**: Chỉ hiện tin nhắn trò chuyện công khai.
*   💗 **NHẮN RIÊNG**: Chỉ hiện tin nhắn thì thầm/riêng tư giữa bot và người chơi khác.
*   ⚙️ **HỆ THỐNG**: Hiện thông báo máy chủ, bossbar, và log hệ thống.

---

## ┌────────────────────────────────────────┐
## │ 2. CƠ CHẾ TIN NHẮN RIÊNG (WHISPER)      │
## └────────────────────────────────────────┘

```diff
+ [Badge Thông Báo] Hiện số tin nhắn chưa đọc màu hồng nhấp nháy trên tab NHẮN RIÊNG khi có tin nhắn mới.
+ [Whisper Highlight] Tin nhắn riêng được tô màu hồng Salarixi neon kèm khung nổi bật:
+ "[Nhắn riêng: Huyphan -> Tôi] hello bot"
```

---

## ┌────────────────────────────────────────┐
## │ 3. POPUP MAP CAPTCHA HÌNH ẢNH          │
## └────────────────────────────────────────┘

```diff
+ [Phát Hiện Captcha] Khi bot nhận bản đồ chứa mã xác thực, một cửa sổ ảnh sẽ popup ở góc chat.
! Người dùng có thể nhìn ảnh này để tự gõ mã xác nhận vào ô chat nhanh chóng.
```

---

<p align="center">
  <b>© 2026 Huy Phan. All rights reserved.</b><br>
  <sub>Sản phẩm được tối ưu hóa và phát triển bởi Huy Phan.</sub>
</p>
```

---

## 5. TRANG 5: Tính năng tự động & Bảo mật (Tên trang: Tu-dong-va-bao-mat)

```markdown
# 🤖 Tính Năng Tự Động & Bảo Mật

<p align="center">
  <img src="https://img.shields.io/badge/Anti--Spoofing-Hardened-red?style=flat-square" />
  <img src="https://img.shields.io/badge/Auto--Auth-Secured-brightgreen?style=flat-square" />
  <img src="https://img.shields.io/badge/Auto--Survival-Enabled-orange?style=flat-square" />
</p>

---

## ┌────────────────────────────────────────┐
## │ 1. BẢO MẬT CHỐNG GIẢ MẠO (ANTI-SPOOF)   │
## └────────────────────────────────────────┘

```diff
- [CẢNH BÁO NGUY HIỂM] Người chơi khác có thể cố tình nhắn riêng hoặc chat công khai chứa cú pháp như "/login <mã>" hoặc giả dạng hệ thống yêu cầu giải mã xác minh để chiếm đoạt tài khoản của bot.
+ [Giải Pháp Bảo Mật] Mọi tin nhắn thô sẽ đi qua bộ lọc parsePublicChatMessage và parseWhisperMessage. 
+ Nếu phát hiện tin nhắn xuất phát từ người chơi (kể cả nhắn riêng), hệ thống sẽ BỎ QUA NGAY LẬP TỨC, không thực hiện các lệnh tự động gửi mật khẩu/captcha, bảo vệ bot tuyệt đối.
```

---

## ┌────────────────────────────────────────┐
## │ 2. CÁC TÍNH NĂNG SINH TỒN TỰ ĐỘNG      │
## └────────────────────────────────────────┘

Các module thông minh tích hợp trên sidebar có thể bật tắt nhanh:

*   🍏 **Tự động ăn (Auto-Eat)**: Ăn từ tay trái/phải khi thức đói < 15.
*   🛡️ **Trang bị giáp (Armor Manager)**: Tự tìm và mặc giáp mạnh nhất có trong rương đồ.
*   ⚔️ **PVP / Killaura**: Tấn công mọi thực thể/người chơi đứng gần trong bán kính 4 blocks.
*   🗺️ **Tìm đường (Pathfinder)**: Sử dụng lệnh `/goto x y z` trong chat để bot tự tìm đường A* thông minh, né hố sâu và chướng ngại vật.
*   🚪 **Chuyển cụm (Lobby Jump)**: Nhận biết sảnh chờ để tự động click cầm sao nether, chọn cụm máy chủ `Survival Chill` để chuyển cụm tự động.

---

<p align="center">
  <b>© 2026 Huy Phan. All rights reserved.</b><br>
  <sub>Sản phẩm được tối ưu hóa và phát triển bởi Huy Phan.</sub>
</p>
```

---

## 6. TRANG 6: Quản lý Hòm đồ (Tên trang: Quan-ly-hom-do)

```markdown
# 🎒 Quản Lý Hòm Đồ (Inventory)

<p align="center">
  <img src="https://img.shields.io/badge/Grid-Interactive-blueviolet?style=flat-square" />
  <img src="https://img.shields.io/badge/Drop-Confirmed-red?style=flat-square" />
</p>

---

## ┌────────────────────────────────────────┐
## │ 1. GIAO DIỆN LƯỚI BALO VÀ HOTBAR       │
## └────────────────────────────────────────┘

Giao diện hiển thị trực quan toàn bộ vật phẩm bot đang sở hữu theo dạng lưới:
*   **Main Inventory (Lưới 3x9)**: Hiển thị các vật phẩm cất trong balo.
*   **Hotbar (Lưới 1x9)**: Hiển thị các vật phẩm ở thanh công cụ cầm tay nhanh.

*Mỗi ô vật phẩm hiển thị tên chuẩn và số lượng vật phẩm (stack count).*

---

## ┌────────────────────────────────────────┐
## │ 2. CƠ CHẾ VỨT VẬT PHẨM (DROP ITEMS)    │
## └────────────────────────────────────────┘

```diff
+ [Xác Nhận Vứt Đồ] Để tránh click nhầm làm mất vật phẩm quan trọng:
+ 1. Bạn click chuột vào vật phẩm muốn vứt trên giao diện lưới Web.
+ 2. Một bảng cảnh báo (Confirm Modal) sẽ hiện ra hỏi bạn có chắc chắn vứt không.
- 3. Nhấp "Xác nhận (Drop)", bot sẽ thực hiện ném vật phẩm đó ra đất trong game.
```

---

<p align="center">
  <b>© 2026 Huy Phan. All rights reserved.</b><br>
  <sub>Sản phẩm được tối ưu hóa và phát triển bởi Huy Phan.</sub>
</p>
```

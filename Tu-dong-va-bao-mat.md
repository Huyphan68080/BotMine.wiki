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

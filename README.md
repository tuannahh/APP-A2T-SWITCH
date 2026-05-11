<p align="center">
  <img src="https://img.shields.io/badge/platform-Nintendo%20Switch-e60012?style=for-the-badge&logo=nintendo-switch&logoColor=white" alt="Platform">
  <img src="https://img.shields.io/badge/language-C%2B%2B%20%7C%20PHP%20%7C%20Python-333?style=for-the-badge" alt="Language">
  <img src="https://img.shields.io/badge/license-MIT-green?style=for-the-badge" alt="License">
</p>

<h1 align="center">A2T GAMES</h1>
<p align="center"><strong>Giải pháp Host Game Switch toàn diện — Tải, Cài, Chơi</strong></p>

<p align="center">
  <sub>Một hệ sinh thái game cho Nintendo Switch: từ máy chủ PHP đến ứng dụng NSP — tất cả trong một repo.</sub>
</p>

---

## ✨ Tính năng

<table>
  <tr>
    <td width="50%">
      <h3>🎮 Kho Game Khổng Lồ</h3>
      <p>Hơn 800+ game Switch đã được Việt Hoá, cập nhật liên tục. Tải không giới hạn qua Tinfoil hoặc <strong>A2T NSP</strong> — giao diện thân thiện, dễ thao tác.</p>
    </td>
    <td width="50%">
      <h3>🕹️ Game Retro</h3>
      <p>Thư viện game giả lập tích hợp: <strong>GBA, NES, SNES, N64, FBNeo (Arcade), PS1, PSP</strong> và nhiều nền tảng khác.</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3>🇻🇳 Việt Hoá Tự Động</h3>
      <p>Tự động tải và cài đặt bản Việt Hoá mới nhất cho các game đang có trên máy. Danh sách luôn được cập nhật từ server.</p>
    </td>
    <td width="50%">
      <h3>🧩 Ứng Dụng Homebrew</h3>
      <p>Cài đặt nhanh các app Homebrew phổ biến trực tiếp từ NRO: FTP server, save manager, emulators, tools...</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3>🛡️ Cheats Online</h3>
      <p>Tìm và tải cheat cho mọi game từ CheatSlips API, tự động cài.</p>
    </td>
    <td width="50%">
      <h3>💾 Save Sync</h3>
      <p>Đồng bộ save game lên server, backup an toàn. Hỗ trợ nhiều thiết bị — khôi phục dễ dàng.</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3>🔒 Bảo Mật</h3>
      <p>Xác thực thiết bị qua mã 8 số. Admin panel quản lý user, device, gia hạn.</p>
    </td>
    <td width="50%">
      <h3>🎨 Giao Diện Mới</h3>
      <p>UX hiện đại, mượt mà. Hỗ trợ gamepad hoàn toàn. Dark theme tối ưu cho Switch OLED.</p>
    </td>
  </tr>
</table>

---

## 🏗️ Cấu Trúc Dự Án

```
A2TGAMES/
├── NSP/                    # Ứng dụng cho Switch
│   ├── source/             # Source C++
│   │   ├── ui/             # Giao diện
│   │   ├── install/        # Cài đặt NSP/XCI
│   │   └── util/           # Network, config, A2T DATA
│   ├── include/            # Headers
│   ├── romfs/              # Assets
│   └── Makefile            # Build system
│
├── Server/                 # Backend PHP
│   ├── app/                # Logic Control
│   ├── public/             # Front controller + admin panel UI
│   ├── config/             # Config, SQLite DB, backups
│   └── data/               # Cache, A2T DATA, Covers
│
├── Viet hoa Raw/           # API phục vụ Trang Việt Hoá
├── Cheat Page/             # API Cheats proxy (CheatSlips + local)
├── libhaze/                # USB MTP server library
├── sphaira/                # Homebrew menu launcher
└── tmp/                    # Workspace tạm
```

---

## 🚀 Cài Đặt Nhanh

### Yêu cầu

| Thành phần | Công nghệ |
|-----------|-----------|
| **NAS** | Synology DSM 8.x + Web Station + PHP 8.4+ |
| **Build NSP** | devkitPro (devkitA64) + libnx |
| **Domain** | Tuỳ chọn |


## 🛠️ Công Nghệ

<div align="center">

| Layer | Stack |
|-------|-------|
| **Frontend** | C++17, Plutonium UI, libnx, curl, mbedtls |
| **Backend** | PHP 8.4, SQLite, Webstation |
| **CDN/Proxy** | Cloudflare DNS (Orange Cloud), DDNS |
| **Build** | devkitPro/devkitA64, Make, Python (tooling) |

</div>

---



## 📄 License

MIT © 2026 Tyanx

---

## 📞 Liên Hệ

- **Zalo:** [0877662332](https://zalo.me/0877662332)
- **Website:** [app.a2tshop.com](http://app.a2tshop.com)

---

<p align="center">
  <sub>Made with ❤️ in A2T 🇻🇳</sub>
</p>

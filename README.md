<div align="center">

<a href="https://github.com/transangca">
  <img src="https://komarev.com/ghpvc/?username=transangca&style=flat-square&color=71dfe7" alt="Profile Views" />
</a>

# 👋 Trần Thanh Sang — `ThanhSangDev`

**Full-stack Developer · Kiến trúc sư nền tảng web MMO & thiết kế website chuẩn SEO**

<p>
  <a href="https://sang.website" target="_blank"><img src="https://img.shields.io/badge/Website-sang.website-121212?style=for-the-badge&logo=google-chrome&logoColor=71DFE7" alt="Website" /></a>
  <a href="https://codemmo-vn.sangdevthanh.workers.dev" target="_blank"><img src="https://img.shields.io/website?url=https%3A%2F%2Fcodemmo-vn.sangdevthanh.workers.dev&style=for-the-badge&label=CODEMMO.VN" alt="CODEMMO Live" /></a>
  <a href="https://github.com/transangca" target="_blank"><img src="https://img.shields.io/badge/GitHub-transangca-121212?style=for-the-badge&logo=github&logoColor=FFE652" alt="GitHub" /></a>
</p>

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553dd.gif" width="100%" alt="Divider" />

</div>

## 🧠 Về tôi

Tôi là **Full-stack Developer** chuyên xây dựng các nền tảng web thực tế: từ **thiết kế giao diện chuẩn SEO**, **hệ thống quản trị phân quyền & xác thực 2 bước**, đến **chợ mã nguồn / giao diện**, **cộng đồng**, **nhắn tin thời gian thực** và **thanh toán VietQR**.

Triết lý code: **sạch, có cấu trúc, bảo mật từ gốc và deploy được ngay lên production** — không lắp ráp boilerplate, không để lại rác giao diện.

| Trục | Năng lực |
| :--- | :--- |
| **Frontend** | HTML5 / CSS3 / Bootstrap 5.3 / Tabler UI / SweetAlert2 / AOS / Responsive / i18n (VI · EN · ZH) |
| **Backend** | Node.js · Cloudflare Workers · PHP · REST API · PBKDF2-SHA256 · TOTP 2FA (RFC 6238) · HMAC signed session |
| **Data & Infra** | Cloudflare KV · R2 / Assets · GitHub Actions CI/CD · Wrangler v4 · Sitemap / SEO technical |
| **Sản phẩm** | CODEMMO.VN — nền tảng thiết kế website MMO, chợ theme/source, cộng đồng & ví VietQR |

## 🛠️ Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=html,css,js,ts,php,nodejs,cloudflare,bootstrap,mysql,mongodb,git,github,vscode,cursor,docker,linux&perline=8&theme=dark" alt="Tech Stack" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Cursor-000000?style=for-the-badge&logo=cursor&logoColor=white" alt="Cursor" />
  <img src="https://img.shields.io/badge/Claude_Code-D97706?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude Code" />
  <img src="https://img.shields.io/badge/Cloudflare%20Workers-F38020?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Cloudflare Workers" />
  <img src="https://img.shields.io/badge/Cloudflare%20KV-Persistent-F38020?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Cloudflare KV" />
  <img src="https://img.shields.io/badge/Auth-PBKDF2%20%2B%20TOTP%202FA-1d9bf0?style=for-the-badge&logo=googleauthenticator&logoColor=white" alt="TOTP 2FA" />
  <img src="https://img.shields.io/badge/VietQR-Dynamic%20Payment-1976d2?style=for-the-badge" alt="VietQR" />
</p>

## 🚀 Dự án nổi bật

### [CODEMMO.VN](https://github.com/transangca/codemmo-vn) — Nền tảng thiết kế website SEO & cộng đồng MMO

> **Live:** [codemmo-vn.sangdevthanh.workers.dev](https://codemmo-vn.sangdevthanh.workers.dev) · **Admin riêng:** [`/admin`](https://codemmo-vn.sangdevthanh.workers.dev/admin)

```
Dịch vụ thiết kế website chuẩn SEO  +  Chợ giao diện / mã nguồn
+  Cộng đồng kiểu mạng xã hội  +  Nhắn tin trực tiếp
+  Ví & thanh toán VietQR  +  Admin Control Center (Tabler + TOTP 2FA)
```

| Module | Tính năng đã triển khai |
| :--- | :--- |
| 🔐 **Admin ẩn `/admin`** | Đăng nhập riêng, TOTP 2FA (Google Authenticator / Authy), HMAC signed HttpOnly cookie, rate-limit, audit log, thu hồi phiên |
| 📝 **Quản trị nội dung** | Đăng bài viết SEO, đăng giao diện & đặt giá, link demo xem trực tiếp, duyệt/từ chối sản phẩm cộng đồng |
| 👥 **Cộng đồng** | Feed đăng bài / ảnh, like, comment, share, nhắn tin 1-1, trang cá nhân, avatar, **cấp tích xanh** |
| 🛒 **Marketplace** | Thành viên tự đăng bán theme & source code, xem demo iframe, mua bằng ví, quản lý đơn hàng |
| 💳 **VietQR & Ví** | Sinh mã QR động theo số tiền + nội dung riêng, Admin duyệt cộng số dư, trừ tiền khi mua |
| 🌐 **Fullstack & Deploy** | Cloudflare Workers + KV persistence, Bootstrap 5.3 / Tabler 1.4, SweetAlert2, Skeleton loading, icon 3D, i18n VI/EN/ZH, CI/CD GitHub Actions |

**Stack:** `Cloudflare Workers` · `Node.js (Web Crypto)` · `KV` · `PHP fallback` · `Bootstrap 5.3` · `Tabler` · `Chart.js`

<p>
  <img src="https://img.shields.io/github/stars/transangca/codemmo-vn?style=for-the-badge&logo=github&color=FFE652" alt="Stars" />
  <img src="https://img.shields.io/github/languages/top/transangca/codemmo-vn?style=for-the-badge&color=71DFE7" alt="Top Language" />
  <img src="https://img.shields.io/github/last-commit/transangca/codemmo-vn?style=for-the-badge&color=71DFE7" alt="Last Commit" />
</p>

## 📊 GitHub Activity

<table align="center" border="0">
  <tr>
    <td align="center"><img src="https://streak-stats.demolab.com/?user=transangca&theme=radical&hide_border=true&background=0D1117&curr_streak_num=FFE652&side_and_text=71DFE7" alt="Streak Stats" /></td>
  </tr>
  <tr>
    <td align="center"><img src="https://skillicons.dev/icons?i=cloudflare,nodejs,php,bootstrap,typescript,python&perline=6&theme=dark" alt="Languages" /></td>
  </tr>
</table>

## 📬 Kết nối

| Kênh | Link |
| :--- | :--- |
| 🌐 Website cá nhân | [sang.website](https://sang.website) |
| 🚀 Sản phẩm đang vận hành | [CODEMMO.VN](https://codemmo-vn.sangdevthanh.workers.dev) |
| 💻 Mã nguồn | [github.com/transangca/codemmo-vn](https://github.com/transangca/codemmo-vn) |

---

<div align="center">
  <sub>Built with ☕ &amp; clean code by <b>Trần Thanh Sang</b> · <code>full-stack / SEO / MMO / Cloudflare</code></sub>
</div>

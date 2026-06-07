# Portfolio cá nhân — Strategic Creative Marketer × AI

Portfolio một trang (HTML/CSS/JS thuần), không cần build, deploy thẳng lên GitHub Pages.

## 📁 Cấu trúc
```
portfolio-ca-nhan/
├── index.html      # Nội dung & bố cục các section
├── styles.css      # Toàn bộ giao diện (dark theme, animation)
├── script.js       # Tương tác: nav, reveal, đếm số, menu mobile
├── assets/         # 👉 BỎ HÌNH ẢNH CỦA BẠN VÀO ĐÂY
└── README.md
```

## 🧩 Các section (outline)
1. **Hero** — tên + định vị
2. **About** — hành trình 2024 → 2026
3. **Impact** — 4 con số lớn (đếm động)
4. **Work** — 4 case study nổi bật
5. **AI Lab** — tool/workflow tự build (điểm khác biệt)
6. **More** — các campaign & hợp tác khác
7. **Contact** — liên hệ

## ✏️ Chỗ cần bạn điền sau (đang là placeholder)
| Vị trí | Nội dung cần thay |
|---|---|
| `index.html` — `.nav__logo` (`YN`) | Viết tắt tên bạn |
| `index.html` — Hero `📍 Hà Nội` | Địa điểm thật |
| `.case__media` (emoji) | Thay bằng `<img>` ảnh dự án trong `assets/` |
| `.contact__links` (`data-edit`) | Link Facebook / Behance / TikTok / LinkedIn |
| Mọi số liệu | Cập nhật khi bạn gửi số chính xác |

> 💡 Cứ gửi mình **ảnh + số liệu**, mình gắn vào đúng chỗ.

## 🖼️ Cách thêm ảnh
1. Bỏ file ảnh vào thư mục `assets/`
2. Thay khối emoji, ví dụ:
   ```html
   <div class="case__media" data-label="Social Campaign">🌑</div>
   ```
   thành:
   ```html
   <div class="case__media"><img src="assets/cat-toc-bong-dem.jpg" alt="Cắt Tóc Bóng Đêm" /></div>
   ```

## 🚀 Xem thử trên máy
Mở `index.html` bằng trình duyệt, hoặc chạy server tĩnh:
```powershell
# Nếu có Python
python -m http.server 5500
# rồi mở http://localhost:5500
```

## ☁️ Deploy lên GitHub Pages
```powershell
git init
git add .
git commit -m "Initial portfolio"
git branch -M main
git remote add origin https://github.com/<username>/<repo>.git
git push -u origin main
```
Sau đó vào **GitHub → repo → Settings → Pages → Source: Deploy from branch → main / root → Save**.
Site sẽ chạy tại `https://<username>.github.io/<repo>/`.

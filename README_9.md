# Mini-project 3: Client–Server Flow Page

Minh họa trực quan luồng HTTP/HTTPS, request–response, DOM tree và Network tab trên một trang web tĩnh. Triển khai qua GitHub Pages.

---

## 🔗 Live Demo

> Thay link bên dưới sau khi deploy lên GitHub Pages:

**[https://your-username.github.io/client-server-flow](https://your-username.github.io/client-server-flow)**

---

## 📁 Cấu trúc repo

```
client-server-flow/
├── index.html        ← Trang chính (toàn bộ nội dung)
├── README.md         ← File này
├── css/
│   └── style.css     ← (tuỳ chọn) tách riêng nếu cần
├── js/
│   └── script.js     ← (tuỳ chọn) tách riêng nếu cần
└── assets/           ← Hình ảnh / icon (nếu có)
```

> Phiên bản hiện tại dùng **single-file** (`index.html`) cho đơn giản — CSS và JS được nhúng trực tiếp.

---

## 🧠 Nội dung minh họa

### 1. HTTP/HTTPS & Request–Response
- Mô phỏng luồng **Client → Server → Client**
- Hiển thị HTTP headers thực tế (method, host, content-type, cache-control…)
- Nút demo các status code phổ biến:
  | Status | Ý nghĩa |
  |--------|---------|
  | `200 OK` | Thành công |
  | `301 Moved Permanently` | Redirect |
  | `404 Not Found` | Không tìm thấy |
  | `500 Internal Server Error` | Lỗi server |

### 2. Network tab
- Bảng mô phỏng DevTools Network tab
- Hiển thị: tên file, method, status, loại tài nguyên, thời gian tải
- Timing bar trực quan hóa tốc độ từng request

### 3. DOM tree
- Cây HTML được parse bởi browser sau khi nhận response
- Làm rõ luồng: **HTML → DOM → CSSOM → Render**

### 4. HTTPS Handshake
- 4 bước TLS handshake từ Client Hello → Encrypted channel
- Giải thích RSA/ECDHE key exchange và AES symmetric encryption

---

## 🚀 Cách chạy

### Chạy local

```bash
# Clone repo
git clone https://github.com/your-username/client-server-flow.git
cd client-server-flow

# Mở trực tiếp trong trình duyệt
open index.html

# Hoặc dùng Live Server (VS Code extension)
# Chuột phải vào index.html → "Open with Live Server"
```

### Deploy lên GitHub Pages

1. Push code lên GitHub
2. Vào **Settings → Pages**
3. Source: chọn branch `main`, thư mục `/ (root)`
4. Nhấn **Save** — GitHub tự build và cung cấp link

---

## 🛠️ Công nghệ sử dụng

| Công nghệ | Vai trò |
|-----------|---------|
| HTML5 | Cấu trúc trang |
| CSS3 (custom properties, grid, flexbox) | Giao diện, layout |
| Vanilla JavaScript | Demo tương tác, tab switching |
| Google Fonts (Fira Code, Inter) | Typography |
| GitHub Pages | Hosting tĩnh |

Không dùng framework hay build tool — chạy được trực tiếp trên trình duyệt.

---

## 📚 Tài liệu tham khảo

- [MDN — HTTP overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview)
- [MDN — How browsers work](https://developer.mozilla.org/en-US/docs/Web/Performance/How_browsers_work)
- [TLS Handshake explained](https://www.cloudflare.com/learning/ssl/what-happens-in-a-tls-handshake/)
- [Chrome DevTools — Network panel](https://developer.chrome.com/docs/devtools/network/)

---

## ✍️ Tác giả

Làm bởi mình — Mini-project 3 của khoá học Web Development.

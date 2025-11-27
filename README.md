# Portfolio Website - ファム ティー キムガン

## 📁 Cấu trúc thư mục

```
portfolio/
│
├── index.html                 # File HTML chính
│
├── css/
│   └── style.css             # File CSS chính
│
├── js/
│   └── script.js             # File JavaScript chính
│
├── images/
│   ├── profile.jpg           # Ảnh profile (200x200px khuyến nghị)
│   ├── project1.jpg          # Ảnh dự án 1 (800x600px khuyến nghị)
│   ├── project2.jpg          # Ảnh dự án 2
│   ├── project3.jpg          # Ảnh dự án 3
│   ├── project4.jpg          # Ảnh dự án 4
│   ├── project5.jpg          # Ảnh dự án 5
│   └── project6.jpg          # Ảnh dự án 6
│
└── README.md                 # File hướng dẫn này
```

## 🖼️ Hướng dẫn thêm ảnh

### 1. Ảnh Profile
- **Tên file**: `profile.jpg`
- **Kích thước khuyến nghị**: 200x200px (hình vuông)
- **Định dạng**: JPG, PNG
- **Đặt tại**: `images/profile.jpg`

### 2. Ảnh Dự án
- **Tên file**: `project1.jpg`, `project2.jpg`, ... `project6.jpg`
- **Kích thước khuyến nghị**: 800x600px hoặc tỷ lệ 4:3
- **Định dạng**: JPG, PNG
- **Đặt tại**: `images/`

## 🚀 Cách sử dụng

1. **Tải xuống tất cả các file**
   - index.html
   - css/style.css
   - js/script.js

2. **Tạo thư mục images**
   - Tạo folder `images` trong thư mục gốc
   - Thêm ảnh profile và ảnh dự án vào folder này

3. **Chỉnh sửa nội dung**
   - Mở `index.html` để chỉnh sửa văn bản
   - Thay đổi thông tin cá nhân
   - Cập nhật thông tin dự án
   - Đổi email, GitHub, LinkedIn

4. **Chạy website**
   - Mở file `index.html` bằng trình duyệt
   - Hoặc dùng Live Server trong VS Code

## 🎨 Tùy chỉnh màu sắc

Trong file `css/style.css`, bạn có thể thay đổi:

```css
/* Màu chính - Gradient hồng */
background: linear-gradient(135deg, #ff6b9d 0%, #c239b3 100%);

/* Màu phụ */
#ff6b9d  /* Hồng chính */
#c239b3  /* Tím chính */
#ffc0e0  /* Hồng nhạt */
```

## 📝 Chỉnh sửa nội dung

### Thay đổi tên và thông tin
```html
<h1>ファム ティー キムガン</h1>
<p>ITエンジニア・フロントエンド開発者</p>
```

### Thêm/xóa dự án
Copy block sau trong section `#projects`:
```html
<div class="project-card">
    <div class="project-image">
        <img src="images/projectX.jpg" alt="Tên dự án">
    </div>
    <div class="project-header">
        <span class="project-type">個人開発 hoặc チーム開発</span>
        <h3>Tên dự án</h3>
    </div>
    <div class="project-body">
        <p>Mô tả dự án...</p>
        <div class="tech-tags">
            <span class="tech-tag">React</span>
            <!-- Thêm công nghệ khác -->
        </div>
    </div>
</div>
```

## 🌟 Tính năng

- ✅ Responsive Design (tự động co giãn trên mobile)
- ✅ Smooth Scroll (cuộn mượt mà)
- ✅ Scroll Animation (hiệu ứng khi cuộn)
- ✅ Hover Effects (hiệu ứng khi rê chuột)
- ✅ Back to Top Button (nút quay lên đầu trang)
- ✅ Lazy Loading Images (tải ảnh theo nhu cầu)

## 🎯 Lưu ý cho 就職活動

1. **Chuẩn bị ảnh chất lượng cao**
   - Ảnh profile chuyên nghiệp
   - Screenshot hoặc mockup của các dự án

2. **Viết mô tả chi tiết**
   - Vai trò của bạn trong dự án
   - Công nghệ sử dụng
   - Kết quả đạt được

3. **Thông tin liên hệ**
   - Email chuyên nghiệp
   - GitHub với các repository đẹp
   - LinkedIn profile hoàn chỉnh

4. **Deploy website**
   - GitHub Pages (miễn phí)
   - Netlify (miễn phí)
   - Vercel (miễn phí)

## 📱 Test trên nhiều thiết bị

- Desktop: Chrome, Firefox, Safari
- Mobile: iOS Safari, Chrome Mobile
- Tablet: iPad, Android Tablet

## 💡 Tips

- Cập nhật portfolio thường xuyên
- Thêm link demo nếu có
- Viết bằng tiếng Nhật chuẩn
- Kiểm tra lỗi chính tả
- Test tất cả các link

## 🔧 Troubleshooting

**Ảnh không hiển thị?**
- Kiểm tra đường dẫn file
- Đảm bảo tên file chính xác (có phân biệt hoa thường)
- File ảnh phải nằm trong folder `images/`

**CSS/JS không hoạt động?**
- Kiểm tra đường dẫn trong `index.html`
- Đảm bảo tất cả file ở đúng vị trí

**Website không responsive?**
- Thêm meta viewport trong head:
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

## 📞 Hỗ trợ

Nếu có thắc mắc, hãy kiểm tra lại:
1. Cấu trúc thư mục
2. Đường dẫn file
3. Console của trình duyệt (F12)

---

**Chúc bạn thành công trong 就職活動! 頑張ってください！ 💪**
# 🍕 Trang Web Bán Đồ Ăn Online (Landing Page)

Một trang web bán đồ ăn đơn giản, giao diện đẹp mắt và tối ưu hóa cho trải nghiệm di động. Tích hợp tính năng đặt hàng nhanh và tự động gửi thông báo đơn hàng trực tiếp về Email của chủ cửa hàng.

## ✨ Tính năng nổi bật
- **Giao diện hiện đại:** Sử dụng **Tailwind CSS**, thiết kế responsive (hiển thị đẹp trên cả máy tính và điện thoại).
- **Chọn món thông minh:** Bấm "Đặt Mua Ngay", hệ thống tự động điền tên món ăn vào form đặt hàng và cuộn màn hình xuống dưới.
- **Thông báo Email tức thì:** Tích hợp **Formspree**, gửi toàn bộ thông tin đơn hàng (Tên, SĐT, Địa chỉ, Ghi chú) về email của bạn ngay khi khách bấm xác nhận.
- **Không cần Backend:** Web tĩnh chạy 100% bằng HTML/JS, dễ dàng lưu trữ miễn phí.

## 🛠️ Công nghệ sử dụng
- HTML5 & JavaScript (Vanilla JS)
- Tailwind CSS v4 (Chạy trực tiếp qua CDN)
- Formspree API (Xử lý form & gửi mail thông báo)

## 🚀 Hướng dẫn cài đặt & Sử dụng

1. **Tải mã nguồn:** Clone repository này hoặc tải file `index.html` về máy.
2. **Cấu hình Email nhận đơn:**
   - Đăng ký tài khoản miễn phí tại [Formspree.io](https://formspree.io/).
   - Tạo một form mới và copy link dạng `https://formspree.io/f/xxxxxx`.
   - Mở file `index.html`, tìm tới dòng **51** và thay thế giá trị trong `action="..."` bằng đường link của bạn.
3. **Chạy thử:** Mở file `index.html` bằng trình duyệt bất kỳ để kiểm tra tính năng.

## 🌐 Deploy (Lên mạng miễn phí)
Bạn có thể dễ dàng tải thư mục này lên các dịch vụ hosting miễn phí như:
- **GitHub Pages** (Có sẵn trong mục Settings > Pages của repo này)
- **Netlify** (Kéo thả thư mục để chạy)
- **Vercel**
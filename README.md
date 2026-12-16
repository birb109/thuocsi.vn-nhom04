# Buymed — Dashboard nhà thuốc

Giao diện dashboard responsive dựng theo prototype Figma được cung cấp. Dự án dùng HTML, CSS và JavaScript thuần, không cần cài package.

## Chạy ứng dụng

Mở `index.html` trực tiếp trong trình duyệt, hoặc chạy một static server trong thư mục dự án:

```powershell
python -m http.server 8000
```

Sau đó mở `http://localhost:8000`.

## Chức năng

- Tìm sản phẩm theo tên, danh mục hoặc SKU.
- Các mục công khai trên thanh đầu trang: giới thiệu Buymed, hướng dẫn đặt hàng và góc chia sẻ vận hành.
- Đăng nhập theo role buyer hoặc admin bằng tài khoản demo.
- Buyer: thêm sản phẩm vào giỏ, đổi số lượng, tạo đơn, xem lịch sử của mình và cập nhật cài đặt.
- Admin: xem đơn của mọi buyer, xác nhận đơn chờ (tồn kho được trừ theo chi tiết đơn), điều chỉnh tồn kho, xem báo cáo và lịch sử mua hàng toàn hệ thống.
- Đơn đã xác nhận tự chuyển sang “Đã giao” sau 48 giờ; thời điểm chuyển được cập nhật khi trang đang mở hoặc lần tiếp theo ứng dụng được tải.
- Ảnh minh họa sản phẩm được lưu local trong `assets/products/`.

Tài khoản demo:

- Admin: `admin@buymed.vn` / `admin123`
- Buyer: `buyer@nhathuoc.vn` / `buyer123`

Giỏ hàng, phiên đăng nhập, đơn hàng, tồn kho và cài đặt được lưu trong `localStorage` trên trình duyệt hiện tại. Ứng dụng hiện là prototype frontend: phân quyền và đăng nhập chỉ hoạt động ở phía trình duyệt, chưa thay thế xác thực/phân quyền an toàn ở backend. Chưa kết nối API, thanh toán hoặc hệ thống giao nhận.

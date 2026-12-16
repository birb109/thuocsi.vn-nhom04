# Buymed (thuocsi.vn)

Source code môn Quản lý dự án công nghệ thông tin (INF509016).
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
- Buyer: tải CSV tồn kho lên để kiểm tra lỗi theo dòng, rồi gửi yêu cầu cập nhật cho admin. Dữ liệu chính thức chỉ đổi sau khi admin duyệt; buyer xem được trạng thái chờ duyệt/đã duyệt/từ chối. Dòng hợp lệ vẫn gửi được khi CSV có dòng lỗi; dòng lỗi bị loại.
- Sau khi duyệt, buyer thấy số tồn tại quầy trên thẻ sản phẩm; tồn nhà bán vẫn hiển thị riêng và không bị thay đổi bởi CSV tồn kho của buyer.
- CSV tồn kho dùng các cột `sku,thoi_diem_cap_nhat,so_luong_tai_quay,so_luong_dang_giu,cac_lo_han_su_dung,hang_dang_dat`. Thời gian cập nhật dùng ISO 8601 và được dùng để chặn gợi ý từ dữ liệu quá 48 giờ. Có thể bổ sung `ban_30_ngay,sla_ngay,quy_cach_dong_goi,ton_kho_nha_ban`; để trống sẽ lấy doanh số từ lịch sử đơn của buyer hoặc thông số mô phỏng trong danh mục. Lô hạn dùng ghi `YYYY-MM-DD:số_lượng|YYYY-MM-DD:số_lượng`; tổng số lượng lô phải bằng tồn tại quầy.
- Buyer xem FEFO, hạn dùng, tốc độ bán ước tính, tồn an toàn, ROP, mức ưu tiên và lượng nhập gợi ý. Chỉ trừ số lượng lô hết hạn khi tổng số lượng theo lô hợp lệ và khớp tồn tại quầy; lô cận hạn được cảnh báo để buyer rà soát, không tự động trừ. Tồn an toàn = bán trung bình/ngày × SLA; ROP = nhu cầu trong SLA + tồn an toàn. Gợi ý được làm tròn theo quy cách, trừ hàng đang đặt và giới hạn theo tồn nhà bán mô phỏng. Thiếu dữ liệu thiết yếu hoặc CSV quá 48 giờ thì không tạo đề xuất.
- Buyer có thể chỉnh số lượng, xem lại và lưu đơn hàng nháp mô phỏng; thao tác có operation ID, idempotency key theo nội dung đơn và nhật ký. Nháp trùng SKU/số lượng bị chặn. Không gửi đơn tới nhà cung cấp hoặc phát sinh giao dịch thật.
- Admin có màn hình duyệt yêu cầu tồn kho, xem trước từng SKU/lô, đồng ý hoặc từ chối. Quyết định được ghi vào nhật ký buyer; dữ liệu chỉ được ghi vào tồn kho buyer khi duyệt.
- Báo cáo admin có ô “Đã nhập hàng”, cộng số lượng tại quầy từ các CSV được duyệt, kèm số SKU; biểu đồ 6 tháng được tính từ ngày và giá trị đơn hàng thực có trong prototype.
- UAT: màn hình Tồn kho có CSV thực hành chứa lỗi và CSV đánh giá sinh động cho 20 SKU. Tệp đánh giá được tải mới để dấu thời gian không quá 48 giờ; SKU UAT không hiển thị trong danh mục mua hàng thông thường.
- Đơn đã xác nhận tự chuyển sang “Đã giao” sau 48 giờ; thời điểm chuyển được cập nhật khi trang đang mở hoặc lần tiếp theo ứng dụng được tải.
- Ảnh minh họa sản phẩm được lưu local trong `assets/products/`.

Tài khoản demo:

- Admin: `admin@buymed.vn` / `admin123`
- Buyer: `buyer@nhathuoc.vn` / `buyer123`

Giỏ hàng, phiên đăng nhập, đơn hàng, tồn kho và cài đặt được lưu trong `localStorage` trên trình duyệt hiện tại. Ứng dụng hiện là prototype frontend: phân quyền và đăng nhập chỉ hoạt động ở phía trình duyệt, chưa thay thế xác thực/phân quyền an toàn ở backend. Chưa kết nối API, thanh toán hoặc hệ thống giao nhận.

Hồ sơ UAT và biểu mẫu ghi nhận kết quả nằm trong `UAT/`. Thực hiện rehearsal bằng dữ liệu thực hành trước; không dùng dữ liệu đó cho đánh giá. Hướng dẫn đầy đủ tại `UAT/Ke-hoach-va-bieu-mau-UAT.md`.

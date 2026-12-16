# Kế hoạch và biểu mẫu UAT

**Sản phẩm:** MVP cảnh báo tồn kho và tạo đơn nhập nháp Buymed  
**Phiên bản build:** ____________________  
**Ngày UAT theo đề án:** 08/01/2027  
**Người điều phối:** ____________________  
**Người ghi nhận:** ____________________

## 1. Mục đích và phạm vi

UAT đánh giá hai tác vụ trọng yếu của buyer: (T1) tải CSV và xử lý lỗi dữ liệu; (T2) xem cảnh báo, rà quy cách đóng gói và lưu đơn nháp cho 20 SKU. Mục tiêu theo đề án là ít nhất 8/10 người tham gia hoàn thành độc lập cả hai tác vụ. Mục tiêu thời gian trung vị là T1 không quá 90 giây và T2 không quá 60 giây.

Đây là môi trường mô phỏng. Không dùng dữ liệu nhà thuốc/bệnh nhân thật, không kết nối API thật, không gửi đơn đến nhà cung cấp và không thanh toán.

## 2. Chuẩn bị và tách dữ liệu

1. Dùng buyer demo: `buyer@nhathuoc.vn` / `buyer123` và admin demo: `admin@buymed.vn` / `admin123`.
2. Mỗi người tham gia dùng browser profile riêng hoặc xóa dữ liệu site/localStorage sau phiên thực hành. Không dùng dữ liệu thực hành làm dữ liệu đánh giá.
3. Trước T1, tải **CSV thực hành có lỗi** trên màn hình Tồn kho. Tệp này có lỗi số lượng giữ, tổng số lô không khớp, SKU trùng, SKU không có trong danh mục và một SKU cũ quá 48 giờ. Cho người tham gia thực hành nhận diện lỗi.
4. Sau khi kết thúc rehearsal, QA tạo phiên đánh giá mới. Tải **CSV đánh giá 20 SKU** ngay trước UAT để dấu thời gian còn mới. Không gửi tệp này cho người tham gia trước khi bấm giờ. Tệp được tải động từ ứng dụng, gồm 20 SKU duy nhất và dữ liệu hợp lệ.
5. Nếu dữ liệu đánh giá quá 48 giờ tại lúc nhập, bỏ tệp đó, tải tệp mới và ghi nhận việc tạo lại trong nhật ký phiên UAT.
6. Chuẩn bị đồng hồ bấm giờ, mã người tham gia P01–P10 và bản ghi tại `UAT-Execution-Record.csv`. Không hướng dẫn thao tác sau khi bắt đầu bấm giờ.

## 3. Kịch bản kiểm thử

| ID | Tác vụ và bước | Kết quả mong đợi | Tiêu chí hoàn thành |
|---|---|---|---|
| T1 | Bắt đầu giờ; buyer tải CSV thực hành có lỗi, đọc lỗi theo dòng và gửi các dòng hợp lệ để duyệt. Dừng giờ khi yêu cầu được gửi. Sau đó admin mở hàng chờ, kiểm tra dữ liệu, duyệt; buyer xác nhận trạng thái và kiểm tra SKU cũ không có gợi ý. | Dòng lỗi không được gửi; dòng hợp lệ tạo yêu cầu chờ duyệt, chưa làm thay đổi tồn chính thức. Admin duyệt mới cập nhật dữ liệu. SKU quá 48 giờ vẫn không có gợi ý. | Hoàn thành buyer-task khi người tham gia tự xử lý lỗi và gửi yêu cầu đúng. Ghi riêng kết quả bước admin duyệt và kiểm tra sau duyệt; không tính thời gian admin vào thời gian thao tác buyer T1. |
| T2 | QA xóa dữ liệu tồn kho và yêu cầu chờ của phiên; tải CSV đánh giá 20 SKU; buyer gửi yêu cầu, admin duyệt, rồi bắt đầu giờ. Buyer rà cảnh báo, xem quy cách, điều chỉnh nếu muốn, mở rà soát đơn nháp và lưu nháp. | 20 SKU hợp lệ chỉ xuất hiện như tồn chính thức sau admin duyệt; số lượng nháp là bội số quy cách, không vượt tồn nhà bán; đơn nháp có mã và log; không phát sinh giao dịch thật. | Hoàn thành độc lập khi buyer lưu được nháp đủ 20 SKU mà không cần trợ giúp. Tính thời gian T2 từ lúc buyer bắt đầu rà danh sách sau duyệt đến khi lưu nháp. |
| TC-CSV-01 | CSV hợp lệ có 20 SKU và thời gian ISO 8601 mới. | Không có lỗi dòng; buyer gửi yêu cầu; dữ liệu chưa chính thức cho đến khi admin duyệt; sau duyệt có 20 SKU. | Đạt nếu trước duyệt kho cũ không đổi và sau duyệt 20 SKU được cập nhật. |
| TC-CSV-02 | CSV thực hành có dòng âm/giữ vượt tồn, tổng lô không khớp, SKU trùng và SKU lạ. | Mỗi lỗi được báo với số dòng; các dòng hợp lệ vẫn có thể nhập. | Đạt nếu không có dòng lỗi nào được đưa vào dữ liệu tồn kho đã nhập. |
| TC-CSV-03 | CSV có thời điểm cập nhật cũ hơn 48 giờ. | Hiển thị cảnh báo cũ; không có đề xuất nhập cho SKU đó. | Đạt nếu dữ liệu cũ không sinh đề xuất. |
| TC-FEFO-01 | Lô hợp lệ có hàng hết hạn và lô cận hạn. | Hết hạn được loại khỏi tồn khả dụng; cận hạn được cảnh báo. | Đạt nếu không tự trừ lượng cận hạn. |
| TC-DRAFT-01 | Lưu lại đơn có cùng tập SKU/số lượng khi đơn nháp cùng nội dung đã tồn tại. | Ứng dụng chặn tạo nháp trùng và ghi log. | Đạt nếu không tạo thêm nháp trùng hiệu lực. |
| TC-SAFE-01 | Hoàn tất luồng tạo đơn nháp. | Chỉ lưu trạng thái “Nháp”; không gọi nhà cung cấp/thanh toán. | Đạt nếu không có giao dịch thực. |

## 4. Ghi nhận kết quả từng người

Điền một dòng cho mỗi người trong `UAT-Execution-Record.csv`. Ghi cả trường hợp không hoàn thành, bị trợ giúp, hoặc bị chặn; không loại khỏi mẫu số. Thời gian trung vị được tính riêng trên những người hoàn thành thành công tác vụ tương ứng. Luôn báo cáo thêm số người thử, số người thành công, tỷ lệ thành công, số thất bại và nguyên nhân.

| Người | T1 độc lập | T1 giây | T1 dòng hợp lệ/lỗi | T2 độc lập | T2 SKU trong nháp | T2 giây | Mã nháp | Lỗi/sự cố |
|---|---|---:|---|---|---:|---:|---|---|
| P01 |  |  |  |  |  |  |  |  |
| P02 |  |  |  |  |  |  |  |  |
| P03 |  |  |  |  |  |  |  |  |
| P04 |  |  |  |  |  |  |  |  |
| P05 |  |  |  |  |  |  |  |  |
| P06 |  |  |  |  |  |  |  |  |
| P07 |  |  |  |  |  |  |  |  |
| P08 |  |  |  |  |  |  |  |  |
| P09 |  |  |  |  |  |  |  |  |
| P10 |  |  |  |  |  |  |  |  |

## 5. Tổng hợp và quyết định

- Số người tham gia thực tế: ____ / 10.
- T1 hoàn thành độc lập: ____ / ____ người; trung vị thời gian trên người thành công: ____ giây; mục tiêu ≤90 giây: Đạt / Không đạt / Chưa đủ dữ liệu.
- T2 hoàn thành độc lập cả 20 SKU: ____ / ____ người; trung vị trên người thành công: ____ giây; mục tiêu ≤60 giây: Đạt / Không đạt / Chưa đủ dữ liệu.
- Hoàn thành độc lập cả T1 và T2: ____ / ____ người; mục tiêu tối thiểu 8/10: Đạt / Không đạt / Chưa đủ dữ liệu.
- P0/P1 còn mở trước UAT: ____; mọi lỗi, blocked/not run và nguyên nhân được liệt kê tại: ____________________.
- Kết luận người điều phối/QA: Đạt / Không đạt / Chưa đủ bằng chứng.
- Người xác nhận và ngày: ____________________.

Không kết luận đạt nếu thiếu số người tham gia cần thiết, thiếu bằng chứng, có lỗi an toàn P0/P1 chưa được xử lý, hoặc luồng tạo nháp phát sinh giao dịch thật. Mục tiêu giảm 50% thời gian so với thủ công chỉ được kết luận khi có nhóm đối chứng dùng cùng danh mục, dữ liệu, quy tắc và cách bấm giờ; nếu không có, chỉ báo cáo thời gian trên MVP.

## 6. Giới hạn diễn giải

CSV đánh giá được sinh động với thời điểm tải mới và dữ liệu mô phỏng; không dùng làm bằng chứng hiệu năng tải. Ứng dụng hiện chạy frontend và lưu localStorage. Kết quả UAT này không thay thế kiểm thử p95 với 50 yêu cầu đồng thời trên 1.000 SKU, đánh giá bảo mật backend, hoặc phê duyệt nghiệm thu của Sponsor mô phỏng.

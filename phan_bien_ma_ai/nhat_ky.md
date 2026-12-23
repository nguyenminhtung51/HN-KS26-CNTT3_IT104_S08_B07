# Nhật ký giữ - sửa - loại bỏ: trang Bình Giọt Sương

Họ tên: Nguyễn Minh Tùng
Lớp: CNTT3

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `* { box-sizing: border-box; margin: 0; padding: 0; }` (`css/style.css`, dòng 2 đến 6) | Giữ | Quy tắc khởi tạo đúng yêu cầu; thẻ rộng 20rem tính cả đệm và viền | Script mục `css_reset` đạt; ngăn Computed của `.product-card`: `box-sizing: border-box`, hình hộp ghi bề rộng 320 |
| Khung trang, phân cấp tiêu đề `h1`–`h3` và nhúng phông Manrope (`index.html`, dòng 1 đến 62) | Giữ | Đủ thẻ cấu trúc ngữ nghĩa, mỗi `section` có tiêu đề, ảnh có `alt` và kích thước, liên kết trong trang đúng `id` | Script các mục `bo_khung`, `dan_y`, `section_co_tieu_de`, `lien_ket_trong_trang`, `phong_dung_ma_nhung` đạt; trình kiểm W3C HTML báo 0 lỗi, 0 cảnh báo |
| `body`, `.site-name`, `nav a`, `h2`, `.intro`, `.intro-title`, `.product-name`, `.product-desc`, `.price-old`, `.price`, `footer` (`css/style.css`, dòng 8–14, 25–67, 85–107, 122–127) | Giữ | Màu sắc, cỡ chữ `rem`, độ đậm, khoảng cách và độ tương phản khớp đúng bảng thiết kế | Script các mục `co_chu_rem`, `mau_hex`, `phong_co_du_phong` đạt; trình kiểm W3C CSS báo 0 lỗi; ngăn Computed khớp từng giá trị trong `yeu_cau_gui_ai.md` |
| `.site-header` (`css/style.css`, dòng 17 đến 23) | Sửa (thêm `top: 0;`) | Thiếu `top: 0;` nên phần đầu trang bị cuộn trôi đi mất thay vì giữ ở mép trên màn hình | Ngăn Computed của `.site-header` ban đầu ghi `position: sticky`, `top: auto`; khi cuộn ở 390 px và 1280 px header biến mất khỏi mép trên. Sau khi thêm `top: 0;`, `top` là `0px` và header luôn bám mép trên, nằm trên các thẻ (`z-index: 10`) |
| `.product-list` (`css/style.css`, dòng 70 đến 72) và `.product-card` (`css/style.css`, dòng 75 đến 83) | Loại bỏ `position: relative;` ở `.product-list`; Sửa `.product-card` (thêm `position: relative;`) | Đặt điểm tựa ở `.product-list` làm cả hai nhãn `.badge` nhảy lên góc trên phải toàn mục Sản phẩm và chồng lên nhau | Ngăn Computed của `.product-card` ban đầu ghi `position: static`; ở 1280 px và 390 px hai nhãn `SALE 30%` nằm đè lên nhau ngang hàng `<h2>Sản phẩm</h2>`. Sau khi chuyển `position: relative;` sang `.product-card`, mỗi nhãn nằm đúng góc trong trên bên phải thẻ giảm giá (`top: 12px`, `right: 12px`) |
| `height: 22rem;` trong `.product-card` (`css/style.css`, dòng 77) | Loại bỏ | Đặt cứng chiều cao 22rem (352px) không có trong yêu cầu, khiến thẻ có mô tả dài bị tràn chữ ra ngoài viền dưới | Hình hộp trong ngăn Computed của `.product-card` ban đầu ghi chiều cao 352; phần tử `<p class="price">` ở thẻ thứ 3 (Cốc giữ nhiệt 600 ml) nằm ngoài mép dưới viền thẻ khi xem ở 390 px và 1280 px. Sau khi xóa, thẻ tự giãn chiều cao bao trọn toàn bộ chữ |

## Công cụ nào thấy vấn đề nào

| Vấn đề (tệp, dòng) | Script | Trình kiểm W3C | DevTools (Styles, Computed, hình hộp) | So với yêu cầu ở 390 px và 1280 px, có cuộn trang |
|---|---|---|---|---|
| `.site-header` thiếu `top: 0;` (`css/style.css`, dòng 17–23) | không thấy | không thấy | thấy (Computed ghi `position: sticky`, `top: auto`) | thấy (header bị cuộn trôi mất khi cuộn trang xuống) |
| `.product-list` giữ `position: relative;` thay vì `.product-card` (`css/style.css`, dòng 70–72, 75–83) | không thấy | không thấy | thấy (Computed `.product-card` là `static`, `.product-list` là `relative`) | thấy (hai nhãn `SALE 30%` đè lên nhau ở góc trên phải của mục Sản phẩm, tách khỏi thẻ) |
| `.product-card` đặt cứng `height: 22rem;` (`css/style.css`, dòng 77) | không thấy | không thấy | thấy (hình hộp ghi cao cố định 352, phần tử con `<p class="price">` tràn ra dưới đáy hộp) | thấy (chữ giá bán của thẻ Cốc 600 ml thò ra ngoài viền dưới thẻ) |

## Việc dùng AI (bỏ trống nếu không dùng)

- Tôi đã hỏi: `index.html`, `css/style.css` chỉ ra các lỗi ở khung nhìn 390 px và 1280 px khi cuộn trang, gợi ý cách sửa `css/style.css` và khung trình bày nhật ký.
- Đề xuất tôi giữ, và cách tôi kiểm chứng: Giữ đề xuất thêm `top: 0;` cho `.site-header`: kiểm tra trong DevTools ngăn Computed thấy `position: sticky`, `top: 0px`; khi cuộn trang ở chế độ 390 px và 1280 px, phần đầu trang bám sát mép trên, nằm trên các thẻ (`z-index: 10`) và lúc mới mở không che chữ nào.
- Đề xuất tôi loại, và vì sao: Loại bỏ việc nhờ AI viết lại toàn bộ hai tệp hay tự ý thay đổi màu sắc, cỡ chữ, khoảng cách khác với `yeu_cau_gui_ai.md`; đồng thời không thêm thuộc tính ngoài phạm vi kiến thức tới Session 07

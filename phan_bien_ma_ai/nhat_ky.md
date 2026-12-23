# Nhật ký giữ - sửa - loại bỏ: trang Bình Giọt Sương

Họ tên: ...
Lớp: ...

> Ghi chú kiểm chứng: tôi đã thử chạy `python kiem_tra.py` trong môi trường hiện có. Script dừng với thông báo `Không thấy tools/kiem_css.py`; thư mục công cụ của môn không được cung cấp kèm các tệp đầu vào. Vì vậy không thể kết luận script đạt. W3C Validator và DevTools cũng cần được chạy trên trình duyệt/môi trường của người học; các mục này được đánh dấu chưa xác minh, không ghi kết quả giả.

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `* { box-sizing: border-box; margin: 0; padding: 0; }` (`css/style.css`, dòng 2–6) | Giữ | Đúng quy tắc khởi tạo bắt buộc; kích thước thẻ 20rem tính cả padding và border. | Đối chiếu trực tiếp CSS với yêu cầu: đủ ba khai báo và đúng thứ tự. Cần xác nhận thêm trong Computed: `box-sizing: border-box`. |
| `body` (`css/style.css`, dòng 8–14) | Giữ | Đúng phông dự phòng, cỡ chữ 1rem, line-height 1.6, màu chữ và nền theo bảng thiết kế. | Đối chiếu các giá trị CSS với bảng màu/phông trong `yeu_cau_gui_ai.md`; chưa chạy W3C/Computed. |
| `.site-header` (`css/style.css`, dòng 17–24) | Sửa | `position: sticky` thiếu `top: 0`, nên chưa xác định ngưỡng dính ở mép trên khi cuộn. | Đọc mã nguồn ban đầu thấy chỉ có `position: sticky`; đã thêm `top: 0`. Cần kiểm tra Computed và cuộn trang ở 390px, 1280px. |
| `.product-card` (`css/style.css`, dòng 76–85 sau sửa) | Sửa | `height: 22rem` ép cả ba thẻ cùng chiều cao; mô tả cốc dài có nguy cơ tràn khỏi nền thẻ hoặc chồng lấn nội dung. | Đối chiếu nội dung thẻ thứ ba trong `index.html` với chiều cao cố định 22rem; đã bỏ `height`. Cần xác nhận bằng hình hộp/scrollHeight trong DevTools. |
| `.product-card img` (`css/style.css`, dòng 87–91 sau sửa) | Sửa | Cần giới hạn ảnh trong vùng nội dung thẻ và giữ đúng tỷ lệ ảnh. | Tệp ảnh nguồn có kích thước 560×350; đã đặt `max-width: 100%` và `height: auto`. Cần kiểm tra hình hộp ở viewport 390px. |
| Liên kết CSS (`index.html`, dòng 10) và vị trí tệp | Giữ / sắp xếp tệp | HTML đã trỏ tới `css/style.css`; tệp CSS đầu vào lại được cung cấp ở thư mục gốc, nên nếu giữ nguyên cấu trúc đầu vào trình duyệt sẽ không tìm thấy CSS. | Đối chiếu `href="css/style.css"` trong HTML với đường dẫn thực tế. Đã đặt CSS vào đúng thư mục `css/` trong gói bài. |
| `.badge` (`css/style.css`, dòng 117–128 sau sửa) | Giữ | Nhãn được định vị tuyệt đối theo `.product-card`, không chiếm luồng bố cục; khoảng cách trên/phải 0.75rem và kiểu chữ/màu đúng thiết kế. | Đối chiếu `position: relative` của thẻ và `position: absolute; top/right: 0.75rem` của nhãn. Cần kiểm tra vị trí thực tế trong DevTools. |

## Công cụ nào thấy vấn đề nào

| Vấn đề (tệp, dòng) | Script | Trình kiểm W3C | DevTools (Styles, Computed, hình hộp) | So với yêu cầu ở 390 px và 1280 px, có cuộn trang |
|---|---|---|---|---|
| `.site-header` thiếu `top: 0` (CSS ban đầu, dòng 18–20) | Chưa xác minh: script không chạy do thiếu `tools/kiem_css.py` | Không dự kiến: cú pháp CSS hợp lệ | Cần kiểm tra `top` trong Computed và cuộn trang | Cần kiểm tra cả hai kích thước |
| `.product-card` có `height: 22rem` (CSS ban đầu, dòng 77–80) | Chưa xác minh: script không chạy | Không dự kiến: cú pháp CSS hợp lệ | Cần kiểm tra hình hộp và nội dung tràn | Cần cuộn hết trang, đặc biệt thẻ cốc |
| CSS đặt sai vị trí so với `href` (HTML dòng 10, cấu trúc thư mục) | Có thể được script báo ở mục liên kết CSS, nhưng chưa có kết quả vì script dừng khi import | Trình kiểm HTML không kiểm tra tệp cục bộ có thực sự được đóng gói đúng cấu trúc hay không | Network/Styles sẽ cho thấy CSS không tải nếu đường dẫn sai | Có thể thấy trang mất toàn bộ định dạng; cần kiểm tra sau khi đóng gói |

## Việc dùng AI

- Tôi đã hỏi: phân tích các tệp HTML/CSS, đối chiếu yêu cầu thiết kế, xác định lỗi và sửa tệp; đồng thời điền nhật ký dựa trên bằng chứng có thể xác nhận.
- Đề xuất tôi giữ, và cách tôi kiểm chứng: giữ cấu trúc HTML/nội dung, bảng màu, font, kích thước và cách định vị nhãn; đối chiếu từng giá trị với `yeu_cau_gui_ai.md`.
- Đề xuất tôi loại, và vì sao: loại chiều cao cố định 22rem vì nội dung các thẻ không dài bằng nhau; không tự ý đổi màu/cỡ chữ hay dùng Flexbox/Grid/media query vì trái yêu cầu.
- Giới hạn kiểm chứng: chưa có `tools/kiem_css.py`, W3C Validator và DevTools trong môi trường thực thi này. Trước khi nộp, cần chạy lại script trong bộ thư mục môn học, kiểm tra HTML/CSS bằng W3C, rồi đo/scroll ở 390px và 1280px. Không xem các mục chưa xác minh là đã đạt.

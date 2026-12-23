# S08-B07 [Giỏi] Phản biện trang do AI sinh cho quầy Bình Giọt Sương

- Mức độ: Giỏi (GOOD) · Thời gian dự kiến: 25 phút · Mức AI: AI-2 (được nhờ AI giải thích thông báo của công cụ và đề xuất cách sửa; mọi đề xuất phải tự kiểm chứng và ghi vào nhật ký)
- Kiến thức: Session 01, 03, 05, 07 (khung trang, màu, chữ, bộ chọn, rem, mô hình hộp, `box-sizing`, định vị, `z-index`) và `box-shadow`

Tệp phát: `S08_B07.zip`, giải nén rồi mở thư mục `S08_B07/bai_07` (link tải gắn trên LMS)

## 1. Bối cảnh

Bạn Thảo cùng lớp làm trang cho quầy "Bình Giọt Sương" ở nhà ăn của trường. Thảo gửi cho một trợ lý AI yêu cầu kèm bản thiết kế và nhận về `index.html`, `css/style.css`. Mở trên máy tính thấy gọn gàng, Thảo định gửi cho chủ quầy, nhưng nhờ bạn soát trước theo đúng yêu cầu. Cửa hàng, sản phẩm và mọi tên trong bài là hư cấu.

## 2. Bạn nhận được

Thư mục `phan_bien_ma_ai/`:

- `yeu_cau_gui_ai.md`: yêu cầu Thảo đã gửi AI, kèm bảng màu, phông và bảng thành phần (đây là bản thiết kế để đối chiếu).
- `index.html`, `css/style.css`, `images/`: trang do AI sinh. Trang có một số vấn đề thuộc phạm vi tới Session 07; đề không nói bao nhiêu và ở đâu. Phần lớn trang là đúng.
- `nhat_ky.md`: mẫu nhật ký giữ - sửa - loại bỏ, có sẵn một dòng ví dụ.
- `kiem_tra.py`: script kiểm các quy tắc chung của môn.

## 3. Việc cần làm

1. Dùng đủ bốn nguồn bằng chứng: script (`python kiem_tra.py` trong thư mục `phan_bien_ma_ai`), trình kiểm W3C cho HTML và CSS, DevTools (ngăn Styles, Computed, hình hộp, đo vị trí), và so trang với bảng của `yeu_cau_gui_ai.md` ở chế độ thiết bị 390 px và ở 1280 px, **có cuộn hết trang**. Có vấn đề chỉ một công cụ thấy.
2. Với mỗi vấn đề: chỉ ra dòng trong tệp, nêu hậu quả với người xem trang.
3. Sửa ngay trong `index.html`, `css/style.css`, sao cho khớp yêu cầu (không đổi màu, cỡ theo ý mình).
4. Ghi `nhat_ky.md`: ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ" cho đoạn bạn đã soát và thấy đúng. Cột bằng chứng ghi điều công cụ báo hoặc điều bạn đo được, không ghi "em thấy". Điền bảng "Công cụ nào thấy vấn đề nào".
5. Nếu có nhờ AI: ghi ở cuối nhật ký bạn đã hỏi gì, đề xuất nào giữ, đề xuất nào loại và vì sao.

## 4. Kết quả mong đợi

Trang đúng bảng của `yeu_cau_gui_ai.md` ở 390 px và 1280 px, cả khi cuộn; trình kiểm W3C: 0 lỗi, 0 cảnh báo cho HTML, 0 lỗi cho CSS; nội dung của trang không mất câu nào. Script báo mọi mục đạt. Script đạt hết chưa có nghĩa là trang đã ổn: nó không biết yêu cầu của Thảo, không cuộn trang, không đo vị trí thật.

## 5. Tự kiểm trước khi nộp

Cách chạy script: (1) VS Code, File > Open Folder, chọn thư mục `bai_07`; (2) Terminal > New Terminal; (3) gõ hai lệnh dưới, mỗi lệnh một lần Enter. Windows báo không có `python` thì thử `py`, macOS thử `python3`.

```text
cd phan_bien_ma_ai
python kiem_tra.py
```

- Script báo mọi mục đạt; trình kiểm W3C như mục 4; chế độ thiết bị 390 px và 1280 px, cuộn hết trang.

Lỗi thường gặp:

- Chỉ sửa điều script báo rồi dừng; chỉ xem trang ở 1280 px và không cuộn.
- Sửa cho "hết thấy lỗi" bằng cách tăng một con số thay vì tìm nguyên nhân.
- Nhờ AI viết lại cả tệp rồi nộp: mỗi thay đổi phải có một dòng nhật ký.

## 6. Nộp bài

Đẩy thư mục bài lên kho GitHub tên `[Tên lớp]_IT104_S08_B07` (ví dụ `CNTT1_IT104_S08_B07`). Gốc kho là các tệp trong `phan_bien_ma_ai`: `index.html`, `css/style.css` đã sửa, `images/`, `nhat_ky.md` đã điền. Dán link kho vào ô nộp bài trên LMS. Mở kho công khai hoặc cấp quyền xem cho giảng viên.

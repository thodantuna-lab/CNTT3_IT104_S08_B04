# S08-B04 [Trung bình] Thẻ sản phẩm có viền, bo góc, đệm, bóng đổ của Đèn Đom Đóm

- Mức độ: Trung bình (MEDIUM) · Thời gian dự kiến: 25 phút · Mức AI: AI-0 (tự làm, không nhờ AI viết mã, không nhờ AI tìm lỗi)
- Kiến thức: `width` bằng rem; viền, bo góc, đệm; `box-sizing` (Session 07 Lesson 01, 02); bổ sung của bài: `box-shadow`

Tệp phát: `S08_B04.zip`, giải nén rồi mở thư mục `S08_B04/bai_04` (link tải gắn trên LMS)

## 1. Bối cảnh

Trang của tiệm Đèn Đom Đóm đã có khoảng cách đúng bản thiết kế, nhưng ba đèn còn trải rộng bằng cả nội dung chính. Tiệm muốn mỗi đèn nằm trong một thẻ trắng rộng 21rem, nằm giữa, có viền mảnh, bo góc, đệm và bóng đổ nhẹ; xem trên điện thoại không phải kéo ngang. Tiệm, sản phẩm, câu chữ đều là hư cấu.

## 2. Bạn nhận được

- `starter/`: dự án đã có `index.html` mang đủ lớp (`product-card`, `product-name`, `product-desc`, `price-old`, `price`), `images/`, và `css/style.css` đã có quy tắc `*`, chữ, màu, khoảng cách của trang. Chưa có quy tắc nào cho thẻ sản phẩm.
- `ban_giao_thiet_ke/thiet_ke.md`: bản thiết kế (dòng Product Card, Product Name, Product Description, Price Old, Price và câu về bóng đổ ở mục 4).
- `kiem_tra.py`: script tự kiểm.

## 3. Việc cần làm

1. Viết quy tắc `.product-card` theo dòng Product Card: bề rộng, lề `0 auto 1.5rem`, đệm, viền, bo góc, bóng, nền.
2. Viết `.product-name`, `.product-desc`, `.price-old`, `.price`. Giá gốc gạch ngang bằng `text-decoration: line-through;`.
3. Ở chế độ thiết bị 390 px, chọn thẻ đèn K1, ngăn Computed, hình hộp: đọc bề rộng.
4. Tạm bỏ dấu tích của dòng `box-sizing: border-box` trong quy tắc `*` (ngăn Styles), đọc lại bề rộng và thử kéo trang sang ngang. Bật lại dấu tích.

**Thuộc tính mới của bài: bóng đổ** (một bóng, đổ ra ngoài):

| Viết | Nghĩa |
|---|---|
| `box-shadow: 0 2px 8px rgba(29, 53, 87, 0.15);` | lệch ngang 0, lệch dọc 2px (bóng rơi xuống dưới), độ nhòe 8px, màu xanh đêm độ đậm 15% |

Bóng không chiếm chỗ: không đổi bề rộng, chiều cao của thẻ. Không dùng bóng vào trong (`inset`), không ghép nhiều bóng.

## 4. Kết quả mong đợi

Thẻ rộng 336 px ở cả 390 px và 1280 px, nằm giữa `main`; ảnh bắt đầu cách mép trái thẻ 21 px (viền 1 px và đệm 20 px). Khi tạm tắt `border-box`: thẻ rộng 378 px, tràn qua mép phải, trang cuộn ngang ở 390 px. Ngăn Computed ghi `box-shadow` là `rgba(29, 53, 87, 0.15) 0px 2px 8px 0px`. Script báo mọi mục đạt.

Ở điện thoại (390 px):

![Kết quả mong đợi, 390 px](mau/ket_qua_390.png)

## 5. Tự kiểm trước khi nộp

Cách chạy script: (1) VS Code, File > Open Folder, chọn thư mục `bai_04`; (2) Terminal > New Terminal; (3) gõ lệnh dưới rồi Enter. Windows báo không có `python` thì thử `py`, macOS thử `python3`.

```text
python kiem_tra.py 4
```

- Script báo mọi mục đạt (script ước lượng bề rộng thẻ ở 390 px và so với vùng nội dung 351 px của `main`).
- Chế độ thiết bị 390 px: không cuộn ngang.

Lỗi thường gặp:

- Thẻ rộng `24rem` (384 px): lớn hơn vùng nội dung 351 px của `main` ở 390 px, trang cuộn ngang.
- `box-shadow: 0 2 8px ...`: thiếu đơn vị, trình duyệt bỏ cả khai báo.
- Giá gốc dùng `underline`: người xem đọc thành hai mức giá cùng hiệu lực.

## 6. Nộp bài

Đẩy thư mục bài lên kho GitHub tên `[Tên lớp]_IT104_S08_B04` (ví dụ `CNTT1_IT104_S08_B04`). Gốc kho là các tệp trong `starter`: `index.html`, `css/style.css`, `images/`. Dán link kho vào ô nộp bài trên LMS. Mở kho công khai hoặc cấp quyền xem cho giảng viên.

# Phiếu kết quả kiểm

Họ tên: ...
Lớp: ...
Trình duyệt và phiên bản (chrome://version hoặc edge://version): Chrome for Testing 151.0.7922.34 (Chromium, chế độ thiết bị)

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py 5` (số mục đạt) | Mọi mục đạt (phần 1 đến 5 và quy tắc chung) — đã đối chiếu từng mục theo bộ kiểm; chạy lại lệnh trên máy bạn để điền đúng dòng `Kết quả: x/y mục đạt` in ra |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | 0 lỗi, 0 cảnh báo — kiểm bằng Nu Html Checker (cùng bộ kiểm với validator.w3.org; lúc kiểm validator.w3.org đang tạm dừng theo thông báo sự cố trên status.w3.org) |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | 0 lỗi — kiểm bằng csstree-validator (W3C CSS Validator cũng tạm dừng cùng đợt với validator.w3.org) |
| 390 px: số thẻ sản phẩm mỗi dòng; số cột chân trang mỗi dòng; có phải cuộn ngang không | 1 thẻ sản phẩm mỗi dòng (8 dòng, thẻ rộng 342 px); chân trang 2 cột mỗi dòng (2 dòng); không cuộn ngang |
| 390 px: bề rộng một cột chân trang (ngăn Computed, mục width) | 159 px |
| Độ ưu tiên (a): `.footer-col h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Màu trắng `#ffffff`. `.footer-col h2` có 1 lớp và 1 thẻ nên độ ưu tiên là (0, 1, 1); `h1, h2, h3` chỉ có 1 thẻ nên là (0, 0, 1). Bộ chọn có độ ưu tiên cao hơn thắng dù viết ở đầu tệp. |
| Độ ưu tiên (b): thay bằng `h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Màu xanh mưa `#1f5f8b`. `h2` và `h1, h2, h3` cùng độ ưu tiên (0, 0, 1); hòa thì quy tắc viết sau thắng, mà `h1, h2, h3` nằm sau nên đè màu xanh lên. |

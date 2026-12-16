# Trả lời bài P3 – Ba bản trang lịch chiếu của câu lạc bộ Rạp Nhỏ Tầng Hai

## 1 & 2. Bảng dự đoán và kết quả đo

| Bản | Dự đoán số vùng | Vùng đo được | Trình kiểm: lỗi, cảnh báo | Hình ở 390 px so với bản B |
|---|---|---|---|---|
| A | 0, vì toàn `div` | 0 vùng (các thẻ `div` đều có vai trò `generic`) | 0 lỗi, 0 cảnh báo | Giống bản B (không cuộn ngang) |
| B | 5 vùng (`banner`, `navigation`, `main`, `complementary`, `contentinfo`) | 5 vùng: `banner` (`header`), `navigation` (`nav`), `main` (`main`), `complementary` (`aside`), `contentinfo` (`footer`) | 0 lỗi, 0 cảnh báo | Gốc để so |
| C | 3 vùng (`banner`, `navigation`, `main`), vì `aside` nằm trong `article` và `footer` nằm trong `main` | 3 vùng: `banner` (`header`), `navigation` (`nav`), `main` (`main`); `aside` và `footer` bị hạ vai trò thành `generic` / `SectionFooter` | 0 lỗi, 0 cảnh báo | Giống bản B (không cuộn ngang) |

## 3. Giải thích

- **Vì sao bản C ít vùng hơn bản B dù dùng cùng các thẻ:**
  Vai trò vùng (landmark) trong cây trợ năng không chỉ phụ thuộc vào tên thẻ mà còn phụ thuộc vào vị trí lồng nhau của thẻ.
  - Thẻ `<footer>` chỉ nhận vai trò `contentinfo` khi nằm trực tiếp trong `<body>` (không nằm bên trong `<main>`, `<article>`, `<section>`, `<aside>` hay `<nav>`). Ở bản C, `<footer>` bị đặt trong `<main>` nên mất vai trò `contentinfo`.
  - Thẻ `<aside>` chỉ giữ vai trò vùng `complementary` khi nằm ở cấp trang; khi lồng bên trong `<article>` (không có tên trợ năng riêng), trình duyệt hạ vai trò xuống `generic`.
  Vì vậy, dù sử dụng đủ tên thẻ ngữ nghĩa như bản B, bản C vẫn thiếu vùng điều hướng cho người dùng trình đọc màn hình.

- **Vì sao trình kiểm W3C không giúp chọn:**
  Trình kiểm W3C chỉ kiểm tra tính hợp lệ về mặt cú pháp HTML5 (đóng mở thẻ, quy tắc lồng thẻ). Cả ba bản — kể cả bản A dùng toàn `<div>` và bản C lồng `<aside>` trong `<article>`, `<footer>` trong `<main>` — đều hợp lệ về cú pháp nên đều trả về **0 lỗi, 0 cảnh báo**. Trình kiểm không đo cây trợ năng và không đánh giá được khả năng điều hướng theo vùng của trình đọc màn hình.

## 4. Chọn bản giữ lại và sửa bản C

- **Chọn bản B** để giữ lại vì có đủ 5 vùng chuẩn (`banner`, `navigation`, `main`, `complementary`, `contentinfo`), giúp thành viên dùng trình đọc màn hình chuyển nhanh giữa các khu vực trên trang.
- **Sửa bản C thành `ban-c-da-sua.html`:** Di chuyển thẻ `<aside>` ra khỏi `<article>` và `<main>`, di chuyển thẻ `<footer>` ra khỏi `<main>`, đặt cả hai làm con trực tiếp của `<body>` ngay sau thẻ đóng `</main>`, giữ nguyên toàn bộ nội dung chữ.
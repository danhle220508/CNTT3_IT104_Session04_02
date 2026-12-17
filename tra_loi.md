| Bản | Dự đoán số vùng | Vùng đo được | Trình kiểm: lỗi, cảnh báo | Hình ở 390 px so với bản B |
|---|---|---|---|---|
| A | 0, vì toàn `div` | 0 vùng (các thẻ `div` đều có vai trò `generic`) | 0 lỗi, 0 cảnh báo | Giống bản B (không cuộn ngang) |
| B | 5 vùng (`banner`, `navigation`, `main`, `complementary`, `contentinfo`) | 5 vùng: `banner` (`header`), `navigation` (`nav`), `main` (`main`), `complementary` (`aside`), `contentinfo` (`footer`) | 0 lỗi, 0 cảnh báo | Gốc để so |
| C | 3 vùng (`banner`, `navigation`, `main`), vì `aside` nằm trong `article` và `footer` nằm trong `main` | 3 vùng: `banner` (`header`), `navigation` (`nav`), `main` (`main`); `aside` và `footer` bị hạ vai trò thành `generic` / `SectionFooter` | 0 lỗi, 0 cảnh báo | Giống bản B (không cuộn ngang) |
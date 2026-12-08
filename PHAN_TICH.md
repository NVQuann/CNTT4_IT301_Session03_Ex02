# Phân tích và thiết kế: kho sách Fahasa

## 1. Input / Output

| Chức năng    | Dữ liệu nhập (kiểu)                                                     | Kết quả in ra khi hợp lệ                                                                        | Thông báo trong các bẫy                                                                                                                                                  |
| ------------ | ----------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1. Xem kho   | Không nhập                                                              | Mỗi sách một dòng có số thứ tự, rồi `Tổng: <a> đầu sách, <b> cuốn, trị giá <c>`                 | Kho rỗng: `Kho sách đang trống`                                                                                                                                          |
| 2. Nhập sách | Mã (chuỗi); mã có: số lượng (chuỗi); mã mới: tên, giá, số lượng (chuỗi) | Mã có: `Đã cộng thêm sách. Tồn mới: <n>.` Mã mới: `Đã thêm sách mới <MÃ>. Kho có <k> đầu sách.` | `Lỗi: Số lượng phải là số nguyên dương`; `Lỗi: Giá bán phải là số nguyên dương`; `Lỗi: Mã sách không được để trống`; `Lỗi: Tên sách không được để trống`. Kho giữ nguyên |
| 3. Bán sách  | Mã (chuỗi), số lượng (chuỗi)                                            | `Đã bán. <tên> còn <n> cuốn.`                                                                   | `Lỗi: Mã sách <MÃ> không có trong kho`; `Lỗi: Không đủ sách: còn <n> cuốn`; `Lỗi: Số lượng phải là số nguyên dương`. Tồn giữ nguyên                                      |
| 4. Top 3     | Không nhập                                                              | `Top 3 sách tồn nhiều nhất:` và tối đa 3 dòng có số thứ tự                                      | Kho rỗng: `Kho sách đang trống`                                                                                                                                          |
| Menu         | Lựa chọn (chuỗi)                                                        | 1 đến 4: chạy chức năng rồi in lại menu; 5: `Đã đóng sổ kho. Hẹn gặp lại!`                      | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5` rồi hỏi lại                                                                                                         |

## 2. Luồng chương trình

```
books = make_books()
lặp:
    in menu, đọc lựa chọn
    1 -> in kho và dòng tổng
    2 -> đọc mã; find_book:
           có   -> đọc số lượng, add_stock
           mới  -> đọc tên, giá, số lượng, add_book
    3 -> đọc mã, số lượng; sell_book
    4 -> top_stock(books, 3), in kết quả
    5 -> in lời chào, thoát
    khác -> in thông báo lựa chọn không hợp lệ
(chức năng 2, 3: gặp ValueError thì in "Lỗi: <thông báo>", kho giữ nguyên, quay lại menu)
```

## 3. Top 3 và thứ tự của kho; bộ nhớ phụ

Không sắp xếp thẳng trên danh sách kho vì sắp xếp tại chỗ làm đổi thứ tự các đầu sách, trong khi đề yêu cầu giữ nguyên thứ tự kho và giữ thứ tự kho khi tồn bằng nhau.

Cách làm: sao chép danh sách (`remaining = books[:]`), lặp 3 lần tìm sách tồn nhiều nhất (chỉ thay khi tồn lớn hơn hẳn nên sách đứng trước thắng khi bằng nhau), lấy ra khỏi bản sao và đưa vào kết quả.

Bộ nhớ phụ: bản sao chứa n tham chiếu và kết quả tối đa 3 phần tử, nên tốn thêm **O(n)**.

## 4. Big-O

| Chức năng    | Big-O thời gian | Lý do                                                 |
| ------------ | --------------- | ----------------------------------------------------- |
| 1. Xem kho   | O(n)            | Duyệt n đầu sách một lần                              |
| 2. Nhập sách | O(n)            | Tìm mã tối đa n bước; cộng dồn hoặc thêm cuối là O(1) |
| 3. Bán sách  | O(n)            | Tìm mã tối đa n bước; trừ tồn là O(1)                 |
| 4. Top 3     | O(n)            | Sao chép O(n) và 3 lượt tìm lớn nhất, 3·n = O(n)      |

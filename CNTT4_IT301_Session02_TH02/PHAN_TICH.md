# Phân tích và thiết kế: kho sách Fahasa

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem kho | Không có | Mỗi sách một dòng có số thứ tự; `Tổng: <a> đầu sách, <b> cuốn, trị giá <c>` | Kho rỗng: `Kho sách đang trống.` |
| 2. Nhập sách | Mã (str). Mã đã có: số lượng (str → int). Mã mới: tên (str), giá (str → int), số lượng (str → int) | `Đã cộng thêm sách. Tồn mới: <n>.` hoặc `Đã thêm sách mới <MÃ>. Kho có <n> đầu sách.` | `Lỗi: Số lượng phải là số nguyên dương`<br>`Lỗi: Giá bán phải là số nguyên dương`<br>`Lỗi: Mã sách không được để trống`<br>`Lỗi: Tên sách không được để trống`<br>`Lỗi: Mã sách <MÃ> đã có trong kho` (do `add_book` báo) |
| 3. Bán sách | Mã (str), số lượng (str → int) | `Đã bán. <tên> còn lại <n> cuốn.` | `Lỗi: Mã sách <MÃ> không có trong kho`<br>`Lỗi: Số lượng phải là số nguyên dương`<br>`Lỗi: Không đủ sách: còn <n> cuốn` |
| 4. Top 3 | Không có | `Top 3 sách tồn nhiều nhất:` và các dòng có số thứ tự | Kho rỗng: `Kho sách đang trống.` |
| Menu | Lựa chọn (str) | Gọi chức năng 1-4; chọn 5 in `Đã đóng sổ kho. Hẹn gặp lại!` | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

Khi có lỗi, kho giữ nguyên.

## 2. Luồng chương trình

```text
books = make_books()
lặp:
    in menu, đọc choice
    nếu choice = "1": in từng sách, in dòng tổng
    nếu choice = "2": đọc mã, tìm trong kho
        có mã: đọc số lượng, kiểm tra, cộng dồn
        mã mới: đọc tên, giá, số lượng, kiểm tra, thêm vào cuối
    nếu choice = "3": đọc mã, số lượng
        kiểm tra mã, số lượng, số tồn; hợp lệ thì trừ tồn
    nếu choice = "4": sắp xếp bản sao theo số tồn giảm dần, in 3 sách đầu
    nếu choice = "5": in lời chào, thoát vòng lặp
    ngược lại: báo lựa chọn không hợp lệ
```

## 3. Top 3 và thứ tự của kho; bộ nhớ phụ

Không sắp xếp thẳng trên danh sách kho (`books.sort()`) vì sẽ đổi thứ tự của kho: lần xem kho sau sẽ sai thứ tự, và quy tắc "bằng nhau thì giữ thứ tự trong kho" cũng bị ảnh hưởng về sau.

Cách làm: `sorted()` tạo một list mới chứa n tham chiếu đến các đầu sách (không sao chép nội dung từng sách), rồi lấy 3 phần tử đầu.

Bộ nhớ phụ: O(n).

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| 1. Xem kho | O(n) | Duyệt kho để in và duyệt thêm một lần để tính tổng |
| 2. Nhập sách | O(n) | Tìm mã tuần tự; cộng dồn hoặc thêm cuối là O(1) |
| 3. Bán sách | O(n) | Tìm mã tuần tự; trừ tồn là O(1) |
| 4. Top 3 | O(n log n) | Sắp xếp n đầu sách |

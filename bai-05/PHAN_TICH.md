# Phân tích lỗi: thống kê thời lượng danh sách phát

## 1. 8:48 là bao nhiêu giây? Thiếu số giây của bài nào? Vòng lặp bắt đầu từ node nào?

- `8:48` tương ứng `8 * 60 + 48 = 528` giây.
- So với tổng đúng `743` giây thì thiếu `743 - 528 = 215` giây — chính xác là thời lượng của bài đầu tiên `"ZM001 - 215"`.
- Suy ra vòng lặp của `total_seconds` đã bắt đầu sai từ node thứ hai (`playlist.head.next`), bỏ sót node đầu tiên `playlist.head`.

## 2. Dòng khởi tạo current đã sửa; kết quả trên danh sách rỗng

Sửa dòng khởi tạo thành:

```python
current = playlist.head
```

Sau khi sửa, khi truyền vào danh sách rỗng (`playlist.head` là `None`), điều kiện `while current is not None:` sai ngay từ đầu và hàm trả về **`0`**, không còn văng lỗi `AttributeError`.

## 3. Kiểu dữ liệu đang được so sánh trong longest_song; vì sao "95" > "248" là True

- Hai giá trị `current.value.split(" - ")[1]` và `best.value.split(" - ")[1]` thuộc kiểu chuỗi (**`str`**), cụ thể là `"95"` và `"248"`.
- Trong Python, so sánh hai `str` là so sánh theo thứ tự từ điển từng ký tự từ trái sang phải. Vì ký tự đầu tiên `'9'` lớn hơn `'2'` (theo mã ASCII: 57 > 50), biểu thức `"95" > "248"` trả về `True` ngay lập tức mà không xét giá trị số.

## 4. Với "ZM001 - 95", "ZM002 - 1000" mã hiện tại chọn bài nào? Phép so sánh đúng

- Với mã hiện tại, khi xét `"ZM002 - 1000"`, phép so sánh chuỗi `"1000" > "95"` cho kết quả `False` (vì `'1' < '9'`), nên hàm chọn sai là **`"ZM001 - 95"`**.
- Phép so sánh đúng phải đổi phần giây sang số nguyên `int`:

```python
if int(current.value.split(" - ")[1]) > int(best.value.split(" - ")[1]):
```

## 5. Hai bài cùng số giây: giữ bài nào, vì sao

Sau khi sửa phép so sánh sang `int`, khi hai bài cùng số giây thì hàm giữ **bài đứng trước** (`best`). Lý do là điều kiện dùng dấu lớn hơn hẳn **`>`**: khi `current_seconds == best_seconds`, biểu thức so sánh là `False` nên `best` không bị thay thế bằng bài đứng sau.

## 6. Kiểm tra cần thêm để danh sách rỗng trả về None

Cần kiểm tra `playlist.head is None` ngay ở đầu hàm `longest_song` trước khi truy cập `.next` hay `.value`:

```python
if playlist.head is None:
    return None
```

## 7. Vì sao format_duration(185) ra 3:5; cách sửa

- `185 % 60 = 5`. Lệnh cũ `str(rest)` chuyển `5` thành chuỗi `"5"` chỉ có một chữ số rồi nối sau `":"`, tạo thành `"3:5"`.
- Cách sửa: định dạng số giây luôn đủ 2 chữ số (thêm số `0` ở đầu nếu nhỏ hơn `10`), ví dụ `return f"{minutes}:{rest:02d}"` (hoặc `str(rest).zfill(2)`).

## 8. Các hàm có làm đổi danh sách không? Big-O thời gian

- Ba hàm **không làm thay đổi danh sách phát**: chỉ dùng biến tạm `current` (và `best`) để đọc dữ liệu trong các node, giữ nguyên `head`, `tail`, `size` và mọi liên kết `.next`.
- Big-O thời gian:
  - `total_seconds`: **`O(n)`** (duyệt qua mỗi node đúng 1 lần, với `n` là số bài).
  - `longest_song`: **`O(n)`** (duyệt qua `n` node đúng 1 lần).
  - `format_duration`: **`O(1)`** (chỉ thực hiện vài phép chia lấy nguyên, chia dư và định dạng chuỗi).
- Bộ nhớ phụ của cả ba hàm đều là `O(1)`.

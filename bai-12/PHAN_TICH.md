# Phân tích và thiết kế: bỏ mọi bài của một ca sĩ

## 1. Input / Output

| Chức năng | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `add_song(code, title, artist)` | `code` (`str`), `title` (`str`), `artist` (`str`) | Chuỗi `"Đã thêm: <MÃ> - <Tên> - <Ca sĩ>"`, thêm node mới vào cuối trong `O(1)` (`size += 1`, cập nhật `tail`). | Bẫy 1 (dư khoảng trắng, chữ thường): `" zm002 "`, `" Mưa đêm "`, `" hoàng lan "` chuẩn hóa thành `"Đã thêm: ZM002 - Mưa đêm - Hoàng Lan"`. Bẫy 3/4: sau khi xóa cuối hoặc xóa sạch list, thêm lại vẫn nối đúng `head`/`tail`. |
| `count_by_artist(artist)` | `artist` (`str`) | Số nguyên (`int` >= `0`): số bài có ca sĩ khớp với `artist` sau chuẩn hóa (`strip().title()`). | Bẫy 1: `" HOÀNG LAN "` vẫn khớp `"Hoàng Lan"` (`3`). Ca sĩ không có hoặc list rỗng: trả `0`. |
| `remove_by_artist(artist)` | `artist` (`str`) | `"Đã bỏ <k> bài của <Ca sĩ>."` (gỡ tại chỗ trong 1 lượt `O(n)`, giữ nguyên thứ tự các bài còn lại, cập nhật `head`, `tail`, `size`). | Bẫy 1: chuẩn hóa tên ca sĩ trong thông báo. Bẫy 2: gỡ hết các bài trùng đứng liền nhau kể cả ở đầu (`head`). Bẫy 3: bỏ cuối thì lùi `tail` về node trước. Bẫy 4: bỏ sạch list thì `head = tail = None`, `size = 0`. Bẫy 5: không có bài nào (hoặc list rỗng) trả `"Không có bài nào của <Ca sĩ>."`. |
| `to_lines()` | Không có | `list[str]` đánh số từ `1`: `["1. <MÃ> - <Tên> - <Ca sĩ>", ...]`. | Bẫy 4 (list rỗng): trả về `["Danh sách phát đang trống."]`. |

## 2. Giải pháp cho remove_by_artist

- **Node cần giữ khi duyệt:** giữ con trỏ `current` trỏ vào node **đứng ngay trước** node đang cần kiểm tra (`current.next`). Nhờ có `current`, khi muốn gỡ `current.next` chỉ cần nối thẳng `current.next = current.next.next`.
- **Sau khi gỡ một node, con trỏ duyệt có bước tiếp không? Vì sao?** **Không.** Khi thực hiện `current.next = current.next.next`, một node mới phía sau vừa được kéo lên làm `current.next` mới. Nếu tiến `current = current.next` ngay, ta sẽ bỏ qua không kiểm tra node mới đó (gây sót bài nếu ca sĩ có nhiều bài đứng liền nhau). Chỉ khi `current.next` được **giữ lại** mới tiến `current = current.next`.
- **Cách xử lý các bài ở đầu danh sách:** chạy vòng `while self.head is not None and _artist_of(self.head) == target:` trước khi vào vòng chính để đẩy `self.head = self.head.next` liên tục cho tới khi hết bài của ca sĩ đó ở đầu (hoặc danh sách rỗng hẳn).
- **Nơi xác định lại `tail`:**
  - Nếu sau vòng gỡ đầu mà `self.head is None` (bỏ sạch toàn bộ danh sách): gán `self.tail = None`.
  - Ngược lại, khi vòng lặp chính kết thúc với `current.next is None`, `current` chính là node cuối cùng còn lại của danh sách, nên gán `self.tail = current`.

## 3. Chạy tay: bỏ các bài của Hoàng Lan trên ví dụ sáu bài

Danh sách ban đầu (`size = 6`): `ZM001(HL) -> ZM002(HL) -> ZM003(MK) -> ZM004(HL) -> ZM005(TA) -> ZM006(TA)`

| Bước | Con trỏ duyệt đang ở | Node đang xét | Gỡ hay giữ | Danh sách sau bước này |
|---|---|---|---|---|
| 1 | Vòng đầu (`head`) | `ZM001` (Hoàng Lan) | Gỡ `ZM001` (`head = ZM002`) | `ZM002 -> ZM003 -> ZM004 -> ZM005 -> ZM006` (`size=5`) |
| 2 | Vòng đầu (`head`) | `ZM002` (Hoàng Lan) | Gỡ `ZM002` (`head = ZM003`) | `ZM003 -> ZM004 -> ZM005 -> ZM006` (`size=4`) |
| 3 | Vòng đầu (`head`) | `ZM003` (Minh Khôi) | Giữ `ZM003` -> đặt `current = ZM003` | `ZM003 -> ZM004 -> ZM005 -> ZM006` (`size=4`) |
| 4 | `current = ZM003` | `current.next = ZM004` (Hoàng Lan) | Gỡ `ZM004`, **`current` đứng yên** | `ZM003 -> ZM005 -> ZM006` (`size=3`) |
| 5 | `current = ZM003` | `current.next = ZM005` (Thu An) | Giữ `ZM005` -> `current = ZM005` | `ZM003 -> ZM005 -> ZM006` (`size=3`) |
| 6 | `current = ZM005` | `current.next = ZM006` (Thu An) | Giữ `ZM006` -> `current = ZM006` | `ZM003 -> ZM005 -> ZM006` (`size=3`) |
| 7 | `current = ZM006` | `current.next = None` | Kết thúc, gán `tail = ZM006` | `ZM003 -> ZM005 -> ZM006` (`size=3`, trả `"Đã bỏ 3 bài của Hoàng Lan."`) |

## 4. Mã giả của remove_by_artist

```text
hàm remove_by_artist(artist):
    target = artist.strip().title()
    removed = 0

    while head != None và lay_ca_si(head) == target:
        head = head.next
        size -= 1
        removed += 1

    if head == None:
        tail = None
    else:
        current = head
        while current.next != None:
            if lay_ca_si(current.next) == target:
                current.next = current.next.next
                size -= 1
                removed += 1
            else:
                current = current.next
        tail = current

    if removed == 0:
        return "Không có bài nào của {target}."
    return "Đã bỏ {removed} bài của {target}."
```

## 5. Big-O thời gian (n là số bài)

| Chức năng | Big-O | Lý do |
|---|---|---|
| `add_song` | `O(1)` | Có sẵn con trỏ `tail`, chỉ tạo node mới rồi nối thẳng vào `tail.next` và cập nhật `tail`. |
| `count_by_artist` | `O(n)` | Duyệt qua toàn bộ `n` node đúng 1 lần để đếm. |
| `remove_by_artist` | `O(n)` | Mỗi node được xét tối đa 1 lần trong một lượt duyệt từ `head` đến cuối danh sách; thao tác gỡ chỉ đổi liên kết `.next` mất `O(1)`. |
| `to_lines` | `O(n)` | Duyệt qua `n` node một lần để ghép danh sách chuỗi hiển thị. |

Cách "tìm và bỏ một bài" lặp lại nhiều lần tốn **`O(n²)`**, vì nếu có `k` bài của ca sĩ cần bỏ (trường hợp xấu nhất `k` tỷ lệ với `n`, chẳng hạn `n` bài nằm ở cuối hoặc toàn bộ danh sách), mỗi lần đi tìm từ `head` mất tối đa `O(n)` bước; lặp lại `k` lần sẽ tốn `1 + 2 + ... + k` hoặc `k * n` bước $\rightarrow$ `O(n²)`, chậm hơn rất nhiều so với gỡ tất cả trong 1 lượt `O(n)`.

# Phân tích và thiết kế: sản phẩm đã xem gần đây

## 1. Input / Output

| Phương thức | Đầu vào | Trả về / tác dụng | Trong các bẫy |
|---|---|---|---|
| `RecentlyViewed(limit)` | `limit` (`int`, `>= 1`) | Khởi tạo `_items = deque(maxlen=limit)` rỗng | Bẫy 3 (`limit = 1`): chỉ giữ 1 sản phẩm vừa xem. Bẫy 5 (`0`, `-1`, `2.5`, `"3"`, `bool`): báo `ValueError("Giới hạn phải là số nguyên dương")` |
| `view(product)` | `product` (`str`) | Chuẩn hóa (`strip().upper()`), ghi vào đầu trái (mới nhất); nếu đầy tự bỏ cũ nhất ở đầu phải; trả `None` | Bẫy 1 (xem lại mã đã có): xóa vị trí cũ rồi đưa lên đầu trái, không trùng, độ dài không đổi. Bẫy 2 (`"sp01"`, `" SP01 "` -> `"SP01"`; `"   "`, `""` bị bỏ qua). Bẫy 5: 200.000 lượt với giới hạn 20 chạy dưới 2 giây |
| `items()` | Không có tham số | Trả về `list[str]` các mã sản phẩm theo thứ tự mới nhất trước | Khi rỗng hoặc sau `clear()` trả về `[]` |
| `set_limit(limit)`, `clear()` | `set_limit`: `limit` (`int >= 1`); `clear`: không có tham số | `set_limit`: đổi giới hạn, giữ lại tối đa `limit` mục mới nhất. `clear`: xóa sạch `_items`, giữ nguyên `maxlen` | Bẫy 4: giảm từ 4 xuống 2 giữ 2 mục mới nhất; tăng lên 3 giữ nguyên mục hiện có và cho phép dài tới 3. Bẫy 5: `limit` sai báo `ValueError("Giới hạn phải là số nguyên dương")` và giữ nguyên danh sách cũ |

## 2. Đầu nào là mới nhất; maxlen bỏ phía nào

- **Đầu chọn làm "mới nhất":** **Đầu trái** của `deque` (`self._items.appendleft(code)`). Nhờ đó `list(self._items)` trả thẳng danh sách "mới nhất trước" mà không cần đảo ngược.
- **Khi đầy, `maxlen` tự bỏ phần tử ở phía nào:** Khi `deque(maxlen=N)` đã đủ `N` phần tử và ta gọi `appendleft(code)` vào đầu trái, `deque` tự động loại bỏ phần tử ở **đầu đối diện (đầu phải)** trong `O(1)`. Vì đầu trái là mới nhất nên đầu phải chính xác là **sản phẩm cũ nhất** cần bỏ. *(Nếu thêm nhầm bằng `append` vào đầu phải khi đang quy ước đầu trái là mới nhất thì `maxlen` sẽ đẩy mất phần tử mới nhất ở đầu trái.)*

## 3. Các bước của view; chạy tay

**Các bước của `view(product)`:**
1. Chuẩn hóa mã: `code = product.strip().upper()`. Nếu `code == ""` thì dừng (bỏ qua).
2. Nếu `code` đã có trong `self._items`, gọi `self._items.remove(code)` để gỡ vị trí cũ ra (tránh trùng và giữ độ dài không đổi).
3. Gọi `self._items.appendleft(code)` để đưa `code` lên đầu trái (mới nhất); nếu `deque` đang đầy `maxlen`, sản phẩm cũ nhất ở đầu phải tự động bị loại bỏ.

**Chạy tay ví dụ mục 2.3 (`limit = 3`):**

| Lượt xem | Danh sách sau lượt (`items()`) |
|---|---|
| `view("SP01")` | `['SP01']` |
| `view("sp02")` | `['SP02', 'SP01']` |
| `view(" SP03 ")` | `['SP03', 'SP02', 'SP01']` |
| `view("SP04")` | `['SP04', 'SP03', 'SP02']` (`SP01` ở đầu phải bị tự động loại) |
| `view("SP02")` | `['SP02', 'SP04', 'SP03']` (`SP02` bị gỡ khỏi cuối rồi đưa lên đầu trái) |

## 4. set_limit

- Thuộc tính `maxlen` của `collections.deque` là chỉ đọc (không thể gán `self._items.maxlen = limit`).
- Do đó `set_limit(limit)` làm theo 3 bước:
  1. Kiểm tra `type(limit) is not int or limit < 1`; nếu sai thì báo `ValueError("Giới hạn phải là số nguyên dương")` ngay (danh sách hiện tại không bị ảnh hưởng).
  2. Lấy tối đa `limit` sản phẩm mới nhất nằm ở đầu trái: `kept_items = list(self._items)[:limit]`.
  3. Tạo `deque` mới với giới hạn mới: `self._items = deque(kept_items, maxlen=limit)`.
- *Lưu ý:* Không được viết `deque(self._items, maxlen=limit)` trực tiếp khi giảm `limit`, vì hàm tạo `deque` thêm từ trái sang phải nên nếu quá `maxlen` nó sẽ giữ `limit` phần tử **ở đầu phải (cũ nhất)** thay vì **ở đầu trái (mới nhất)**.

## 5. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| Giới hạn 3, xem `"A"`, `"B"`, `"C"`, `"D"` | `['D', 'C', 'B']` | `['D', 'C', 'B']` |
| Bẫy 1 (xem lại): giới hạn 3, xem `"A"`, `"B"`, `"C"`, `"A"` | `['A', 'C', 'B']` | `['A', 'C', 'B']` |
| Bẫy 2 (chuẩn hóa & rỗng): xem `"sp01"`, `" SP01 "`, `"   "`, `""` | `['SP01']` | `['SP01']` |
| Bẫy 3 (giới hạn 1): `RecentlyViewed(1)`, xem `"A"`, `"B"` | `['B']` | `['B']` |
| Bẫy 4 (đổi giới hạn): xem `"A".."D"` (`limit=4`), `set_limit(2)`, `set_limit(3)`, xem `"E"`, `"F"` | Sau `set_limit(2)`: `['D', 'C']`; cuối: `['F', 'E', 'D']` | `['D', 'C']`; cuối: `['F', 'E', 'D']` |
| Bẫy 5 (giới hạn sai): `RecentlyViewed(0)`, `RecentlyViewed(-1)`, `RecentlyViewed(2.5)`, `RecentlyViewed("3")`, `set_limit(0)` | Đều báo `ValueError("Giới hạn phải là số nguyên dương")` | Đều báo đúng `ValueError` |
| Bẫy 5 (tốc độ): `limit=20`, 200.000 lượt `view(f"SP{k % 50}")` | 2 mục đầu `['SP49', 'SP48']`, xong trong 2 giây | `['SP49', 'SP48']` (~0,22 giây) |

## 6. Độ phức tạp

Gọi `N = limit` là giới hạn số sản phẩm lưu trữ:

| Phương thức | Big-O thời gian | Ghi chú |
|---|---|---|
| `view(product)` | `O(N)` | Tìm và xóa mã trùng bằng `remove(code)` tối đa `N` phép so sánh; `appendleft(code)` và tự bỏ phần tử cũ nhất là `O(1)` |
| `items()` | `O(N)` | Tạo list mới từ tối đa `N` phần tử |
| `set_limit(limit)` | `O(N)` | Chép tối đa `min(len, limit)` phần tử sang `deque` mới |
| `clear()` | `O(N)` | Xóa tối đa `N` tham chiếu trong `deque` |

- **Kiểm tra "sản phẩm đã có" trên `deque` tốn bao nhiêu phép so sánh & vì sao test dùng `limit = 20` cho `200.000` lượt xem:**
  - `self._items.remove(code)` duyệt tuyến tính trên `deque`, tốn tối đa **`N` phép so sánh** (tối đa `20` phép khi `N = 20`).
  - Vì `N = 20` là hằng số nhỏ (đúng với mục "Đã xem gần đây" trên ứng dụng di động), `O(N)` thực tế chỉ là vài chục phép so sánh ở tầng C; `200.000` lượt xem chỉ tốn tối đa `4 triệu` phép so sánh nhỏ (chạy thực tế ~0,22 giây), hoàn toàn chấp nhận được.
- **So sánh với `list` và `insert(0, ...)`:**
  - Với `list`, mỗi lần `insert(0, code)` phải dịch toàn bộ `N` tham chiếu sang phải (`O(N)`), và phải tự kiểm tra `len > limit` rồi cắt/xóa phần tử cuối (nếu lưu ngược thì `pop(0)` cũng dịch `O(N)`).
  - Với `deque(maxlen=N)`, thao tác thêm ở đầu (`appendleft`) và tự loại cũ nhất ở cuối đều là **`O(1)`**, mã ngắn gọn và đúng tinh thần cấu trúc dữ liệu hai đầu như Lesson 04 khuyến nghị. *(Nếu tương lai `N` lên tới hàng chục nghìn thì mới cần kết hợp `dict`/`OrderedDict` để đạt `O(1)` tuyệt đối cho cả bước kiểm tra trùng.)*

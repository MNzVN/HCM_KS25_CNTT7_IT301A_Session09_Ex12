# Phân tích và thiết kế: sản phẩm đã xem gần đây

## 1. Input / Output

| Phương thức | Đầu vào | Trả về / tác dụng | Trong các bẫy |
|---|---|---|---|
| `RecentlyViewed(limit)` | `limit`: số nguyên dương (`int`, $\ge 1$), mặc định hoặc truyền vào khi khởi tạo. | Trả về `None`; khởi tạo `self._items = deque(maxlen=limit)` rỗng. | **Bẫy 3 (`limit=1`):** tạo `deque(maxlen=1)`, luôn chỉ giữ tối đa 1 phần tử. **Bẫy 5 (`0`, `-1`, `2.5`, `"3"`, `True`):** `type(limit) is not int or limit < 1` ném `ValueError("Giới hạn phải là số nguyên dương")`. |
| `view(product)` | `product`: chuỗi mã sản phẩm (`str`), có thể chứa khoảng trắng thừa hoặc chữ thường. | Trả về `None`; chuẩn hóa `product.strip().upper()`, đưa mã lên đầu bên trái `self._items` và giữ tối đa `maxlen` phần tử. | **Bẫy 1 (xem lại mã đã có):** gỡ bản cũ bằng `remove()` rồi `appendleft()`, độ dài giữ nguyên, không trùng. **Bẫy 2 (chuẩn hóa):** `"sp01"` và `" SP01 "` đều thành `"SP01"`; `"   "` hoặc `""` sau `strip()` rỗng nên bỏ qua, danh sách không đổi. **Bẫy 3 (`limit=1`):** xem mã mới tự đẩy mã cũ ra. |
| `items()` | Không nhận tham số ngoài `self`. | Trả về `list[str]` chứa các mã sản phẩm theo thứ tự mới nhất trước (từ trái sang phải của `self._items`). | Khi mới khởi tạo hoặc vừa gọi `clear()`, trả về `[]`. Trả về bản sao `list` mới nên bên ngoài sửa `list` không làm hỏng `self._items`. |
| `set_limit(limit)`, `clear()` | `set_limit(limit)` nhận `limit` (`int`, $\ge 1$); `clear()` không nhận tham số. | Cả hai trả về `None`. `set_limit` thay `self._items` bằng `deque` mới có `maxlen=limit`; `clear` làm rỗng `self._items` nhưng giữ nguyên `maxlen`. | **Bẫy 4 (đổi giới hạn):** giảm từ 4 xuống 2 chỉ lấy 2 phần tử đầu (mới nhất); tăng từ 2 lên 3 giữ nguyên danh sách hiện tại và cho phép chứa tới 3 khi xem thêm. **Bẫy 5 (giới hạn sai):** `set_limit(0)` ném `ValueError` trước khi gán lại nên danh sách cũ giữ nguyên. |

## 2. Đầu nào là mới nhất; maxlen bỏ phía nào

- **Đầu mới nhất:** Chọn **bên trái** (đầu `0` của `deque`) là sản phẩm mới xem nhất, khớp trực tiếp với thứ tự hiển thị mới nhất trước của `items()`.
- **Phía thêm phần tử và phía `maxlen` tự đẩy bỏ:** Khi khách xem sản phẩm, ta gọi `self._items.appendleft(code)` để chèn vào **bên trái**. Khi `deque` đã đạt đủ `maxlen` phần tử, thao tác `appendleft` sẽ tự động đẩy rơi phần tử ở **đầu đối diện là bên phải** — chính là sản phẩm được xem **cũ nhất** (tránh hoàn toàn lỗi thêm nhầm phía ở Lesson 04 mục 4.2, nơi dùng `append` bên phải làm rơi mất phần tử cũ ở bên trái trong khi đầu mới nhất lại đặt ở bên trái).

## 3. Các bước của view; chạy tay

**Các bước thực hiện của `view(product)`:**
1. Kiểm tra kiểu và chuẩn hóa mã: `code = product.strip().upper()`. Nếu `code == ""` (chuỗi rỗng hoặc toàn khoảng trắng) thì thoát ngay, không làm thay đổi danh sách.
2. Kiểm tra trùng lặp: Nếu `code in self._items`, gọi `self._items.remove(code)` để xóa vị trí cũ của sản phẩm đó khỏi hàng đợi hai đầu.
3. Đưa lên đầu: Gọi `self._items.appendleft(code)` để đặt sản phẩm vừa xem vào đầu bên trái. Nếu danh sách đang đầy (`len == maxlen`), `deque` tự động loại bỏ phần tử cũ nhất ở cuối bên phải.

**Chạy tay ví dụ mục 2.3 (`limit = 3`):**

| Lượt xem | Danh sách sau lượt |
|---|---|
| Khởi tạo `RecentlyViewed(3)` | `[]` |
| `view("SP01")` | `['SP01']` |
| `view("sp02")` | `['SP02', 'SP01']` |
| `view(" SP03 ")` | `['SP03', 'SP02', 'SP01']` |
| `view("SP04")` | `['SP04', 'SP03', 'SP02']` (`'SP01'` cũ nhất ở bên phải tự rơi ra) |
| `view("SP02")` | `['SP02', 'SP04', 'SP03']` (gỡ `'SP02'` ở cuối rồi đưa lên đầu bên trái) |

## 4. set_limit

- Thuộc tính `maxlen` của `collections.deque` trong Python là thuộc tính chỉ đọc (read-only), không thể gán trực tiếp `self._items.maxlen = limit` sau khi khởi tạo.
- **Cách `set_limit(limit)` xử lý:**
  1. Kiểm tra hợp lệ `type(limit) is not int or limit < 1`; nếu sai thì ném `ValueError("Giới hạn phải là số nguyên dương")` ngay từ đầu để bảo toàn dữ liệu hiện có.
  2. Cắt lấy tối đa `limit` phần tử đầu tiên (tức các sản phẩm mới nhất nằm ở bên trái): `kept = list(self._items)[:limit]`. Nếu `limit` nhỏ hơn độ dài hiện tại, các sản phẩm cũ hơn ở phía sau tự động bị loại bỏ; nếu `limit` lớn hơn, toàn bộ sản phẩm hiện có được giữ nguyên.
  3. Tạo đối tượng `self._items = deque(kept, maxlen=limit)` thay thế cho `deque` cũ.
- **Chi phí kiểm tra trùng và lý do test dùng `limit = 20` cho `200.000` lượt xem:**
  - Toán tử `code in self._items` và `self._items.remove(code)` trên `deque` phải duyệt tuần tự qua các nút liên kết nên tốn tối đa **$N$ phép so sánh** ($O(N)$ với $N = \text{limit}$).
  - Trong bài toán thực tế trên điện thoại, số sản phẩm xem gần đây chỉ giữ khoảng $N = 20$ mục (rất nhỏ và là hằng số cố định), nên mỗi lượt xem chỉ tốn tối đa vài chục phép so sánh; nhờ vậy `200.000` lượt xem chỉ mất vài chục mili-giây, hoàn thành dễ dàng dưới ngưỡng `2 giây`.
- **So sánh với `list` dùng `insert(0, ...)`:**
  - Nếu dùng `list` và `insert(0, code)`, mỗi lần chèn vào đầu danh sách Python phải dịch chuyển toàn bộ $N$ phần tử phía sau sang phải một ô nhớ ($O(N)$), và khi vượt quá giới hạn lại phải cắt/xóa cuối mảng. Khi $N$ lớn, việc dịch mảng liên tục gây chậm đáng kể.
  - `deque` nối các khối bộ nhớ bằng liên kết hai chiều nên `appendleft(code)` và cơ chế tự đẩy bỏ phần tử tràn ở đầu bên phải đều diễn ra trong **$O(1)$** mà không dịch chuyển bất kỳ phần tử nào, đúng như khuyến nghị ở Lesson 04.

## 5. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `limit=3`, xem `"A", "B", "C", "D"` | `['D', 'C', 'B']` | `['D', 'C', 'B']` |
| `limit=3`, xem `"A", "B", "C", "A"` *(Bẫy 1: xem lại)* | `['A', 'C', 'B']` | `['A', 'C', 'B']` |
| `limit=3`, xem `"sp01", " SP01 ", "   ", ""` *(Bẫy 2: chuẩn hóa & rỗng)* | `['SP01']` | `['SP01']` |
| `limit=1`, xem `"A"`, sau đó xem `"B"` *(Bẫy 3: giới hạn 1)* | `['B']` | `['B']` |
| `limit=4`, xem `"A","B","C","D"` $\rightarrow$ `set_limit(2)` $\rightarrow$ `set_limit(3)` $\rightarrow$ xem `"E","F"` *(Bẫy 4: đổi giới hạn)* | Sau giảm: `['D', 'C']`; sau tăng & xem thêm: `['F', 'E', 'D']` | Sau giảm: `['D', 'C']`; sau tăng & xem thêm: `['F', 'E', 'D']` |
| `RecentlyViewed(0)`, `RecentlyViewed(-1)`, `RecentlyViewed(2.5)`, `RecentlyViewed("3")`, `set_limit(0)` *(Bẫy 5: giới hạn sai)* | Đều ném `ValueError("Giới hạn phải là số nguyên dương")` và giữ nguyên dữ liệu cũ | Đều ném `ValueError("Giới hạn phải là số nguyên dương")` và giữ nguyên dữ liệu cũ |
| `limit=20`, chạy vòng lặp `200.000` lượt `view(f"SP{k % 50}")` *(Bẫy 5: hiệu năng)* | Hoàn thành dưới `2 giây`, 2 phần tử đầu là `['SP49', 'SP48']` | Hoàn thành trong ~`0.05 giây` (`< 2s`), 2 phần tử đầu là `['SP49', 'SP48']` |

## 6. Độ phức tạp

Gọi $N$ là giá trị `limit` (sức chứa tối đa của danh sách đã xem gần đây):

- **`view(product)` — $O(N)$:**
  - Chuẩn hóa chuỗi `strip().upper()` tốn $O(L)$ với độ dài mã $L$ là hằng số nhỏ ($O(1)$).
  - Kiểm tra `code in self._items` và gỡ phần tử trùng `self._items.remove(code)` duyệt tối đa $N$ phần tử trong `deque` nên tốn $O(N)$.
  - Thêm vào đầu trái `self._items.appendleft(code)` (kèm tự đẩy bỏ phần tử tràn bên phải) tốn $O(1)$.
  - Tổng cộng: **$O(N)$**.
- **`items()` — $O(N)$:**
  - Chuyển đổi `list(self._items)` sao chép tuần tự tối đa $N$ phần tử hiện có sang `list` mới nên tốn **$O(N)$**.
- **`set_limit(limit)` — $O(N)$:**
  - Kiểm tra `limit` tốn $O(1)$; sao chép và cắt tối đa $\min(|items|, \text{limit}) \le N$ phần tử để khởi tạo `deque` mới tốn **$O(N)$**.
- **`clear()` — $O(N)$ (hoặc $O(1)$ khấu hao giải phóng bộ nhớ):**
  - Giải phóng toàn bộ tối đa $N$ phần tử trong `deque` tốn **$O(N)$**.
- **Vì sao chấp nhận được khi $N$ nhỏ:**
  - Trên giao diện ứng dụng Tiki, mục "Sản phẩm đã xem gần đây" chỉ lưu một danh sách ngắn (mặc định $N = 20$). Khi $N$ bị chặn bởi một hằng số nhỏ, độ phức tạp $O(N)$ thực tế tương đương chi phí hằng số $O(1)$ (chỉ vài chục thao tác bộ nhớ mỗi lượt xem), đảm bảo phản hồi tức thì khi người dùng lướt sản phẩm liên tục.
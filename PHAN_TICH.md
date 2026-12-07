# Phân tích và thiết kế: hàng chờ đơn ở bếp trung tâm

## 1. Input / Output

| Thao tác | Đầu vào | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `KitchenQueue(capacity)` | `capacity`: `int`, ≥ 1 | Hàng rỗng có đúng `capacity` ô `None` | `0`, `-3`, `2.5`, `"3"`, `True`: `ValueError("Sức chứa phải là số nguyên dương")` |
| `enqueue(code)` | `code`: mã đơn (`str`) | `True`, đơn nằm ở cuối hàng | Bẫy 1, 3 (đầy): `False`, hàng giữ nguyên. Bẫy 2: `True`, đơn ghi vào ô trống ở đầu vùng |
| `dequeue()` | Không có | Mã đơn đứng đầu (`str`), đơn bị xóa khỏi hàng | Bẫy 1 (rỗng): `None`. Bẫy 2: vẫn trả đơn cũ trước, đơn mới sau. Bẫy 4: ô vừa lấy thành `None` |
| `peek()`, `size()`, `is_full()`, `to_list()` | Không có | Mã đơn đầu (`str`); số đơn (`int`); `bool`; `list` từ đầu tới cuối hàng | Rỗng: `None`; `0`; `False`; `[]`. Bẫy 2: `to_list()` theo thứ tự hàng, không theo thứ tự ô |

Bẫy 5 không đổi giá trị trả về; nó ràng buộc cách cài đặt: `_data` luôn có đúng `capacity` ô và không đơn nào bị dồn.

## 2. Thông tin cần lưu thêm; vùng lưu trữ qua từng bước của bẫy 2

Lưu thêm hai số nguyên:

- `_head`: ô của đơn đứng đầu hàng.
- `_size`: số đơn đang chờ.

Ô ghi đơn mới tính được từ hai số này nên không cần lưu riêng. Lấy đơn chỉ dời `_head` sang ô kế tiếp, các đơn còn lại nằm yên.

Không chỉ lưu ô đầu và ô cuối, vì khi hàng rỗng và khi hàng đầy hai chỉ số này trùng nhau, không phân biệt được. Có `_size` thì rỗng là `_size == 0`, đầy là `_size == capacity`.

Hàng 3 chỗ, thêm A, B, C, lấy 2 đơn, thêm D, E:

| Bước | _data | Đầu hàng | Số đơn |
|---|---|---|---|
| Ban đầu | `[None, None, None]` | ô 0 | 0 |
| Thêm A | `[A, None, None]` | ô 0 | 1 |
| Thêm B | `[A, B, None]` | ô 0 | 2 |
| Thêm C | `[A, B, C]` | ô 0 | 3 (đầy) |
| Lấy, trả A | `[None, B, C]` | ô 1 | 2 |
| Lấy, trả B | `[None, None, C]` | ô 2 | 1 |
| Thêm D, ghi ô (2 + 1) % 3 = 0 | `[D, None, C]` | ô 2 | 2 |
| Thêm E, ghi ô (2 + 2) % 3 = 1 | `[D, E, C]` | ô 2 | 3 (đầy) |

Đọc từ ô 2 rồi vòng về ô 0, ô 1 được `[C, D, E]`: đơn cũ trước, đơn mới sau.

## 3. Công thức ô ghi và ô đầu hàng

```text
ô ghi đơn mới          = (_head + _size) % capacity
ô đầu hàng sau khi lấy = (_head + 1) % capacity
ô của đơn thứ k        = (_head + k) % capacity     (k = 0 là đơn đầu, dùng trong to_list)
```

Các đơn nằm liền nhau từ `_head` và chiếm `_size` ô, nên ô trống kế tiếp cách `_head` đúng `_size` ô.

Phép `% capacity` tạo ra việc "quay về đầu vùng". Các ô đánh số 0 đến `capacity − 1`. Khi tổng còn nhỏ hơn `capacity`, phép chia lấy dư giữ nguyên nó; khi tổng bằng `capacity`, tức vừa vượt qua ô cuối, số dư là 0 nên quay về ô 0. Ví dụ với 3 ô: từ ô 1 sang (1 + 1) % 3 = 2, từ ô 2 sang (2 + 1) % 3 = 0.

Phải kiểm tra đầy trước khi ghi: khi `_size == capacity`, ô ghi tính ra trùng với `_head` và sẽ đè lên đơn đầu hàng.

## 4. So với list và pop(0)

`pop(0)` trên list có n đơn phải dịch n − 1 tham chiếu còn lại sang trái một ô.

| Trường hợp | Mỗi lần lấy | Tổng số tham chiếu phải dịch |
|---|---|---|
| `pop(0)`, hàng luôn đầy 50 đơn khi lấy, 200.000 lần | 49 | 200.000 × 49 = 9.800.000 |
| `pop(0)`, theo kịch bản chạy thử (có 41 đơn khi lấy, 199.960 lần) | 40 | 199.960 × 40 = 7.998.400 |
| Hàng vòng, cả hai trường hợp | 0 | 0 |

Với `pop(0)`, hàng càng dài thì mỗi lần lấy càng tốn, khớp với hiện tượng thiết bị chậm vào cuối ca. Hàng vòng tốn như nhau dù có 1 hay 50 đơn.

### Nếu sau này hàng tự mở rộng khi đầy

Phải chép theo **thứ tự hàng**, bắt đầu từ `_head` và vòng qua cuối vùng cũ, rồi đặt lại `_head = 0`:

```python
new_data = [None] * (2 * capacity)
for k in range(self._size):
    new_data[k] = self._data[(self._head + k) % capacity]   # capacity là sức chứa cũ
self._data = new_data
self._head = 0
```

Ví dụ `_data = [D, E, C]`, `_head = 2`, mở rộng lên 6 ô:

- Chép đúng: `[C, D, E, None, None, None]`, `_head = 0`, đọc ra C, D, E.
- Chép sai (giữ nguyên số ô như `_resize` của mảng động): `[D, E, C, None, None, None]`, `_head = 2`. Lúc này phép chia lấy dư theo 6 nên đọc các ô 2, 3, 4 ra C, None, None: mất D và E.

Lần mở rộng tốn O(n), nhưng nếu mở rộng gấp đôi thì `enqueue` vẫn là O(1) khấu hao.

## 5. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| Bẫy 1, đầy: hàng 2 chỗ, thêm A, B, C | `True, True, False`; hàng `[A, B]`; `is_full()` là `True` | `True, True, False`; `[A, B]`; `True` |
| Bẫy 1, rỗng: hàng 2 chỗ chưa có đơn, gọi `dequeue()`, `peek()`, `size()`, `to_list()` | `None`, `None`, `0`, `[]` | `None`, `None`, `0`, `[]` |
| Bẫy 2: hàng 3 chỗ, thêm A, B, C, lấy 2, thêm D, E | `_data = [D, E, C]`; `to_list()` là `[C, D, E]`; đầy | `[D, E, C]`; `[C, D, E]`; `True` |
| Bẫy 3: hàng 1 chỗ, lặp k = 0..4: thêm k, thêm 99, lấy | Mỗi vòng `True, False, k`; cuối cùng còn 0 đơn | `True, False, k` ở cả 5 vòng; còn 0 |
| Bẫy 4: hàng 3 chỗ, thêm A, B, C rồi lấy hết | Trả A, B, C; `_data = [None, None, None]` | A, B, C; `[None, None, None]` |
| Bẫy 5: hàng 50 chỗ, thêm 200.000 đơn, quá 40 đơn thì lấy 1 | Dưới 1 giây; đã nấu 199.960; còn 40 đơn 199960..199999; `_data` vẫn 50 ô | Khoảng 0,1 giây; 199.960; đúng 40 đơn đó; 50 ô |
| Sức chứa sai: `0`, `-3`, `2.5`, `"3"`, `True` | `ValueError("Sức chứa phải là số nguyên dương")` | `ValueError` đúng thông báo ở cả 5 giá trị |

`python hang_cho_vong.py` in đúng kịch bản của đề; `pytest -q` báo 8 passed.

## 6. Độ phức tạp

n là số đơn đang chờ, n ≤ capacity.

| Thao tác | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `enqueue(code)` | O(1) | O(1) |
| `dequeue()` | O(1) | O(1) |
| `peek()` | O(1) | O(1) |
| `size()` | O(1) | O(1) |
| `is_full()` | O(1) | O(1) |
| `to_list()` | O(n), tối đa O(capacity) | O(n) cho list trả về, tối đa O(capacity) |

Bản thân hàng chờ chiếm O(capacity): `capacity` ô được cấp một lần trong `__init__`, cộng hai số nguyên `_head` và `_size`. Sau đó vùng lưu trữ không được cấp thêm ô nào.

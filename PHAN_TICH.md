# Phân tích lỗi: lịch trực tài xế

## 1. Sơ đồ tham chiếu của `make_board(3)` (mã hiện tại)

Với `return [[]] * days`, list ngoài có `3` ô (`board[0]`, `board[1]`, `board[2]`), nhưng cả `3` ô đều trỏ tới **cùng một list con duy nhất** trong bộ nhớ:

```text
board ──► [  •  |  •  |  •  ]
             │     │     │
             └───►─┴───►─┴──► [ ]  (chỉ có 1 list con)
```

Kiểm chứng bằng `is`:

```python
board = [[]] * 3
print(board[0] is board[1])  # True
```

Do `board[0]` và `board[1]` là cùng một đối tượng `list`, khi thêm `"An"` vào `board[0]`, cả `board[1]` và `board[2]` đều thấy `"An"`.

## 2. `make_board` sau khi sửa; kiểm chứng bằng `is`

```python
def make_board(days):
    return [[] for _ in range(days)]
```

List comprehension tạo một `list` rỗng mới ở mỗi lần lặp của `range(days)`, nên lịch `3` ngày có `3` list con độc lập.

Kiểm chứng lại bằng `is`:

```python
board = make_board(3)
print(board[0] is board[1])  # False
```

## 3. Chạy tay `remove_absent`

Gọi `remove_absent(["An", "Bình", "Chi", "Dũng", "Em"], ["Bình", "Chi"])` trên mã hiện tại:

| Lượt | Chỉ số đang xét | Tên đang xét | List sau lượt |
|---|---|---|---|
| 1 | `0` | `"An"` | `["An", "Bình", "Chi", "Dũng", "Em"]` |
| 2 | `1` | `"Bình"` (bị xóa, phần sau dồn trái) | `["An", "Chi", "Dũng", "Em"]` |
| 3 | `2` | `"Dũng"` (`"Chi"` ở chỉ số `1` bị nhảy qua) | `["An", "Chi", "Dũng", "Em"]` |
| 4 | `3` | `"Em"` | `["An", "Chi", "Dũng", "Em"]` |

**Vì sao Chi bị bỏ qua:** Khi xóa `"Bình"` tại chỉ số `1`, các phần tử đứng sau bị dồn sang trái một vị trí khiến `"Chi"` chuyển từ chỉ số `2` xuống chỉ số `1`. Tuy nhiên, bộ đếm của vòng lặp `for` vẫn tiến lên chỉ số `2` ở lượt kế tiếp nên xét nhầm `"Dũng"` và bỏ qua `"Chi"`.

## 4. Danh sách có tên trùng

Với `drivers = ["An", "An", "Bình", "An"]` và `absent = ["An"]` trên mã hiện tại:
- Lượt 1 (`i = 0`, `"An"`): xóa `"An"` đầu tiên -> `["An", "Bình", "An"]`.
- Lượt 2 (`i = 1`, `"Bình"` — bỏ sót `"An"` đang ở chỉ số `0`): giữ nguyên -> `["An", "Bình", "An"]`.
- Lượt 3 (`i = 2`, `"An"`): `drivers.remove("An")` xóa **lần khớp đầu tiên** (ở chỉ số `0`) -> `["Bình", "An"]`.
- Kết thúc vòng lặp vì `i = 3 >= 2`. Kết quả bị sai thành **`["Bình", "An"]`** (vẫn còn sót `"An"`).

## 5. `remove_absent` sau khi sửa; kiểm chứng sửa tại chỗ; Big-O

```python
def remove_absent(drivers, absent):
    absent_set = set(absent)
    drivers[:] = [name for name in drivers if name not in absent_set]
```

**Kiểm chứng sửa tại chỗ bằng `is`:**

```python
drivers = ["An", "Bình", "Chi", "Dũng", "Em"]
ref = drivers
remove_absent(drivers, ["Bình", "Chi"])
print(drivers is ref)  # True (vẫn là chính list ban đầu, chỉ thay nội dung bên trong)
```

**Big-O:** Với $n = \text{len}(drivers)$ và $m = \text{len}(absent)$, việc chuyển `absent` sang `set` tốn $O(m)$, duyệt lọc các phần tử còn lại và gán vào `drivers[:]` tốn $O(n)$ (do tra cứu trong `set` là $O(1)$ trung bình). Tổng thời gian là **$O(n + m)$**, tránh được $O(n^2)$ của `remove()` trong vòng lặp.

## 6. Bộ dữ liệu thử

| Dữ liệu `(drivers, absent)` | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| `(["An", "Bình", "Chi", "Dũng", "Em"], ["Bình", "Chi"])` | `["An", "Dũng", "Em"]` | `["An", "Dũng", "Em"]` |
| `(["An", "An", "Bình", "An"], ["An"])` | `["Bình"]` | `["Bình"]` |
| `(["An", "Bình", "Chi"], [])` | `["An", "Bình", "Chi"]` | `["An", "Bình", "Chi"]` |
| `(["An", "Bình"], ["An", "Bình"])` | `[]` | `[]` |

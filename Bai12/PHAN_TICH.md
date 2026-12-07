# Phân tích và thiết kế: dọn danh sách đơn tại chỗ

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `remove_cancelled` | `orders`: `list` các bộ `(mã, trạng thái)` | `int`: số đơn đã hủy bị xóa; `orders` được sửa tại chỗ, giữ nguyên thứ tự đơn còn lại | - Không có đơn hủy: trả `0`, giữ nguyên `orders`<br>- Toàn bộ hủy: trả `len(orders)`, `orders` thành `[]`<br>- List rỗng `[]`: trả `0`, `orders` vẫn `[]` |
| `keep_last` | `orders`: `list` các đơn; `k`: `int` (số đơn cuối muốn giữ) | `int`: số đơn cũ đã bỏ; `orders` được sửa tại chỗ chỉ còn `k` đơn cuối theo đúng thứ tự | - `k >= len(orders)`: trả `0`, giữ nguyên `orders`<br>- `k == 0` hoặc `k < 0`: trả `len(orders)`, `orders` thành `[]`<br>- List rỗng `[]`: trả `0`, `orders` vẫn `[]` |
| `cleanup_message` | `orders`: `list` các bộ `(mã, trạng thái)`; `k`: `int` | `str`: `"Đã xóa <x> đơn hủy, bỏ <y> đơn cũ, còn <z> đơn."` | - Vẫn thực hiện đủ 2 bước dọn tại chỗ rồi trả chuỗi thông báo với số lượng tương ứng ở từng trường hợp biên |

## 2. Bản cũ: vì sao bỏ sót, số tham chiếu phải dịch

- **Vì sao bỏ sót đơn hủy đứng liền nhau?** Khi duyệt vòng lặp `for` từ trái sang phải trên `orders` và gọi `orders.remove(item)` khi gặp đơn hủy:
  1. `orders.remove(item)` xóa phần tử đầu tiên khớp giá trị và dồn mọi phần tử phía sau sang trái 1 vị trí.
  2. Ở lần lặp kế tiếp, chỉ số vòng lặp tăng thêm `1`, vô tình **nhảy qua** phần tử vừa được dồn tới vị trí hiện tại. Nếu phần tử bị dồn tới cũng là đơn hủy (như `GF2` và `GF3` đứng liền nhau), nó sẽ bị bỏ sót.
- **Số tham chiếu phải dịch:** Mỗi lần `remove` ở vị trí có `m` phần tử phía sau phải dịch `m` tham chiếu (xấu nhất là `n - 1` tham chiếu nếu xóa ở đầu). Nếu có `c` đơn hủy và mỗi lần dồn trung bình n/2 phần tử, tổng tham chiếu phải dịch vào khoảng Θ(c · n), lên tới Θ(n²) khi nhiều đơn bị hủy trên danh sách lớn (ví dụ 200.000 đơn).

## 3. Cách dọn một lượt; chạy tay ví dụ

- **Ý tưởng dọn một lượt tại chỗ cho `remove_cancelled`:** Dùng hai con trỏ/chỉ số `read` (duyệt qua từng phần tử một lần) và `write` (vị trí ghi phần tử hợp lệ tiếp theo, khởi tạo bằng `0`).
  - Với mỗi phần tử `item` khi duyệt qua `orders`: nếu `not is_cancelled(item[1])`, gán `orders[write] = item` và tăng `write += 1`; nếu đã hủy thì bỏ qua (không ghi).
  - Sau khi hết vòng lặp, số đơn bị xóa là `len(orders) - write`, và cắt bỏ phần dư phía sau bằng `del orders[write:]`.
- **Chạy tay trên ví dụ ban đầu** (`7` đơn: `0:GF1(DONE)`, `1:GF2(CANCELLED)`, `2:GF3( cancelled )`, `3:GF4(DONE)`, `4:GF5(PENDING)`, `5:GF6(Cancelled)`, `6:GF7(DONE)`):

| Bước | Chỉ số đọc | Chỉ số ghi | List |
|---|---|---|---|
| Khởi tạo | — | `0` | `[GF1, GF2, GF3, GF4, GF5, GF6, GF7]` |
| 1 (`GF1`, giữ) | `0` | `0 -> 1` | `[GF1, GF2, GF3, GF4, GF5, GF6, GF7]` |
| 2 (`GF2`, hủy) | `1` | `1` | `[GF1, GF2, GF3, GF4, GF5, GF6, GF7]` |
| 3 (`GF3`, hủy) | `2` | `1` | `[GF1, GF2, GF3, GF4, GF5, GF6, GF7]` |
| 4 (`GF4`, giữ) | `3` | `1 -> 2` | `[GF1, GF4, GF3, GF4, GF5, GF6, GF7]` |
| 5 (`GF5`, giữ) | `4` | `2 -> 3` | `[GF1, GF4, GF5, GF4, GF5, GF6, GF7]` |
| 6 (`GF6`, hủy) | `5` | `3` | `[GF1, GF4, GF5, GF4, GF5, GF6, GF7]` |
| 7 (`GF7`, giữ) | `6` | `3 -> 4` | `[GF1, GF4, GF5, GF7, GF5, GF6, GF7]` |
| Cắt đuôi `del orders[4:]` | — | `4` | `[GF1, GF4, GF5, GF7]` (trả về `7 - 4 = 3`) |

## 4. keep_last có ghi đè không

- **Có ghi đè lên các phần tử cũ ở đầu list, nhưng KHÔNG ghi đè lên các đơn chưa kịp dời trong `k` đơn cuối.**
- **Giải thích:** Gọi `n = len(orders)` và xét trường hợp `0 < k < n`, đặt `start = n - k`. Khi dời từ trái sang phải với `idx` từ `0` đến `k - 1`, ta gán `orders[idx] = orders[start + idx]`. Vì `start > 0`, với mọi `idx` hợp lệ ta luôn có `start + idx > idx`, nên nguồn đọc `orders[start + idx]` nằm ở phía bên phải vị trí đích `idx` và chưa từng bị ghi đè trước khi được đọc. Sau vòng lặp, `del orders[k:]` xóa phần đuôi dư thừa.

## 5. Đề xuất list comprehension, cắt đuôi và bộ dữ liệu thử

- **Về `orders = [o for o in orders if not is_cancelled(o[1])]`:** Cách này **không** đáp ứng yêu cầu sửa tại chỗ bên trong hàm. Gán `orders = ...` chỉ gán lại biến tham chiếu cục bộ `orders` trỏ tới một list mới tạo; biến `orders` (hoặc `same`) ở bên ngoài hàm vẫn trỏ tới list cũ ban đầu (`same is orders` sẽ là `False` nếu gán lại trực tiếp biến tham chiếu bên ngoài hoặc không sửa đúng list gốc).
- **Về chi phí cắt đuôi `del orders[write:]` / `del orders[k:]`:** Trong CPython `list`, xóa một lát cắt ở cuối list (`del lst[m:]`) chỉ cần giảm `Py_SIZE` và giảm tham chiếu (`Py_DECREF`) cho `n - m` phần tử ở đuôi mà không phải dồn dịch phần tử nào. Thao tác này tốn tối đa O(n) bước, bằng bậc với vòng lặp duyệt trước đó nên không làm thay đổi độ phức tạp thời gian tổng thể của hàm.

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `remove_cancelled([])` (list rỗng) | `0`, list `[]` | `0`, list `[]` |
| `remove_cancelled([("A", "DONE"), ("B", "PENDING")])` (không có đơn hủy) | `0`, list `[("A", "DONE"), ("B", "PENDING")]` | `0`, list `[("A", "DONE"), ("B", "PENDING")]` |
| `remove_cancelled([("A", "CANCELLED"), ("B", " cancelled ")])` (toàn bộ hủy / liền nhau) | `2`, list `[]` | `2`, list `[]` |
| `keep_last([1, 2, 3], 5)` (`k > n`) | `0`, list `[1, 2, 3]` | `0`, list `[1, 2, 3]` |
| `keep_last([1, 2, 3], 0)` (`k == 0`) | `3`, list `[]` | `3`, list `[]` |
| `keep_last([1, 2, 3], -4)` (`k < 0`) | `3`, list `[]` | `3`, list `[]` |

## 6. Độ phức tạp

| Cách | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Bản cũ | O(n²) | O(1) |
| `remove_cancelled` | O(n) | O(1) |
| `keep_last` | O(n) | O(1) |

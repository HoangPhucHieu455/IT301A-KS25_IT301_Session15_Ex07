# Phân tích lỗi: bảng Flash Sale

## 1. Chạy tay thêm 89

Chạy tay mã hiện tại (`while j > 0 and board[j] >= price:`, cuối hàm `return j`) khi thêm `price = 89` vào `board = [49, 79, 99, 99, 149]`:
- Trước vòng lặp: `board.append(89)` → `board = [49, 79, 99, 99, 149, 89]`, `j = len(board) - 2 = 4`.

| j | So sánh | Dịch? | board |
|---|---|---|---|
| `4` | `4 > 0` và `board[4] = 149 >= 89` (`True`) | Có (`board[5] = 149`, `j -> 3`) | `[49, 79, 99, 99, 149, 149]` |
| `3` | `3 > 0` và `board[3] = 99 >= 89` (`True`) | Có (`board[4] = 99`, `j -> 2`) | `[49, 79, 99, 99, 99, 149]` |
| `2` | `2 > 0` và `board[2] = 99 >= 89` (`True`) | Có (`board[3] = 99`, `j -> 1`) | `[49, 79, 99, 99, 99, 149]` |
| `1` | `1 > 0` và `board[1] = 79 >= 89` (`False`) | Không — thoát vòng `while` tại `j = 1` | `[49, 79, 99, 99, 99, 149]` |

- Đặt giá mới: `board[j + 1] = board[2] = 89` → `board = [49, 79, 89, 99, 99, 149]` (mảng đúng).
- Giá trị trả về: `return j` trả về **`1`** (ô chứa `79` ngay trước món mới, sai so với vị trí thật của `89` là **`2`**).

## 2. Thêm 29

Chạy tay mã hiện tại khi thêm `price = 29` vào `[49, 79, 89, 99, 99, 99, 149]`:
- Sau `append(29)` (`len = 8`), `j` bắt đầu từ `6` và lần lượt dịch các phần tử ở `j = 6, 5, 4, 3, 2, 1` sang phải (lúc này `board[1]` và `board[2]` cùng chứa `79`, còn `board[0]` vẫn là `49`, `j` giảm xuống **`0`**).
- Khi **`j = 0`**: điều kiện đầu của vòng lặp `while j > 0 and ...` kiểm tra `0 > 0` ra **`False`**, nên vòng dịch **dừng ngay tại `j = 0` mà không bao giờ xét và dịch phần tử `board[0] = 49`**!
- Sau vòng lặp, lệnh `board[j + 1] = price` ghi `board[1] = 29`, khiến `29` bị kẹt ở vị trí thứ hai sau `49` (`[49, 29, 79, ...]`), làm hỏng thứ tự tăng dần của bảng. Để xét được cả ô `0`, điều kiện phải là **`j >= 0`**.

## 3. Thêm 99 khi đã có hai món 99

- Trên bảng `[49, 79, 89, 99, 99, 149]` (hai món `99` cũ đang ở chỉ số `3` và `4`):
  - **Mã hiện tại:** Dịch cả `149` lẫn hai món `99` cũ sang phải và đặt món `99` mới vào **vị trí `3`** (trước hai món `99` cũ; rồi còn trả sai `j = 2`).
  - **Theo quy tắc của đề:** Món mới phải đứng **sau** mọi món cùng giá đã đăng trước → hai món `99` cũ giữ nguyên ở chỉ số `3, 4` và món `99` mới phải nằm ở **vị trí `5`**.
  - **Dòng gây khác biệt:** Điều kiện `board[j] >= price` ở dòng `while` — dấu `>=` dịch luôn các món bằng giá; phải sửa thành **`board[j] > price`** để chỉ dịch các món đắt hơn nghiêm ngặt.

## 4. Lỗi vị trí trả về

- Dòng làm vị trí trả về sai là dòng cuối hàm: **`return j`** (trong khi ngay dòng trên vừa đặt món mới vào ô **`board[j + 1] = price`**!). Vị trí thật của món mới luôn là **`j + 1`**.
- **Vì sao bảng trống trả về `-1`:** Khi `board = []`, sau `board.append(59)` thì `len(board) = 1`, nên `j = len(board) - 2 = 1 - 2 = -1`. Vòng `while` không chạy, `board[-1 + 1] = board[0] = 59` đặt đúng vào ô `0`, nhưng `return j` lại trả về giá trị của `j` là **`-1`** thay vì `j + 1 = 0`.

## 5. Danh sách lỗi và dữ liệu làm lộ

Có tất cả **3 lỗi độc lập** trong `insert_sorted`:

| Lỗi | Dòng | Dữ liệu nhỏ nhất làm lộ |
|---|---|---|
| **1. Bỏ sót ô đầu `0` (`j > 0` thay vì `j >= 0`)** | `while j > 0 and ...` (dòng 6) | `board = [49], price = 29` → ra `[49, 29]` (không xếp được món rẻ nhất lên ô `0`) |
| **2. Dịch cả món cùng giá (`>=` thay vì `>`)** | `... and board[j] >= price:` (dòng 6) | `board = [49, 99], price = 99` (hoặc `board = [99], price = 99` sau khi sửa `j >= 0`) → món `99` mới nhảy lên trước món `99` cũ |
| **3. Trả lệch chỉ số đi 1 (`return j` thay vì `return j + 1`)** | `return j` (dòng 10) | `board = [], price = 59` → trả về vị trí `-1` thay vì `0` |

## 6. Số phép so sánh khi thêm một món

Sau khi sửa (`while j >= 0 and board[j] > price:`), xét bảng đang có sẵn `n` món (`n >= 1`; riêng `n = 0` tốn `0` phép so sánh phần tử):
- **Ít nhất (Trường hợp tốt nhất):** **`1` phép so sánh** (`O(1)`) — xảy ra khi giá món mới **lớn hơn hoặc bằng món đắt nhất bảng** (`price >= board[n - 1]`). Vòng lặp chỉ so `board[n - 1] > price` một lần duy nhất (`False`) rồi dừng ngay, không phải dịch phần tử nào.
- **Nhiều nhất (Trường hợp xấu nhất):** **`n` phép so sánh** (`O(n)`) — xảy ra khi giá món mới **rẻ hơn tất cả `n` món đang có** (`price < board[0]`). Vòng lặp phải so và dịch toàn bộ `n` phần tử từ `j = n - 1` lùi về `j = 0` trước khi dừng tại `j = -1`.

## 7. So với xếp lại cả bảng

Khi bảng `n` món đã xếp tăng dần sẵn, nếu thêm `price` vào cuối (thành `n + 1` món) rồi gọi lại toàn bộ hàm **Insertion sort** từ `i = 1` đến `n`:
- Insertion sort phải chạy qua `n - 1` lượt đầu (`i = 1 .. n - 1`) trên đoạn `n` món cũ vốn đã có thứ tự, tốn không công thêm **`n - 1` phép so sánh thừa** trước khi đến lượt cuối `i = n` mới thật sự chèn món mới.
- Ngược lại, `insert_sorted` chỉ thực hiện **đúng lượt cuối cùng** (`i = n`): tiết kiệm được cố định `n - 1` phép so sánh mỗi lần đăng món. Đặc biệt khi shop đăng món giá cao ở cuối bảng, `insert_sorted` chỉ mất **`1` phép so sánh (`O(1)`)**, còn gọi lại cả Insertion sort vẫn luôn mất **`n` phép so sánh (`O(n)`)**.

## 8. Bộ dữ liệu thử

| Dữ liệu | board và vị trí mong đợi | Kết quả sau khi sửa |
|---|---|---|
| **Bảng trống:** `board = [], price = 59` | Vị trí `0`, `board = [59]` | Vị trí `0`, `board = [59]` (Đạt) |
| **Giá rẻ nhất:** `board = [49, 79, 99], price = 29` | Vị trí `0`, `board = [29, 49, 79, 99]` | Vị trí `0`, `board = [29, 49, 79, 99]` (Đạt) |
| **Giá đắt nhất:** `board = [49, 79, 99], price = 199` | Vị trí `3`, `board = [49, 79, 99, 199]` | Vị trí `3`, `board = [49, 79, 99, 199]` (Đạt) |
| **Giá trùng:** `board = [49, 99, 99, 149], price = 99` (kiểm tra đứng sau hai món `99` cũ) | Vị trí `3`, `board = [49, 99, 99, 99, 149]` | Vị trí `3`, `board = [49, 99, 99, 99, 149]` (Đạt) |
| **Giá ở giữa:** `board = [49, 79, 99, 149], price = 89` | Vị trí `2`, `board = [49, 79, 89, 99, 149]` | Vị trí `2`, `board = [49, 79, 89, 99, 149]` (Đạt) |

# Phân tích và thiết kế: giảm giá hàng loạt

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về / báo lỗi trong các bẫy |
|---|---|---|---|
| `discounted_price(price, percent)` | `price: int`, `percent: int` (1..90) | `int`: giá sau giảm làm tròn xuống đến nghìn đồng, tối thiểu `1000` | - Bẫy 1 (`percent` là `0`, `91`, `95`, `-5`): ném `ValueError("Phần trăm giảm phải từ 1 đến 90.")`<br>- Bẫy 2 (`99000, 15`): làm tròn xuống `84000` (không làm tròn gần nhất)<br>- Bẫy 3 (`1500, 15` -> `1275` -> `1000`, hoặc nếu ra `0`): nâng lên giá sàn `1000` |
| `apply_discount_in_place(prices, percent)` | `prices: list[int]`, `percent: int` | `None` (sửa trực tiếp các phần tử trong list `prices`) | - Bẫy 1 (`percent` ngoài 1..90): ném `ValueError` ngay ở phần tử đầu tiên (nếu `prices` không rỗng)<br>- Bẫy 5: luôn trả về `None` (không gán `prices = apply_discount_in_place(...)`); với `[]` thì không làm gì và trả về `None` |
| `discounted_copy(prices, percent)` | `prices: list[int]`, `percent: int` | `list[int]`: list mới cùng thứ tự chứa giá sau giảm | - Bẫy 1 (`percent` ngoài 1..90): ném `ValueError` (với `prices` không rỗng)<br>- Bẫy 4: list `prices` gốc giữ nguyên không đổi<br>- Bẫy 5 (`[]`): trả về `[]` |
| `total_after_discount(prices, percent)` | `prices: list[int]`, `percent: int` | `int`: tổng giá sau giảm của mọi sản phẩm | - Bẫy 1 (`percent` ngoài 1..90): ném `ValueError` (với `prices` không rỗng)<br>- Bẫy 5 (`[]`): trả về `0` |

## 2. Công thức làm tròn xuống đến nghìn đồng

- Chỉ dùng phép tính số nguyên:
  - Bước 1 (tính và làm tròn xuống đến hàng nghìn): `rounded = ((price * (100 - percent)) // 100000) * 1000`
    *(tương đương `(price * (100 - percent) // 100 // 1000) * 1000`)*
  - Bước 2 (áp dụng giá sàn 1.000đ): `final_price = max(1000, rounded)`

| Giá gốc | Giảm 15% (chính xác) | Phép tính số nguyên | Sau làm tròn (có giá sàn) |
|---|---|---|---|
| 259.000 | 220.150 | `(259000 * 85 // 100000) * 1000 = 220 * 1000` | 220.000 |
| 99.000 | 84.150 | `(99000 * 85 // 100000) * 1000 = 84 * 1000` | 84.000 |
| 1.500 | 1.275 | `(1500 * 85 // 100000) * 1000 = 1 * 1000` | 1.000 |

## 3. Hình các list trong bộ nhớ sau mỗi hàm

Giả sử ban đầu `prices` trỏ tới list `[259000, 99000, 1490000, 1500]`:

- **Sau `apply_discount_in_place(prices, 15)` (chỉ có 1 list trong bộ nhớ):**
```text
prices ──▶ [220000, 84000, 1266000, 1000]   (sửa trực tiếp trên list cũ)
(hàm trả về None)
```

- **Sau `preview = discounted_copy(prices, 15)` (có 2 list trong bộ nhớ):**
```text
prices  ──▶ [259000, 99000, 1490000, 1500]  (list gốc giữ nguyên)
preview ──▶ [220000, 84000, 1266000, 1000]  (list mới tạo)
```

- **Sau `total = total_after_discount(prices, 15)` (chỉ có 1 list trong bộ nhớ):**
```text
prices ──▶ [259000, 99000, 1490000, 1500]   (list gốc giữ nguyên)
total  ──▶ 1571000                          (chỉ là 1 số nguyên, không có list mới)
```

## 4. Độ phức tạp

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `discounted_price` | O(1) | O(1) |
| `apply_discount_in_place` | O(n) | O(1) (sửa trực tiếp trên `prices`) |
| `discounted_copy` | O(n) | O(n) (tạo thêm list mới gồm `n` phần tử) |
| `total_after_discount` | O(n) | O(1) (chỉ dùng một biến cộng dồn `total`) |

- Với gian hàng `200.000` sản phẩm, hàm **`discounted_copy`** tạo thêm `200.000` phần tử trong bộ nhớ. Hai hàm `apply_discount_in_place` và `total_after_discount` không tạo thêm phần tử list nào.
- **Vì sao màn hình "Áp dụng" không dùng `discounted_copy` rồi gán đè:**
  1. Nếu gọi `discounted_copy`, hệ thống phải cấp phát thêm một list mới `200.000` phần tử (tốn bộ nhớ phụ `O(n)` thay vì `O(1)`), gây tốn RAM không cần thiết với gian hàng lớn.
  2. Phép gán lại biến cục bộ `prices = discounted_copy(...)` bên trong hàm chỉ làm biến cục bộ trỏ sang list mới chứ không thay đổi list gốc bên ngoài, nên danh sách giá mà các thành phần khác đang tham chiếu tới sẽ không được cập nhật.

## 5. Số lần kiểm tra `percent`; list có bị giảm giá dở dang không

- Với gian hàng `200.000` sản phẩm, vì `discounted_copy` gọi `discounted_price` một lần cho mỗi sản phẩm nên phép kiểm tra `percent` ở đầu `discounted_price` chạy đúng **200.000 lần**.
- Việc kiểm tra này **không làm đổi Big-O**: mỗi lần kiểm tra chỉ gồm 2 phép so sánh tốn `O(1)`, lặp `n` lần vẫn là `O(n)`.
- Nếu `percent` sai (ví dụ `95`), hàm `apply_discount_in_place` **không** để lại list bị giảm giá một nửa: ngay ở vòng lặp đầu tiên (`i = 0`), Python phải thực thi vế phải `discounted_price(prices[0], percent)` trước khi gán giá trị vào `prices[0]`. Hàm `discounted_price` kiểm tra `percent` ngay dòng đầu và ném ra `ValueError` trước khi có bất kỳ phép gán nào diễn ra, nên toàn bộ list `prices` vẫn còn nguyên vẹn.

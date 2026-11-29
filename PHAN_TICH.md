# Phân tích lỗi: đếm số bước trong báo cáo doanh thu

## 1. Các dòng lệnh của `total_revenue` và số lần chạy

Với `n` đơn hàng, các dòng được tính bước như sau:

| Dòng lệnh | Số lần chạy với `n` đơn |
|---|---:|
| `total = 0` | 1 lần |
| `total += order["amount"]` | `n` lần |
| `return total, steps` | 1 lần |

Tổng số bước là:

`f(n) = 1 + n + 1 = n + 2`.

Trong mã cũ, `steps += 1` nằm sau vòng lặp nên chỉ được thực hiện đúng 1 lần, bất kể có 10 hay 1.000 đơn. Vì vậy, hàm luôn trả về 1 bước; biến `steps` chưa ghi nhận dòng khởi tạo `total = 0` và dòng cộng tiền trong từng lượt lặp. Lần tăng duy nhất này chỉ đang được dùng để đại diện cho bước `return`.

## 2. Vị trí đúng của `steps += 1`

Cần tăng `steps` ngay sau dòng `total = 0` để ghi nhận bước khởi tạo, và đặt một lần bên trong vòng lặp, ngay sau `total += order["amount"]`, để ghi nhận mỗi lần cộng tiền. Giữ một lần tăng sau vòng lặp để ghi nhận `return`. Các dòng cập nhật `steps` chỉ là công cụ đếm nên bản thân chúng không được tính.

## 3. Số bước của `count_big_orders`: `f(n, k)`

- `count = 0` chạy 1 lần.
- Dòng `if order["amount"] >= threshold` được kiểm tra với mọi đơn, nên chạy `n` lần.
- Dòng `count += 1` chỉ chạy khi đơn đạt ngưỡng. Nếu có `k` đơn lớn thì dòng này chạy `k` lần.
- Dòng `return` chạy 1 lần.

Do đó:

`f(n, k) = 1 + n + k + 1 = n + k + 2`.

## 4. Số bước nhỏ nhất và lớn nhất với 1.000 đơn

| Trường hợp | Khi nào | Số bước |
|---|---|---:|
| Nhỏ nhất | Không có đơn nào đạt ngưỡng (`k = 0`) | `1000 + 0 + 2 = 1002` |
| Lớn nhất | Cả 1.000 đơn đều đạt ngưỡng (`k = 1000`) | `1000 + 1000 + 2 = 2002` |

## 5. Dòng điều kiện sai

Đơn có giá trị đúng 500.000đ vẫn là đơn lớn vì yêu cầu là từ 500.000đ trở lên. Điều kiện cũ `order["amount"] > threshold` loại đơn bằng ngưỡng. Sửa thành `order["amount"] >= threshold`.

## 6. Rút gọn Big-O

- `O(n + 2)` rút gọn thành `O(n)`.
- `O(2n + 2)` rút gọn thành `O(n)`.

Big-O chỉ giữ tốc độ tăng trưởng theo số lượng đầu vào; bỏ hằng số cộng và hệ số nhân. Vì vậy hai hàm có số bước cụ thể khác nhau nhưng đều tăng tuyến tính theo `n`, nên cùng có Big-O là `O(n)`. Với hàm đếm đơn lớn, trường hợp xấu nhất là `k = n`, khi đó số bước là `2n + 2`, vẫn là `O(n)`.

## 7. Số bước khi tăng từ 1.000 lên 10.000 đơn

Với `total_revenue`, số bước là `n + 2`:

- 1.000 đơn: `1000 + 2 = 1002` bước.
- 10.000 đơn: `10000 + 2 = 10002` bước.

Tỉ lệ `10002 / 1002` xấp xỉ 9,98, tức số bước tăng khoảng 10 lần khi số đơn tăng từ 1.000 lên 10.000.

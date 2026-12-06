Phân tích và thiết kế: tiền điện bậc thang
==========================================

## 1. Input / Output
1.1 Xem tất cả các hộ
- Dữ liệu nhập: menu `1`, menu phụ `1` (đều là chuỗi).
- Kết quả: mỗi hộ được in theo định dạng `<mã> \| <tên> \| <kWh> kWh \| <tiền>`. Ví dụ: `PE001 \| Nguyễn Văn Hòa \| 230 kWh \| 505.350đ`.
- Trường hợp đặc biệt: menu phụ khác `1` hoặc `2` thì in `Lựa chọn không hợp lệ.`.

1.2 Xem chi tiết từng bậc

- Dữ liệu nhập: menu `1`, menu phụ `2`, mã khách hàng (chuỗi, không phân biệt hoa/thường).
- Kết quả: in từng bậc có điện năng tiêu thụ theo định dạng `Bậc <i>: <kWh> kWh = <tiền>`.
- Trường hợp đặc biệt: hộ dùng `0` kWh thì in `Tháng này không dùng điện.`. Mã không tồn tại thì in `Lỗi: Không có khách hàng <MÃ>`.

2. Ghi chỉ số mới

- Dữ liệu nhập: menu `2`, mã khách hàng và chỉ số mới (chuỗi biểu diễn số nguyên không âm).
- Kết quả: cập nhật chỉ số và in `Đã ghi <mã>: <kWh> kWh, <tiền>.`.
- Trường hợp lỗi: mã không tồn tại thì in `Lỗi: Không có khách hàng <MÃ>`; sai định dạng hoặc số âm thì in `Lỗi: Chỉ số phải là số nguyên không âm`; chỉ số mới thấp hơn chỉ số cũ thì in `Lỗi: Chỉ số mới không được nhỏ hơn chỉ số cũ (<cũ>)`. Dữ liệu không đổi khi có lỗi.

3. Tổng tiền cả tổ

- Dữ liệu nhập: menu `3`.
- Kết quả: in `Tổng tiền điện cả tổ: <tổng tiền>`.
- Trường hợp đặc biệt: danh sách rỗng có tổng `0đ`.

4. Hộ dùng nhiều điện nhất

- Dữ liệu nhập: menu `4`.
- Kết quả: in `Dùng nhiều nhất: <mã> - <tên> (<kWh> kWh)`.
- Trường hợp đặc biệt: nếu nhiều hộ dùng bằng nhau thì chọn hộ đứng trước. Danh sách rỗng thì hàm trả về `None` và chương trình không in thông tin hộ.

5. Thoát

- Dữ liệu nhập: menu `5`.
- Kết quả: in `Đã chốt sổ ghi điện. Tạm biệt!` rồi kết thúc chương trình.

Menu chính không hợp lệ

- Dữ liệu nhập: chuỗi khác `1` đến `5`.
- Kết quả: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.

## 2. Luồng chương trình
1. Tạo `customers = make_customers()`. Hàm này sao chép danh sách hộ mẫu và từng bản ghi hộ.
2. Lặp menu chính:
   - Gọi `show_menu()` và đọc `choice` dưới dạng chuỗi, bỏ khoảng trắng ở hai đầu.
   - Với lựa chọn `1`, gọi `view_menu(customers)`:
     - Menu phụ `1`: lần lượt tính `usage` và `bill`, sau đó in thông tin từng hộ.
     - Menu phụ `2`: tìm hộ theo mã đã chuẩn hóa chữ hoa. Nếu không tìm thấy thì in lỗi; nếu `usage == 0` thì in thông báo không dùng điện; nếu không, gọi `breakdown` và in từng bậc.
     - Lựa chọn khác: in `Lựa chọn không hợp lệ.`.
   - Với lựa chọn `2`, đọc mã và chỉ số mới, gọi `update_reading` trong `try...except ValueError`. Thành công thì in chỉ số tiêu thụ và tiền; lỗi thì in `Lỗi: <thông báo ngoại lệ>`. Khi lỗi, dữ liệu hộ được giữ nguyên.
   - Với lựa chọn `3`, gọi `total_bill(customers, TIERS)` và in tổng tiền.
   - Với lựa chọn `4`, gọi `top_user(customers)` và in hộ có mức tiêu thụ lớn nhất nếu danh sách không rỗng.
   - Với lựa chọn `5`, in lời chào tạm biệt rồi `break` để thoát vòng lặp.
   - Với lựa chọn khác, in thông báo yêu cầu chọn từ `1` đến `5`.

## 3. Bốn hàm đệ quy
`bill(kwh, tiers)`

- Trường hợp cơ sở: `kwh <= 0` hoặc `tiers` rỗng thì trả `0`. Nếu `limit is None`, trả `kwh * unit_price`.
- Bước đệ quy: tính `used = min(kwh, limit)`, rồi cộng `used * unit_price` với kết quả `bill(kwh - used, tiers[1:])`.
- Vì sao dừng: mỗi lần gọi xử lý và bỏ bậc đầu khỏi `tiers`. Số bậc hữu hạn nên cuối cùng chạm điều kiện cơ sở hoặc bậc cuối không giới hạn.

`breakdown(kwh, tiers, level)`

- Trường hợp cơ sở: `kwh <= 0` hoặc `tiers` rỗng thì trả `[]`. Nếu `limit is None`, trả một dòng gồm toàn bộ kWh còn lại.
- Bước đệ quy: tạo tuple `(level, used, used * unit_price)` rồi nối với kết quả `breakdown(kwh - used, tiers[1:], level + 1)`.
- Vì sao dừng: danh sách `tiers` ngắn đi một phần tử sau mỗi bước; bậc cuối không giới hạn cũng kết thúc trực tiếp.

`total_bill(customers, tiers)`

- Trường hợp cơ sở: `customers` rỗng thì trả `0`.
- Bước đệ quy: cộng `bill(usage(customers[0]), tiers)` với `total_bill(customers[1:], tiers)`.
- Vì sao dừng: mỗi lần gọi bỏ hộ đầu tiên; độ dài danh sách giảm về `0`.

`top_user(customers)`

- Trường hợp cơ sở: danh sách rỗng thì trả `None`; một hộ thì trả hộ đó.
- Bước đệ quy: gọi `top_user(customers[1:])`, rồi so sánh mức tiêu thụ với hộ đầu. Dùng `>=` để ưu tiên hộ đứng trước khi bằng nhau.
- Vì sao dừng: mỗi lần gọi bỏ hộ đầu tiên; độ dài danh sách giảm về `1`.


| Lần gọi | kWh còn lại | Bậc được tính                         | kWh tính ở bậc        | Tiền bậc                 |
|    1    |     230     | Bậc 1 (`limit=50`, giá `1.893đ/kWh`)  | `min(230, 50) = 50`   | `50 × 1.893 = 94.650đ`   |
|    2    |     180     | Bậc 2 (`limit=50`, giá `1.956đ/kWh`)  | `min(180, 50) = 50`   | `50 × 1.956 = 97.800đ`   |
|    3    |     130     | Bậc 3 (`limit=100`, giá `2.271đ/kWh`) | `min(130, 100) = 100` | `100 × 2.271 = 227.100đ` |
|    4    |     30      | Bậc 4 (`limit=100`, giá `2.860đ/kWh`) | `min(30, 100) = 30`   | `30 × 2.860 = 85.800đ`   |
|    5    |      0      | Chạm điều kiện cơ sở `kwh <= 0`; không tính bậc | 0           | `0đ`; tổng: `505.350đ`   |

## 4. Độ sâu đệ quy
- `bill`: độ sâu phụ thuộc vào số bậc trong `tiers`, không phụ thuộc trực tiếp vào số kWh. Với bảng `TIERS` có 6 bậc, độ sâu tối đa là 6 lời gọi hàm; bậc cuối không giới hạn xử lý toàn bộ phần kWh còn lại.
- `total_bill`: với `N` hộ, có `N + 1` lời gọi đang hoạt động ở mức sâu nhất, tính cả lời gọi cơ sở với danh sách rỗng.
- `top_user`: với `N` hộ không rỗng, có `N` lời gọi đang hoạt động ở mức sâu nhất; trường hợp rỗng có một lời gọi cơ sở. Cả hai hàm có độ sâu tuyến tính theo số hộ.
- Với 2.000 hộ, `total_bill` và `top_user` có thể vượt giới hạn đệ quy mặc định của Python (thường là khoảng 1.000 tầng) và gây `RecursionError: maximum recursion depth exceeded`. Trong ứng dụng thực tế, nên xử lý danh sách bằng vòng lặp hoặc thuật toán chia để trị; cách chia để trị giảm độ sâu xuống `O(log N)`.
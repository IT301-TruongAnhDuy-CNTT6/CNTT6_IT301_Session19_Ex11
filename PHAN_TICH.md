# Phân tích và thiết kế: cước theo vùng và khối lượng

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `table_error` | `limits`: list số nguyên là các ngưỡng gam; `fees`: list số nguyên là các mức cước | `None` khi số mức cước bằng số ngưỡng cộng một, mọi ngưỡng dương và tăng ngặt | Trả chuỗi `số mức cước phải nhiều hơn số ngưỡng một` nếu sai số lượng mức cước; nếu số lượng đúng nhưng có ngưỡng không dương hoặc không tăng ngặt thì trả `ngưỡng phải dương và tăng dần`. Kiểm tra số lượng cước trước. List ngưỡng rỗng và một mức cước là hợp lệ. |
| `quote` | `zone`: chuỗi tên vùng; `weight`: số nguyên gam; `tables`: dict tên vùng → tuple `(limits, fees)` | Số nguyên là cước của kiện; tên vùng được chuẩn hóa bằng `normalize` | Vùng không có trong `tables` trả `Vùng không hợp lệ: <vùng đã chuẩn hóa>`; khối lượng không dương trả `Khối lượng không hợp lệ: <gam>`; bảng sai trả `Bảng cước lỗi (<vùng>): <lý do từ table_error>`. Thứ tự kiểm tra: vùng, khối lượng, bảng cước. |
| `quote_many` | `orders`: list tuple `(mã đơn, vùng, gam)`; `tables`: dict bảng cước theo vùng | List chuỗi, mỗi đơn hợp lệ có một dòng cước đã chuẩn hóa vùng và cuối cùng là dòng tổng | Đơn lỗi có dạng `<mã đơn> | lỗi: <thông báo của quote>` và không cộng vào tổng. Nếu list đơn rỗng, trả `[` `Tổng cước: 0` `]`. Không chỉnh sửa `tables`. |

## 2. Chọn bisect_left hay bisect_right

Chọn `bisect_left` vì chữ **đến** bao gồm cả ngưỡng. `bisect_left(limits, weight)` trả vị trí đầu tiên có ngưỡng lớn hơn hoặc bằng khối lượng. Vì vậy, kiện đúng bằng ngưỡng được tính mức cước ở chính ngưỡng đó. Nếu dùng `bisect_right`, vị trí trả về là sau các ngưỡng bằng khối lượng, khiến kiện đúng ngưỡng bị đẩy lên mức kế tiếp.

Với bảng liên tỉnh `limits = [500, 1000, 2000, 3000, 5000]`, `fees = [32000, 37000, 45000, 52000, 68000, 90000]`:

| Gam (liên tỉnh) | `bisect_left` | `bisect_right` | Cước đúng |
|---|---:|---:|---:|
| 500 | 0 | 1 | 32000 |
| 501 | 1 | 1 | 37000 |
| 3000 | 3 | 4 | 52000 |
| 3001 | 4 | 4 | 68000 |

## 3. Bảng lỗi [500, 500, 2000]

Dùng `fees = [22000, 27000, 33000, 45000]` như bảng lỗi trong kịch bản chạy thử:

- Với 500 gam: `bisect_left([500, 500, 2000], 500)` trả `0`. Tra `fees[0]` được `22000`.
- Với 700 gam: `bisect_left([500, 500, 2000], 700)` trả `2`. Tra `fees[2]` được `33000`.

`bisect_left` chỉ tìm vị trí theo thứ tự hiện có, không xác nhận bảng có hợp lệ hay không. Ngưỡng 500 bị lặp làm một bậc cước không còn có khoảng khối lượng riêng. Với bảng ngưỡng hợp lệ tương ứng `[500, 1000, 2000]`, 700 gam phải ở vị trí `1` và có cước `27000`, không phải `33000`. Riêng 500 gam cho ra một con số nhưng điều đó không chứng minh bảng hợp lệ; vì vậy phải gọi `table_error` trước khi tra.

## 4. Thiết kế quote và lưu đồ

Các bước xử lý `quote(zone, weight, tables)`:

- **B1:** Gọi `normalize(zone)` để bỏ khoảng trắng hai đầu và chuyển tên vùng về chữ thường.
- **B2:** Kiểm tra vùng đã chuẩn hóa có trong `tables` không. Không có thì trả `Vùng không hợp lệ: <vùng>`.
- **B3:** Kiểm tra `weight` có lớn hơn 0 không. Không lớn hơn 0 thì trả `Khối lượng không hợp lệ: <gam>`.
- **B4:** Lấy `limits, fees` của vùng và gọi `table_error(limits, fees)`. Nếu có lỗi thì trả `Bảng cước lỗi (<vùng>): <lý do>`.
- **B5:** Dùng `bisect_left(limits, weight)` để lấy chỉ số mức cước, bảo đảm khối lượng đúng ngưỡng vẫn ở mức của ngưỡng đó.
- **B6:** Trả `fees` tại chỉ số vừa tìm được. Nếu khối lượng vượt ngưỡng cuối, `bisect_left` trả `len(limits)` và lấy mức cước cuối cùng.

```mermaid
flowchart TD
    A([Bắt đầu]) --> B[Chuẩn hóa tên vùng]
    B --> C{Vùng có trong tables?}
    C -- Không --> D[Trả lỗi vùng]
    C -- Có --> E{Khối lượng > 0?}
    E -- Không --> F[Trả lỗi khối lượng]
    E -- Có --> G[Lấy limits và fees]
    G --> H[Kiểm tra table_error]
    H --> I{Bảng hợp lệ?}
    I -- Không --> J[Trả lỗi bảng cước]
    I -- Có --> K[Tra chỉ số bằng bisect_left]
    K --> L[Trả fees tại chỉ số]
    D --> M([Kết thúc])
    F --> M
    J --> M
    L --> M
```

## 5. Bộ dữ liệu thử

Các kết quả mong đợi được tính theo bảng `TABLES` ban đầu và thứ tự kiểm tra trong đặc tả. Kết quả chạy thật được đối chiếu khi chạy trực tiếp bằng Python và bộ test gốc.

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `table_error([], [900])` | `None` vì không có ngưỡng và có đúng một mức cước | `None` |
| `quote("liên tỉnh", 500, TABLES)` và `quote("liên tỉnh", 501, TABLES)` | `32000` và `37000`; kiểm tra đúng ngưỡng và ngưỡng + 1 | `32000` và `37000` |
| `quote(" ngoại thành ", 3000, TABLES)` và `quote("LIÊN TỈNH", 3001, TABLES)` | `42000` và `68000`; tên vùng được chuẩn hóa | `42000` và `68000` |
| `quote("hải đảo", 800, TABLES)` | `Vùng không hợp lệ: hải đảo` | `Vùng không hợp lệ: hải đảo` |
| `quote("nội thành", 0, TABLES)` và `quote("nội thành", -5, TABLES)` | `Khối lượng không hợp lệ: 0` và `Khối lượng không hợp lệ: -5` | `Khối lượng không hợp lệ: 0` và `Khối lượng không hợp lệ: -5` |
| `quote("nội thành", 700, {"nội thành": ([500, 500, 2000], [22000, 27000, 33000, 45000])})` | `Bảng cước lỗi (nội thành): ngưỡng phải dương và tăng dần` | `Bảng cước lỗi (nội thành): ngưỡng phải dương và tăng dần` |
| `quote("nội thành", 700, {"nội thành": ([500, 1000], [22000, 27000])})` | `Bảng cước lỗi (nội thành): số mức cước phải nhiều hơn số ngưỡng một` | `Bảng cước lỗi (nội thành): số mức cước phải nhiều hơn số ngưỡng một` |
| `quote_many([], TABLES)` | `[` `Tổng cước: 0` `]`; không có đơn nên tổng bằng 0 | `['Tổng cước: 0']` |
| 100.000 đơn tạo bằng `random.Random(19)`, ba vùng trong `TABLES`, khối lượng từ 1 đến 8000 g | Xử lý dưới 2 giây và tổng trùng với tổng tính độc lập theo từng ngưỡng | 100.000 đơn xử lý trong 0,182 giây; tổng thực tế `5.635.449.000` khớp tổng đối chiếu độc lập |

## 6. Độ phức tạp và kiểm tra bảng một lần

Gọi `m` là số đơn, `k` là số ngưỡng của một bảng:

- `table_error(limits, fees)` duyệt danh sách ngưỡng tối đa một lần và kiểm tra số lượng mức cước trong thời gian `O(k)`, bộ nhớ phụ `O(1)`.
- `quote(zone, weight, tables)` kiểm tra bảng `O(k)`, sau đó `bisect_left` tra trong `O(log k)`. Tổng thời gian là `O(k + log k) = O(k)`; bộ nhớ phụ `O(1)` ngoài cấu trúc chỉ số nội bộ của `bisect`.
- Nếu `quote_many` gọi `quote` độc lập cho từng đơn, thời gian xấu nhất là `O(mk + m log k)` và việc kiểm tra cùng một bảng bị lặp lại nhiều lần.
- Trong mã triển khai, `quote_many` dùng `validation_cache` theo tên vùng đã chuẩn hóa. Mỗi bảng chỉ được `table_error` kiểm tra một lần trong một lần gom đơn; các đơn sau cùng vùng dùng lại kết quả kiểm tra. Với `r` vùng khác nhau, chi phí kiểm tra bảng là `O(rk)`, chi phí tra cước là `O(m log k)`, tổng là `O(rk + m log k)`. Bộ nhớ phụ cho cache là `O(r)`; không thay đổi hay sắp xếp lại `tables`.

Với ba vùng cố định và số ngưỡng nhỏ, cách cache này tránh quét lại bảng cho từng đơn, phù hợp xử lý 100.000 đơn trong giới hạn 2 giây của bài kiểm tra.

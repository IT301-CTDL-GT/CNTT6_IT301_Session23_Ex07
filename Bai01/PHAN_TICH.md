# Phân tích lỗi: hàm đo hiệu năng

## 1. Tính tay thời gian thật ở n = 1.000

Một lần quét không bị nhiễu tốn `0.002 × 1.000 / 1.000 = 0.002` giây, tức **2 ms**. Tạo danh mục tốn `0.05 × 1.000 / 1.000 = 0.05` giây, tức **50 ms**.

Trong mã cũ, khoảng giữa hai lần đọc đồng hồ gồm cả `make_input(n)` lẫn `func(data)`. Vì vậy số đo cộng cả 50 ms tạo danh mục với thời gian quét, thay vì chỉ đo hàm quét.

## 2. Lỗi bấm giờ cả phần tạo dữ liệu

Dòng `data = make_input(n)` nằm sau `start = clock()` và trước lần đọc đồng hồ thứ hai. Điều này trái với B1 của đặc tả: tạo dữ liệu một lần trước phần bấm giờ. Do đặt trong vòng lặp `repeat`, `make_input` còn bị gọi thừa `repeat - 1` lần cho mỗi kích thước (với mặc định 5 lần, thừa 4 lần).

## 3. Lỗi giữ sai lần chạy

Mã cũ khởi tạo `best = 0` rồi thay `best` khi `elapsed > best`, nên giữ lần **lâu nhất**. Thời gian đó dễ bị đội lên bởi máy bận và không đại diện cho chi phí ổn định của hàm. Khởi tạo bằng `None`, sau đó cập nhật khi chưa có kết quả hoặc `elapsed < best`, sẽ giữ lần ngắn nhất kể cả khi thời gian bằng 0.

## 4. Lỗi đơn vị

Đồng hồ trả giây nhưng kết quả ghi trực tiếp thành mili giây. Cần đổi đơn vị bằng cách nhân thời gian đo với `1.000`. Ví dụ `0.002` giây × `1.000` = `2.000` ms.

## 5. Bảng số đo sau khi sửa

Với mỗi kích thước, năm lần chạy có thời gian cơ sở lần lượt 2, 4, 8 và 16 ms. Nhiễu được áp theo thứ tự `[4, 0, 1, 0.5, 2]` ms, nên lần thứ hai có nhiễu bằng 0 và là lần được giữ ở cả bốn kích thước.

| n | Thời gian năm lần chạy (ms) | Lần được giữ | Tỉ lệ |
|---|---|---|---|
| 1.000 | 6, 2, 3, 2.5, 4 | 2 ms (lần 2) | — |
| 2.000 | 8, 4, 5, 4.5, 6 | 4 ms (lần 2) | 2.0 |
| 4.000 | 12, 8, 9, 8.5, 10 | 8 ms (lần 2) | 2.0 |
| 8.000 | 20, 16, 17, 16.5, 18 | 16 ms (lần 2) | 2.0 |

Đầu vào được tạo ngoài phần đo nên thời gian tạo danh mục không xuất hiện trong các con số này.

## 6. Vì sao truyền đồng hồ vào hàm

Tham số `clock` cho phép thay đồng hồ thật bằng `SimClock.now` trong test. Nhờ vậy test điều khiển được thời gian, không phải chờ theo thời gian thực và cho kết quả lặp lại ổn định; đồng hồ mặc định vẫn là `time.perf_counter`.

## 7. Bộ dữ liệu thử

Các trường hợp dưới đây được chạy bằng đồng hồ giả lập. Kết quả mong đợi và kết quả chạy đều là thời gian nhỏ nhất, đã đổi sang ms.

| Tình huống | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `repeat = 1`, hàm tốn 0.25 giây | `[(1, 250.0)]` | `[(1, 250.0)]` |
| `sizes` rỗng | `[]`, không gọi `make_input` hay `func` | `[]` |
| Lần chậm nhất ở đầu: các thời gian 0.51, 0.21, 0.01 giây | `[(1, 10.0)]` | `[(1, 10.0)]` |
| Lần chậm nhất ở cuối: các thời gian 0.01, 0.21, 0.91 giây | `[(1, 10.0)]` | `[(1, 10.0)]` |
| Tạo dữ liệu tốn 3 giây; hàm tốn 0.01 giây | `[(1, 10.0)]`; tạo đúng một lần | `[(1, 10.0)]`; tạo đúng một lần |

Các bộ thử được thực thi bằng `pytest -q`; cả 7 test đều đạt.

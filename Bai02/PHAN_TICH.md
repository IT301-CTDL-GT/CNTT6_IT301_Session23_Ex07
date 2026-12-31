# Phân tích lỗi: công cụ phát hiện hàm sửa dữ liệu đầu vào

## 1. Chạy tay với `ai_cheapest`

| Thời điểm | `before[0]` | `args[0]` | Cùng một danh sách? |
|---|---|---|---|
| Sau `before = list(args)` | `[30, 10, 20]` | `[30, 10, 20]` | Có |
| Sau lời gọi `ai_cheapest` | `[10, 20, 30]` | `[10, 20, 30]` | Có |

`list(args)` chỉ tạo một bộ khung ngoài mới; phần tử `before[0]` vẫn trỏ tới chính danh sách trong `args[0]`. Khi `prices.sort()` sắp xếp tại chỗ, cả hai cùng đổi nên `old != new` cho kết quả `False`. Cần tạo bản chụp riêng cho từng tham số: `list(arg)` với list, `dict(arg)` với dict; kiểu khác giữ nguyên như đặc tả.

## 2. Lỗi chỉ xét tham số thứ nhất

Lệnh `return "giữ nguyên dữ liệu"` đang nằm bên trong vòng `for`, cùng mức thụt lề với `if`. Do đó chương trình trả kết quả ngay sau khi so sánh tham số đầu tiên không đổi, không bao giờ kiểm tra tham số tiếp theo. Chuyển `return` ra sau vòng lặp (hoặc dùng `else` của vòng lặp) để chỉ kết luận giữ nguyên sau khi đã xét hết các tham số.

## 3. Lỗi đánh số

`enumerate` mặc định bắt đầu từ 0, nhưng yêu cầu đếm tham số từ 1. Dùng `enumerate(..., start=1)` để phần thông báo khớp với vị trí mà người gọi hiểu.

## 4. Hàm báo lỗi

Mã cũ không bắt ngoại lệ từ `func(*args)`, nên `IndexError` của `ai_first([])` thoát ra ngoài và dừng kịch bản. Bản sửa ghi nhận ngoại lệ, vẫn so sánh các tham số sau lời gọi, rồi thêm tên loại lỗi vào thông báo. Vì `ai_first` không sửa danh sách, kết quả là `giữ nguyên dữ liệu (hàm báo IndexError)`.

Ví dụ một hàm vừa sửa dữ liệu vừa báo lỗi là:

```python
def drain(codes):
    while True:
        codes.pop()
```

Với `[1, 2, 3]`, hàm xóa hết phần tử rồi phát sinh `IndexError`; kết quả phải là `sửa tham số thứ 1: [1, 2, 3] → [] (hàm báo IndexError)`.

## 5. Các hàm do AI viết

| Hàm | Có tác dụng phụ? | Một dòng trả kết quả mà không sửa dữ liệu đầu vào |
|---|---|---|
| `ai_cheapest` | Có, `sort()` sắp xếp list tại chỗ. | `return sorted(prices)[:k]` |
| `ai_merge` | Có, `append()` thêm đơn vào list ca ngày. | `return day_orders + night_orders` |
| `ai_restock` | Có, phép gán thêm/cập nhật mục trong dict tại chỗ. | `return {**stock, code: stock.get(code, 0) + quantity}` |
| `ai_first` | Không; hàm chỉ đọc phần tử đầu. | `return prices[0]` |

## 6. `ai_merge` với ca đêm rỗng

Khi `night_orders` rỗng, vòng lặp không chạy nên `day_orders` không đổi. Vì vậy công cụ báo `giữ nguyên dữ liệu`, dù cách cài đặt vẫn có thể sửa đầu vào với dữ liệu ca đêm không rỗng. Bộ thử cần chứa trường hợp thực sự kích hoạt nhánh/hành vi có thể gây tác dụng phụ; chỉ thử đầu vào rỗng có thể bỏ sót lỗi.

## 7. Bộ dữ liệu thử

| Lời gọi | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| Hàm chỉ sửa tham số thứ hai: `move([7, 8], [])` | `sửa tham số thứ 2: [] → [7]` | `sửa tham số thứ 2: [] → [7]` |
| Hàm sửa cả hai: `swap_first([1], [2])` | `sửa tham số thứ 1: [1] → [2]` (tham số đầu tiên đổi) | `sửa tham số thứ 1: [1] → [2]` |
| Tham số không phải list: `max(3, 9)` | `giữ nguyên dữ liệu` | `giữ nguyên dữ liệu` |
| Hàm không có tham số: `lambda: 5` | `giữ nguyên dữ liệu` | `giữ nguyên dữ liệu` |
| Hàm sửa rồi trả lại như cũ: `sort_back([3, 1, 2])` | `giữ nguyên dữ liệu` vì trạng thái sau lời gọi bằng bản chụp | `giữ nguyên dữ liệu` |

Các bộ thử được thực thi bằng `pytest -q`; cả 7 test đều đạt.

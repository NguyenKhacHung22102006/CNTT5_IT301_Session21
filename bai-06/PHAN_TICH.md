# Phân tích lỗi: trung bình trượt lượt tìm kiếm

## 1. Chạy tay mã hiện tại (k = 3)

| i | counts[i] | total sau vòng | Tổng đúng của cửa sổ |
|---|---|---|---|
| 3 | 120 | 285 | 245 (55 + 70 + 120) |
| 4 | 90 | 375 | 280 (70 + 120 + 90) |
| 5 | 60 | 435 | 270 (120 + 90 + 60) |
| 6 | 30 | 465 | 180 (90 + 60 + 30) |
| 7 | 85 | 550 | 175 (60 + 30 + 85) |

Cửa sổ đầu tiên là `40 + 55 + 70 = 165`.

## 2. Lỗi làm tổng chỉ tăng
Các vòng `i >= 3` không trừ phần tử vừa ra cửa sổ, trái B3 của giải thuật. Ở `i = 3`, giờ 40 đáng lẽ bị trừ, nhưng mã chỉ cộng `counts[3] = 120`, biến tổng từ 165 thành 285 thay vì 245.

## 3. Vì sao k = 8 vẫn đúng
Với k = 8, vòng trượt không chạy: `range(k, len(counts))` rỗng vì `k == len(counts)`, nên hàm trả đúng tổng một cửa sổ duy nhất. Dữ liệu thử k = 8 nên không phát hiện lỗi trượt cửa sổ.

## 4. k lớn hơn số giờ
Với k = 9, mã vẫn tính `sum(counts[:9])`; khi cắt dãy, kết quả là tổng cả 8 giờ và trả `[550]`, trung bình thành `61.1`. Theo đặc tả phải trả `[]` vì không có cửa sổ nào khi k lớn hơn n. `[]` là kết quả tự nhiên cho không đủ dữ liệu; `moving_average` không chia và `average_line` hiển thị thông báo.

## 5. k = 0
`ZeroDivisionError` phát sinh trong `moving_average`, khi chia tổng cho k = 0. Tuy nhiên đầu vào sai nên `window_sums` phải kiểm tra `k <= 0` trước và báo `ValueError("k phải lớn hơn 0")`; tránh phụ thuộc vào hàm chia trung bình.

## 6. Chạy tay sau khi sửa (k = 3)
Sáu tổng cửa sổ là `165, 245, 280, 270, 180, 175`.

Trung bình cao nhất là `93.3`, tại cửa sổ giờ `2-4` (counts 70, 120, 90), theo cách làm tròn một chữ số.

## 7. Số phép tính và độ phức tạp
Với n = 200.000, k = 50.000, tính lại tổng mỗi cửa sổ cần khoảng `n - k + 1 = 150.001` cửa sổ nhân `k = 50.000`, tức khoảng `7.500.050.000` phép cộng (trường hợp luồng tính lại).

Cửa sổ trượt: tổng k giờ đầu dùng khoảng 50.000 phép cộng, mỗi cửa sổ còn lại cộng giờ mới và trừ giờ ra, sau đó ghi tổng: khoảng 150.000 bước, tổng độ phức tạp `O(n)`. Cách tính lại là `O(n*k)`.

## 8. Bộ dữ liệu thử
| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| k = 1, counts mẫu | `[40,55,70,120,90,60,30,85]` | khớp |
| k = n = 8 | `[550]` | khớp |
| k = n + 1 = 9 | `[]`, dòng `(không đủ dữ liệu)` | khớp |
| dãy rỗng, k = 1 | `[]` | khớp |
| k = 0 | `ValueError("k phải lớn hơn 0")` | khớp |

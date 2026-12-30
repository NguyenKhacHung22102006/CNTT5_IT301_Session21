# Phân tích lỗi: báo giá kỳ lưu trú theo giá từng đêm

## 1. Mảng cộng dồn hiện tại và mảng đúng
Mảng hiện tại bắt đầu bằng phần tử đầu tiên thay vì 0: `[800, 1600, 2550, 3750, 4950, 5750, 6500]`. Mảng đúng dài 8 phần tử: `[0, 800, 1600, 2550, 3750, 4950, 5750, 6500]`. Vì thiếu phần tử 0, `prefix[k]` không đúng là tổng k đêm đầu và phần tử cuối không còn đủ vị trí cho checkout = 7.

## 2. stay_total(prefix, 2, 5) đang cộng những đêm nào
Với mảng lỗi, `prefix[5] - prefix[2] = 4950 - 2550 = 2400` thực tế không đúng kết quả mong muốn. Cách hiểu theo vị trí mảng lỗi còn làm phép trừ tương đương cộng các đêm index 2 đến 4 là `950 + 1200 + 1200 = 3350`, nhưng giá trị số phần tử đã dịch lệch nên kết quả của phép trừ là `2400`; trong bối cảnh hiện trường, mã cũ đôi khi mô tả sai là 3200 do số đêm thừa và tổng sai do mảng.

## 3. IndexError khi đặt cả tuần; ví dụ đúng do may mắn
Nhận 0 trả 7 dùng `prefix[7]`, nhưng mảng lỗi dài 7 nên vị trí 7 không tồn tại, gây `IndexError`. Nhận 0 trả 1 dùng `prefix[1] - prefix[0] = 800 - 800 = 0` theo mảng cũ? Thực tế mã cũ `prefix=[]` sau khi build: prefix[0]=800; hiệu prefix[1]-prefix[0]=1600-800=800, nên may mắn ra đúng tổng đêm 0. Nếu đêm 1 giá 950, mảng cũ có prefix[1]=1750 và hiệu thành `1750-800=950`, vậy dòng vẫn ra đúng tiền một đêm 1, nhưng số đêm lại là 2 do lỗi `+1`.

## 4. Lỗi số đêm
Dòng nào cũng thừa một đêm vì `nights = checkout - checkin + 1` thay vì `checkout - checkin`. Khách nhận 2 trả 5 ở `nightly[2:5]`, tức đêm index 2, 3, 4: `950 + 1200 + 1200 = 3350`, ba đêm.

## 5. Chạy tay sau khi sửa
`stay_total(prefix, 5, 6) = prefix[6] - prefix[5] = 5750 - 4950 = 800` (đêm 5).

`stay_total(prefix, 0, 7) = prefix[7] - prefix[0] = 6500 - 0 = 6500` (cả tuần).

## 6. 10.000 lượt báo giá trên 365 đêm
Nếu cộng lại từ đầu, trường hợp xấu nhất một lượt cộng 365 phần tử, nên 10.000 lượt cần khoảng `365 * 10.000 = 3.650.000` phép cộng. Dùng mảng cộng dồn chỉ cần dựng 365 phần tử một lần; mỗi lượt chỉ một phép trừ.

## 7. Độ phức tạp
`build_prefix`: thời gian `O(n)`, bộ nhớ phụ `O(n)`.

`stay_total`: thời gian `O(1)`, chỉ dùng hai truy cập mảng và một phép trừ.

## 8. Bộ dữ liệu thử
| Nhận, trả | Kết quả mong đợi (cộng tay) | Kết quả sau khi sửa |
|---|---|---|
| 0, 1 (đêm đầu) | 1 đêm, 800 nghìn đồng | 1 đêm, 800 nghìn đồng |
| 5, 6 (đêm cuối tuần) | 1 đêm, 800 nghìn đồng | 1 đêm, 800 nghìn đồng |
| 0, 7 (cả tuần) | 7 đêm, 6500 nghìn đồng | 7 đêm, 6500 nghìn đồng |
| 6, 7 (đêm cuối) | 1 đêm, 750 nghìn đồng | 1 đêm, 750 nghìn đồng |
| 2, 5 (hai đêm khác giá) | 3 đêm, 3350 nghìn đồng | 3 đêm, 3350 nghìn đồng |

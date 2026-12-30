# Phân tích lỗi: báo giá kỳ lưu trú theo giá từng đêm

## 1. Mảng cộng dồn hiện tại và mảng đúng

Với tuần mẫu `nightly = [800, 800, 950, 1200, 1200, 800, 750]` (7 đêm):

- **Mảng hiện tại (sai):** `[800, 1600, 2550, 3750, 4950, 5750, 6500]` (độ dài `7`).
- **Mảng đúng:** `[0, 800, 1600, 2550, 3750, 4950, 5750, 6500]` (độ dài `8`).

**Điểm khác nhau:** mảng hiện tại bị thiếu phần tử `0` ở đầu (`prefix = []` thay vì `prefix = [0]`), nên toàn bộ các phần tử bị lệch trái 1 chỉ số và độ dài mảng ngắn hơn đặc tả 1 phần tử (`len(nightly)` thay vì `len(nightly) + 1`).

## 2. `stay_total(prefix, 2, 5)` đang cộng những đêm nào

Với mảng hiện tại:
- `prefix[5] = 5750` (thực chất là tổng của 6 đêm: `0, 1, 2, 3, 4, 5`).
- `prefix[2] = 2550` (thực chất là tổng của 3 đêm: `0, 1, 2`).
- Hiệu `prefix[5] - prefix[2] = 5750 - 2550 = 3200`.

Như vậy, hàm thực chất đã cộng **đêm 3, đêm 4 và đêm 5** (`1200 + 1200 + 800 = 3200`), bị trượt sang phải 1 đêm so với kỳ lưu trú đúng là đêm 2, 3, 4 (`950 + 1200 + 1200 = 3350`).

## 3. `IndexError` khi đặt cả tuần; ví dụ đúng do may mắn

- **Vì sao nhận 0 trả 7 gây `IndexError`:** mảng hiện tại chỉ có `7` phần tử nên chỉ số hợp lệ là `0..6`. Khi gọi `stay_total(prefix, 0, 7)`, lệnh `prefix[7]` truy cập vượt ngoài biên của list nên phát sinh `IndexError: list index out of range`.
- **Vì sao nhận 0 trả 1 vẫn ra đúng `800`:** hàm tính `prefix[1] - prefix[0] = 1600 - 800 = 800`. Đây thực chất là giá của **đêm 1** chứ không phải đêm 0; kết quả vô tình khớp chỉ vì đêm 0 và đêm 1 có cùng giá `800`.
- **Nếu đêm 1 có giá `950`:** `prefix` cũ sẽ là `[800, 1750, ...]`, khi đó `prefix[1] - prefix[0] = 1750 - 800 = 950`, dòng báo giá sẽ in sai thành `Nhận 0, trả 1: 2 đêm, 950 nghìn đồng`.

## 4. Lỗi số đêm

- **Dòng gây thừa một đêm:** `nights = checkout - checkin + 1` trong hàm `report()`. Do đêm của ngày trả phòng không được tính (theo nửa khoảng `[checkin, checkout)`), công thức đúng phải là `nights = checkout - checkin`.
- **Khách nhận 2 trả 5 ở những đêm nào:** khách ở **3 đêm** là **đêm 2, đêm 3 và đêm 4** (trả phòng vào ngày 5 nên không tính đêm 5).

## 5. Chạy tay sau khi sửa

Mảng đúng sau khi sửa: `prefix = [0, 800, 1600, 2550, 3750, 4950, 5750, 6500]`.

- `stay_total(prefix, 5, 6)` = `prefix[6] - prefix[5]` = `5750 - 4950` = **`800`** (nghìn đồng).
- `stay_total(prefix, 0, 7)` = `prefix[7] - prefix[0]` = `6500 - 0` = **`6500`** (nghìn đồng).

## 6. 10.000 lượt báo giá trên 365 đêm

- **Cộng lại từ đầu mỗi lượt (trường hợp xấu nhất: cả 365 đêm):** cần xấp xỉ $365 \times 10{.}000 = 3{.}650{.}000$ phép cộng.
- **Dùng mảng cộng dồn:** dựng `prefix` một lần mất `365` phép cộng, sau đó `10.000` lượt báo giá chỉ mất `10.000` phép trừ (tổng khoảng `10.365` phép tính), nhanh hơn hàng trăm lần.

## 7. Độ phức tạp

- `build_prefix(nightly)`: thời gian $O(n)$ (duyệt qua `n` đêm đúng một lần).
- `stay_total(prefix, checkin, checkout)`: thời gian $O(1)$ (chỉ thực hiện một phép trừ).
- **Bộ nhớ phụ của mảng cộng dồn:** $O(n)$ (lưu `n + 1` số nguyên).

## 8. Bộ dữ liệu thử

Với `nightly = [800, 800, 950, 1200, 1200, 800, 750]`:

| Trường hợp | Nhận, trả | Kết quả mong đợi (cộng tay) | Kết quả sau khi sửa |
|---|---|---|---|
| Một đêm đầu tuần | `0, 1` | 1 đêm, 800 nghìn đồng | `Nhận 0, trả 1: 1 đêm, 800 nghìn đồng` |
| Một đêm cuối tuần | `3, 4` | 1 đêm, 1200 nghìn đồng | `Nhận 3, trả 4: 1 đêm, 1200 nghìn đồng` |
| Cả tuần | `0, 7` | 7 đêm, 6500 nghìn đồng (`800+800+950+1200+1200+800+750`) | `Nhận 0, trả 7: 7 đêm, 6500 nghìn đồng` |
| Đêm cuối cùng | `6, 7` | 1 đêm, 750 nghìn đồng | `Nhận 6, trả 7: 1 đêm, 750 nghìn đồng` |
| Hai đêm khác giá | `2, 4` | 2 đêm, 2150 nghìn đồng (`950+1200`) | `Nhận 2, trả 4: 2 đêm, 2150 nghìn đồng` |
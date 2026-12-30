# Phân tích lỗi: doanh thu theo khoảng ngày

## 1. Mảng cộng dồn và phép trừ hiện tại (ngày 3 đến 5)
- Mảng cộng dồn của 10 ngày mẫu (len(prefix) = 11):
  prefix = [0, 42, 80, 131, 191, 266, 346, 393, 432, 487, 550]
- Với "ngày 3 đến 5", mã hiện tại gọi prefix[5] - prefix[3], tức là trừ hai phần tử 266 - 131 = 135.
- Thực chất, prefix[5] - prefix[3] là tổng đoạn revenue[3:5], gồm 2 ngày là ngày 4 và ngày 5 (60 + 75 = 135), bị thiếu ngày 3 (51).

## 2. Đổi ngày sang vị trí

| Trên lịch | Đoạn revenue[lo:hi] | Phép trừ |
|---|---|---|
| ngày 3 đến 5 | revenue[2:5] | prefix[5] - prefix[2] |
| ngày first_day đến last_day | revenue[first_day - 1:last_day] | prefix[last_day] - prefix[first_day - 1] |

## 3. Khoảng một ngày
- Mã cũ viết prefix[last_day] - prefix[first_day]. Khi first_day == last_day, hai chỉ số giống nhau nên hiệu luôn bằng 0 (ví dụ prefix[7] - prefix[7] = 0).
- Sau khi sửa, period_total(prefix, 1, 1) tính prefix[1] - prefix[0], tức là 42 - 0 = 42.

## 4. Không truy cập ngoài mảng
- Vì prefix có độ dài n + 1 (chỉ số hợp lệ từ 0 đến n) và 1 <= first_day <= last_day <= n, ta luôn có:
  - 0 <= first_day - 1 < last_day <= n
  - prefix[last_day] luôn nằm trong [1, n] và prefix[first_day - 1] luôn nằm trong [0, n - 1].
- Khi first_day = 1, phần tử được trừ là prefix[0] (bằng 0, tổng của 0 ngày đầu).

## 5. Vì sao chậm
- Dòng prefix = build_prefix(revenue) nằm bên trong vòng lặp for first_day, last_day in queries: của answer_all khiến mảng cộng dồn bị dựng lại cho mọi câu hỏi.
- Với n = 20.000 và q = 20.000, mã hiện tại thực hiện khoảng q  n = 400.000.000 (~4  10^8) phép cộng.
- Sau khi sửa (dựng prefix một lần ngoài vòng lặp), chỉ còn 20.000 phép cộng (cộng thêm 20.000 phép trừ O(1) cho các truy vấn).

## 6. Khi dữ liệu thay đổi
- Nếu doanh thu của một ngày bị sửa sau khi đã dựng prefix, toàn bộ các phần tử prefix[k] với k từ ngày bị sửa trở đi sẽ bị sai lệch, kéo theo mọi truy vấn có last_day nằm trong vùng bị ảnh hưởng đều trả kết quả sai cho đến khi dựng lại prefix (hoặc dùng cấu trúc cập nhật/truy vấn như BIT/Segment Tree).

## 7. Độ phức tạp trước và sau khi sửa
- Trước khi sửa: Thời gian O(q  n), không gian phụ O(n) (nếu tính cả danh sách kết quả đầu ra là O(n + q)).
- Sau khi sửa: Thời gian O(n + q) (dựng O(n), mỗi câu hỏi O(1)), không gian phụ O(n) (tổng bộ nhớ kể cả output O(n + q)).

## 8. Bộ dữ liệu thử

| Câu hỏi | Kết quả mong đợi (cộng tay) | Kết quả sau khi sửa |
|---|---|---|
| (1, 1) — một ngày đầu | Ngày 1 đến 1: 42 triệu đồng | Ngày 1 đến 1: 42 triệu đồng |
| (10, 10) — một ngày cuối | Ngày 10 đến 10: 63 triệu đồng | Ngày 10 đến 10: 63 triệu đồng |
| (1, 10) — cả kỳ | Ngày 1 đến 10: 550 triệu đồng | Ngày 1 đến 10: 550 triệu đồng |
| (4, 5) — hai ngày liền nhau | Ngày 4 đến 5: 135 triệu đồng | Ngày 4 đến 5: 135 triệu đồng |
| [] — danh sách câu hỏi rỗng | [] | [] |
# Phân tích lỗi: chọn cách xếp

## 1. Chạy tay count_out_of_order

List ban đầu: [75, 99, 99, 129, 149], độ dài 5. Mã cũ chạy k từ 0 đến 4 và dùng phép so sánh >=.

| k | Cặp | Kết quả so sánh |
|---|---|---|
| 0 | (75, 99) | 75 >= 99: sai, count = 0 |
| 1 | (99, 99) | 99 >= 99: đúng, count = 1 |
| 2 | (99, 129) | 99 >= 129: sai, count = 1 |
| 3 | (129, 149) | 129 >= 149: sai, count = 1 |
| 4 | (149, prices[5]) | IndexError vì không có phần tử ở chỉ số 5 |

Lỗi xảy ra ở k = 4. Chỉ số cuối cùng của list là 4, nên khi so hai phần tử k và k + 1, k chỉ được chạy tới 3. Sửa thành range(len(prices) - 1).

## 2. Lỗi với giá bằng nhau

Nếu chỉ sửa phạm vi vòng lặp, cặp (99, 99) vẫn thỏa điều kiện >=. Hàm đếm được 1 cặp lệch và choose_algorithm trả "Gần xếp xong: Insertion sort", dù list đã xếp đúng.

Lỗi nằm ở dòng if prices[k] >= prices[k + 1]. Phần tử bằng nhau không sai thứ tự nên đổi >= thành >.

## 3. Lỗi với list một phần tử

Sau khi sửa phạm vi vòng lặp, list [120] có bad = 0 và len(prices) - 1 = 0. Nhánh kiểm tra xếp ngược của mã cũ đứng trước nên trả "Xếp ngược: đảo list".

Chuyển nhánh if bad == 0 lên đầu tiên. Khi đó list rỗng, list một phần tử và list đã xếp đều được xử lý đúng mà không cần nhánh riêng. Nhánh xếp ngược tiếp theo phải đứng trước nhánh gần xếp xong để list giảm dần 2 hoặc 3 phần tử cũng được nhận diện đúng.

## 4. Danh sách lỗi và dữ liệu làm lộ

Tổng cộng có 3 lỗi.

| Lỗi | Dòng sai | Dữ liệu nhỏ nhất làm lộ |
|---|---|---|
| Truy cập ngoài list | for k in range(len(prices)) | [120]: k = 0 nhưng không có prices[1] |
| Tính cả hai giá bằng nhau | if prices[k] >= prices[k + 1] | [99, 99]: sau khi sửa phạm vi, đếm 1 thay vì 0 |
| Kiểm tra sai thứ tự các nhánh | if bad == len(prices) - 1 đứng trước if bad == 0 | [120]: sau khi sửa lỗi phạm vi, gợi ý đảo list |

Hai lỗi cuối được xét sau khi sửa lỗi truy cập ngoài list.

## 5. List xếp ngược

Với n >= 2 phần tử giảm dần nghiêm ngặt (không có hai giá bằng nhau), mọi cặp kề nhau đều lệch, tức có n - 1 cặp. Đảo list là đủ để có thứ tự tăng dần, mất O(n) thời gian.

Bubble sort phải so sánh n(n - 1)/2 lần trên list giảm dần. Với n = 1000:

1000 × 999 / 2 = 499.500 phép so sánh.

Trong khi đó, đảo tại chỗ chỉ cần 500 lần đổi chỗ cặp đầu - cuối và không phải so hai giá. Bước nhận diện xếp ngược cần 999 phép so sánh. Như vậy đo trước rồi đảo nhanh hơn về độ phức tạp so với Bubble sort O(n²).

## 6. Chi phí đo trước

List n phần tử cần max(n - 1, 0) phép so sánh kề nhau. Hàm count_out_of_order có thời gian O(n) và bộ nhớ phụ O(1).

Insertion sort trên list thực sự gần xếp xong (chỉ có ít cặp đảo thứ tự) cũng thường tốn cỡ n phép so sánh, nên đo trước có thể làm tổng chi phí tăng gần gấp đôi. Việc đo trước hữu ích nếu giúp tránh một lần sắp xếp hoặc chọn cách đảo list nhanh, nhưng không phải lúc nào cũng đáng làm nếu chỉ chọn Insertion sort. Hơn nữa, ít cặp kề lệch chưa chắc đồng nghĩa với ít lần dịch.

## 7. Một cặp lệch mà vẫn tốn nhiều

Ví dụ: [2, 3, 4, 5, 6, 1], n = 6.

Chỉ có một cặp kề sai thứ tự là (6, 1), nên hàm chọn Insertion sort.

- Bốn lượt chèn đầu tiên (3, 4, 5, 6): mỗi lượt một phép so sánh thất bại, tổng 4.
- Lượt chèn cuối: key = 1 phải so với 6, 5, 4, 3, 2. Có 5 phép so sánh, 5 lần dịch. Dừng khi j = -1.

Tổng là 4 + 5 = 9 phép so sánh dữ liệu, đã kiểm tra bằng hàm đếm Insertion của bài 4.

Một ví dụ mạnh hơn là [4, 5, 6, 1, 2, 3]. Chỉ có cặp (6, 1) lệch nhưng Insertion cần 13 phép so sánh. Nếu hai đoạn đã xếp có kích thước lớn và toàn bộ đoạn đầu lớn hơn đoạn sau, số lần dịch có thể tăng O(n²). Vì vậy số cặp kề lệch chỉ là một dấu hiệu để chọn cách xếp.

## 8. Bộ dữ liệu thử

Kết quả sau khi chạy thực tế hai hàm đã sửa:

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| [] | 0 — Đã xếp: không cần xếp | 0 — Đã xếp: không cần xếp |
| [120] | 0 — Đã xếp: không cần xếp | 0 — Đã xếp: không cần xếp |
| [99, 99] | 0 — Đã xếp: không cần xếp | 0 — Đã xếp: không cần xếp |
| [129, 99] | 1 — Xếp ngược: đảo list | 1 — Xếp ngược: đảo list |
| [75, 99, 99, 129, 149] | 0 — Đã xếp: không cần xếp | 0 — Đã xếp: không cần xếp |
| [259, 99, 389, 149, 459, 129] | 3 — Xáo trộn: sorted() | 3 — Xáo trộn: sorted() |

Cả 6 trường hợp cho kết quả đúng. Bộ kiểm tra pytest gốc cũng đạt 5/5 test.

# Phân tích và thiết kế: ước lượng thời gian chạy báo cáo đêm

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `normalize(complexity)` | Chuỗi độ phức tạp (str) | Chuỗi chuẩn trong SUPPORTED | " o(log N) " -> "O(log n)", "O( n log n )" -> "O(n log n)", "O(n²)" -> "O(n^2)"; không hỗ trợ (O(n^3), O(2^n)) -> None |
| `estimate_steps(complexity, n)` | Chuỗi độ phức tạp (str) và số dữ liệu n (int) | Số bước ước lượng dạng int (ít nhất 1) | n = 1 với O(log n) hoặc O(n log n) -> 1; n <= 0 hoặc không hỗ trợ -> None; n rất lớn (2.000.000 với O(n^2)) -> 4000000000000 |
| `growth_ratio(complexity, n1, n2)` | Chuỗi độ phức tạp (str), hai số n1 và n2 (int) | Tỉ số số bước làm tròn 1 chữ số thập phân (float) | Nếu n1 <= 0, n2 <= 0 hoặc độ phức tạp không hỗ trợ -> None |
| `fits_window(complexity, n, steps_per_second, seconds)` | Độ phức tạp (str), n, tốc độ, số giây (int) | Câu báo "Kịp: ..." hoặc "Không kịp: ..." | Không hỗ trợ -> "Không hỗ trợ độ phức tạp <chuỗi đã xóa khoảng trắng hai đầu>."; n <= 0 -> "Số lượng dữ liệu phải lớn hơn 0." |

## 2. Các bước chuẩn hóa
Bước 1: Xóa toàn bộ khoảng trắng trong chuỗi.
Bước 2: Đổi chữ o ở đầu thành O, đổi N thành n, đổi ² thành ^2.
Bước 3: So sánh với từng mẫu trong SUPPORTED (sau khi bỏ khoảng trắng của mẫu); khớp mẫu nào thì trả về đúng mẫu chuẩn đó, không khớp thì trả về None.

| Cách viết | Sau bước 1 | Sau bước 2 | Kết quả (bước 3) |
|---|---|---|---|
| " o(log N) " | "o(logN)" | "O(logn)" | "O(log n)" |
| "O( n log n )" | "O(nlogn)" | "O(nlogn)" | "O(n log n)" |
| "O(n²)" | "O(n²)" | "O(n^2)" | "O(n^2)" |

## 3. Mã giả của estimate_steps; vì sao dùng halvings
Nếu n <= 0 thì trả về None
standard = normalize(complexity)
Nếu standard là None thì trả về None
Nếu standard == "O(1)" thì steps = 1
Nếu standard == "O(log n)" thì steps = halvings(n)
Nếu standard == "O(n)" thì steps = n
Nếu standard == "O(n log n)" thì steps = n * halvings(n)
Nếu standard == "O(n^2)" thì steps = n * n
Nếu steps < 1 thì trả về 1, ngược lại trả về steps

Phải dùng lại hàm halvings thay vì tự tính math.log vì đề yêu cầu dùng phép tính số nguyên để tránh sai số số thực và khớp đúng định nghĩa số lần chia đôi nguyên ở bài học; ngoài ra khi n = 1 thì halvings(1) = 0 rõ ràng, còn số bước cuối cùng được chặn tối thiểu là 1.

## 4. growth_ratio của O(n) và O(log n)
Với O(n): số bước bằng đúng n, nên số bước với n2 chia cho số bước với n1 luôn bằng n2 / n1 (tăng tỉ lệ thuận theo n).
Với O(log n): số bước chỉ là số lần chia đôi n (khoảng log2(n)), khi n tăng nhiều lần thì số lần chia đôi chỉ cộng thêm một lượng nhỏ (ví dụ từ 1.000 lên 10.000 chỉ tăng từ 9 lên 13 lần), nên tỉ số 13 / 9 = 1.4 rất gần 1.

## 5. Độ phức tạp

| Hàm | Thời gian | Lý do |
|---|---|---|
| `halvings` | O(log n) | Mỗi vòng lặp chia đôi n cho tới khi n <= 1 |
| `estimate_steps` | O(log n) hoặc O(1) tùy lớp (tổng quát O(log n)) | Các lớp O(1), O(n), O(n^2) chỉ làm phép toán O(1); lớp O(log n) và O(n log n) gọi halvings(n) mất O(log n) |

Công cụ ước lượng O(n^2) với n = 2.000.000 vẫn chạy tức thì vì hàm chỉ thực hiện đúng 1 phép nhân n * n (O(1)) để tính ra con số 4.000.000.000.000 chứ không hề chạy vòng lặp 4.000 tỷ lần thật.

# Phân tích lỗi: nhật ký chuyến đi và mô phỏng mảng động

## 1. Các lần mở rộng khi mô phỏng 10 lần append

| Lần append thứ | size trước khi ghi | capacity cũ -> mới | Số tham chiếu phải chép |
|---|---|---|---|
| 2 | 1 | 1 -> 2 | 1 |
| 3 | 2 | 2 -> 4 | 2 |
| 5 | 4 | 4 -> 8 | 4 |
| 9 | 8 | 8 -> 16 | 8 |

Tổng cộng sau 10 lần append phải chép 1 + 2 + 4 + 8 = 15 tham chiếu

Dòng đếm sai: copies += 1 trong simulate_append chỉ cộng thêm 1 thay vì cộng size (tức copies += size)

## 2. Tổng số tham chiếu đã chép với n = 2^k; O(1) khấu hao

Với n = 2^k lần append (capacity ban đầu là 1), các lần mở rộng xảy ra khi size bằng 1, 2, 4, ..., 2^(k - 1) nên tổng số tham chiếu đã chép là 1 + 2 + 4 + ... + 2^(k - 1) = 2^k - 1 = n - 1

Cộng thêm n lần ghi phần tử mới thì tổng số thao tác cho n lần append là n + (n - 1) = 2n - 1 < 2n, chia đều cho n lần thì mỗi lần append chỉ tốn trung bình chưa tới 2 thao tác nên là O(1) khấu hao

## 3. Chi phí của log = log + [event]

Mỗi lần chạy log = log + [event] khi log đang có i phần tử thì phải tạo một list mới và chép lại toàn bộ i tham chiếu đang có cộng thêm 1 phần tử mới

Với 100.000 sự kiện thì tổng số tham chiếu phải chép là 0 + 1 + 2 + ... + 99.999 = 100.000 x 99.999 / 2 = 4.999.950.000 (khoảng 5 tỷ lần)

Độ phức tạp Big-O của build_log kiểu cũ là O(n^2)

## 4. Thời gian đo được

| Số sự kiện | Thời gian (giây) |
|---|---|
| 5.000 | 0.0224 |
| 10.000 | 0.0892 |
| 20.000 | 0.4736 |

Phiên bản Python và máy đo: Python 3.14.4 trên Windows

Khi n tăng gấp đôi thì thời gian chạy tăng khoảng 4 đến 5 lần, khớp với độ phức tạp O(n^2)

## 5. sys.getsizeof đo phần nào

sys.getsizeof(log) chỉ đo phần vỏ của list gồm header và vùng chứa các địa chỉ tham chiếu, không tính dung lượng các chuỗi bản ghi bên trong

Mỗi phần tử trong list chỉ là một con trỏ tham chiếu mất 8 byte nên dù bản ghi dài 1.000 ký tự thì getsizeof([record]) vẫn chỉ là 64 byte (56 byte vỏ list rỗng + 8 byte cho 1 ô tham chiếu), trong khi bản thân chuỗi dài đó tốn tới hơn 1.000 byte

## 6. Bộ dữ liệu thử

| Hàm | Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|---|
| simulate_append | n = 0 | (1, 0) | (1, 0) |
| simulate_append | n = 5 | (8, 7) | (8, 7) |
| simulate_append | n = 1000 | (1024, 1023) | (1024, 1023) |
| log_bytes | [] | 56 (bằng sys.getsizeof([])) | 56 |
| log_bytes | ["GB2001 " + "x" * 1000] | 1112 (64 + 1048) | 1112 |

# Phân tích lỗi: nhật ký chuyến đi và mô phỏng mảng động

## 1. Các lần mở rộng khi mô phỏng 10 lần append

| Lần append thứ | size trước khi ghi | capacity cũ → mới | Số tham chiếu phải chép |
|---|---|---|---|
| 2 | 1 | 1 → 2 | 1 |
| 3 | 2 | 2 → 4 | 2 |
| 5 | 4 | 4 → 8 | 4 |
| 9 | 8 | 8 → 16 | 8 |

Tổng số tham chiếu phải chép sau 10 lần append là 1 + 2 + 4 + 8 = 15 (capacity cuối là 16).

Dòng đếm sai: dòng `copies += 1` trong simulate_append. Dòng này chỉ đếm số lần mở rộng mảng chứ không cộng số phần tử hiện có cần chép sang vùng mới. Phải sửa thành `copies += size`.

## 2. Tổng số tham chiếu đã chép với n = 2^k; O(1) khấu hao

Với n = 2^k lần append (bắt đầu từ capacity = 1), các lần mở rộng xảy ra khi size bằng 1, 2, 4, ..., 2^(k-1).
Tổng số tham chiếu đã chép là: 1 + 2 + 4 + ... + 2^(k-1) = 2^k - 1 = n - 1.

Giải thích O(1) khấu hao: tính cả n lần ghi phần tử mới và n - 1 lần chép khi mở rộng, tổng cộng cho n lần append chỉ tốn 2n - 1 thao tác. Chia đều cho n lần thì trung bình mỗi lần append tốn chưa tới 2 thao tác (hằng số O(1)). Tuy thỉnh thoảng có 1 lần mở rộng phải chép nhiều phần tử, nhưng càng về sau số lần mở rộng càng thưa nên tính bình quân (khấu hao) mỗi lần append vẫn là O(1).

## 3. Chi phí của log = log + [event]

Mỗi khi danh sách log đang có i phần tử, lệnh `log = log + [event]` tạo ra một list mới và phải chép lại toàn bộ i tham chiếu cũ rồi thêm 1 phần tử mới.

Với 100.000 sự kiện, tổng số tham chiếu phải chép là: 0 + 1 + 2 + ... + 99.999 = 100.000 * 99.999 / 2 ≈ 5.000.000.000 (khoảng 5 tỷ lần chép).
Độ phức tạp thời gian: O(n^2).

## 4. Thời gian đo được

| Số sự kiện | Thời gian (giây) |
|---|---|
| 5.000 | 0,158 |
| 10.000 | 0,673 |
| 20.000 | 3,916 |

Phiên bản Python và máy đo: Python 3.13.13, Windows 11.

Nhận xét: khi số sự kiện tăng gấp đôi (từ 5.000 lên 10.000 rồi 20.000), thời gian chạy tăng khoảng 4 đến hơn 5 lần. Điều này khớp với độ phức tạp O(n^2) (n tăng 2 lần thì số bước tăng 4 lần, cộng thêm chi phí cấp phát bộ nhớ khi list lớn dần).

## 5. sys.getsizeof đo phần nào

sys.getsizeof(log) chỉ đo dung lượng của riêng cấu trúc list (phần đầu và mảng chứa các tham chiếu trỏ tới phần tử), không tính dung lượng của các đối tượng mà list trỏ tới.

Vì vậy một list chỉ chứa 1 chuỗi dài 1.000 ký tự thì trong list vẫn chỉ lưu đúng 1 tham chiếu (8 byte trên máy 64-bit), nên sys.getsizeof([record]) rất nhỏ (khoảng 64 byte). Muốn tính đúng tổng dung lượng phải cộng thêm sys.getsizeof(record) của từng bản ghi trong list.

## 6. Bộ dữ liệu thử

| Hàm | Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|---|
| simulate_append | simulate_append(5) | (8, 7) | (8, 7) |
| simulate_append | simulate_append(1000) | (1024, 1023) | (1024, 1023) |
| log_bytes | log_bytes(["GB2001 " + "x" * 1000]) | sys.getsizeof([record]) + sys.getsizeof(record) (> 1000 byte) | Đạt (1112 byte) |

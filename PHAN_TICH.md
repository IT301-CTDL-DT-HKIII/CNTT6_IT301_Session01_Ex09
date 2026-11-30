# Phân tích và thiết kế: khung giờ cao điểm

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `parse_hour(text)` | text (str, hoặc kiểu khác nếu dữ liệu lỗi) | int từ 0 đến 23 | Bẫy 1 (" 09:05 "): 9. Bẫy 2 ("24:10", "07:60", "9:05", "ab:cd", ""): None |
| `count_by_hour(times)` | times (danh sách các chuỗi thời điểm) | bộ (list 24 số nguyên, số dòng lỗi) | Bẫy 1: cộng vào ô giờ 9. Bẫy 2: tăng biến đếm dòng lỗi. Bẫy 5 (rỗng/toàn lỗi): list 24 số 0 và số dòng lỗi |
| `peak_hour_message(times)` | times (danh sách các chuỗi thời điểm) | str thông báo khung giờ cao điểm, số đơn và số dòng lỗi | Bẫy 3 (bằng nhau): chọn giờ sớm hơn. Bẫy 4 (giờ 1 chữ số): định dạng 2 chữ số (00:00 - 00:59, 08:00 - 08:59). Bẫy 5: "Chưa có đơn hàng hợp lệ. Bỏ qua <m> dòng lỗi." |

## 2. Vì sao 24 ô đếm là đủ; các ô khác 0 sau kịch bản chạy thử

Một ngày có cố định 24 khung giờ tròn từ 0 đến 23 và bài toán chỉ cần biết tổng số đơn theo từng giờ để tìm giờ cao điểm, không cần lưu chi tiết từng đơn hay phút đặt hàng nên chỉ cần dùng mảng 24 ô đếm là đủ.

Với danh sách times trong kịch bản chạy thử có 3 dòng lỗi ("24:10", "07:60", "9:05"), các ô khác 0 là:

| Giờ | Số đơn |
|---|---|
| 9 | 1 |
| 13 | 2 |
| 20 | 3 |
| 21 | 2 |

## 3. Các bước kiểm tra trong parse_hour

1. Kiểm tra dữ liệu đầu vào có phải chuỗi không, sau đó xóa khoảng trắng hai đầu bằng strip().
2. Kiểm tra độ dài chuỗi sau khi cắt phải đúng bằng 5 và ký tự ở vị trí index 2 phải là dấu hai chấm.
3. Tách 2 ký tự đầu làm phần giờ, 2 ký tự cuối làm phần phút và kiểm tra cả hai đều là chữ số bằng isdigit().
4. Chuyển giờ và phút sang số nguyên bằng int(), kiểm tra giờ nằm trong khoảng 0 đến 23 và phút nằm trong khoảng 0 đến 59.
5. Nếu đạt hết thì trả về số nguyên giờ, ngược lại trả về None.

Phải kiểm tra độ dài và dấu hai chấm trước khi gọi int() vì nếu gặp chuỗi rỗng, chuỗi chữ như "ab:cd" hoặc chuỗi thiếu ký tự như "9:05", việc cắt chuỗi và ép kiểu int() sẽ gây lỗi ValueError làm dừng chương trình.

## 4. Mã giả của peak_hour_message

HAM peak_hour_message(times):
    counts, invalid_count <- count_by_hour(times)
    peak_hour <- -1
    max_orders <- 0

    VOI hour TU 0 DEN 23:
        NEU counts[hour] > max_orders THI:
            max_orders <- counts[hour]
            peak_hour <- hour

    NEU max_orders == 0 THI:
        TRA VE "Chưa có đơn hàng hợp lệ. Bỏ qua " + invalid_count + " dòng lỗi."

    TRA VE "Giờ cao điểm: " + dinh_dang_2_chu_so(peak_hour) + ":00 - " + dinh_dang_2_chu_so(peak_hour) + ":59 (" + max_orders + " đơn). Bỏ qua " + invalid_count + " dòng lỗi."

Chỗ bảo đảm chọn khung giờ sớm hơn khi có hai khung giờ bằng số đơn nằm ở điều kiện so sánh lớn hơn hẳn (counts[hour] > max_orders) khi duyệt hour tăng dần từ 0 đến 23, nhờ vậy các giờ phía sau có số đơn bằng max_orders sẽ không ghi đè giờ sớm hơn trước đó.

## 5. Độ phức tạp

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `parse_hour` | O(1) | O(1) |
| `count_by_hour` | O(n) | O(1) |
| `peak_hour_message` | O(n) | O(1) |

So với cách lưu tất cả các giờ rồi sắp xếp:
Cách lưu tất cả các giờ hợp lệ vào một danh sách rồi sắp xếp sẽ tốn thời gian O(n log n) và bộ nhớ phụ O(n) vì kích thước danh sách tăng theo số đơn hàng. Trong khi đó, cách dùng 24 ô đếm chỉ duyệt danh sách đúng một lượt nên thời gian là O(n), và mảng đếm luôn cố định 24 phần tử nên bộ nhớ phụ chỉ là O(1), tiết kiệm bộ nhớ và chạy nhanh hơn nhiều khi gian hàng có hàng trăm nghìn đơn.

## 6. Thêm khung giờ vắng nhất

Để xem thêm khung giờ vắng nhất trong các giờ có ít nhất một đơn, cần thêm bước duyệt hour từ 0 đến 23 trên mảng counts đã có, chỉ xét các ô thỏa mãn counts[hour] > 0 để tìm giá trị nhỏ nhất (dùng điều kiện counts[hour] < min_orders để nếu có hai giờ cùng ít đơn nhất thì vẫn giữ khung giờ sớm hơn).

Độ phức tạp của giải pháp không thay đổi, thời gian vẫn là O(n) và bộ nhớ phụ vẫn là O(1) vì thao tác tìm khung giờ vắng nhất chỉ quét qua cố định 24 ô đếm.
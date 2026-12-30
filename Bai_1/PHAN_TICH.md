# Phân tích lỗi: gộp lịch nhiều bến

## 1. Chạy tay mã hiện tại với ba bến

khởi tạo result = ['05:30', '09:15', '22:00']

| k | Hai list đem trộn | result sau vòng |
|---|---|---|
| 1 | ['05:30', '09:15', '22:00'] và ['06:00', '13:00'] | ['05:30', '06:00', '09:15', '13:00', '22:00'] |

bến an sương ['07:00', '10:30', '23:00'] không bao giờ được trộn vì vòng lặp dùng range từ 1 đến len - 1 nên dừng trước chỉ số cuối 2

## 2. Các giá trị k theo số bến

- 1 bến: range từ 1 đến 0 nên không có giá trị k nào
- 2 bến: range từ 1 đến 1 nên không có giá trị k nào
- 3 bến: k = 1
- 4 bến: k = 1, 2

## 3. Lỗi làm đổi lịch gốc

- khi chỉ có 1 bến: lệnh result = schedules[0] trỏ trực tiếp tới list gốc, vòng lặp chạy 0 lần nên hàm trả về chính list gốc đó, khiến thao tác thêm 21:00 sửa luôn lịch gốc
- khi có từ 2 bến trở lên khi vòng lặp chạy merge: hàm merge luôn tạo list mới rồi gán lại cho result nên tách khỏi list gốc, việc thêm chuyến sau đó không ảnh hưởng lịch gốc

## 4. Lỗi ngày nghỉ lễ và giá trị khởi đầu đúng

- dòng gây IndexError ngày nghỉ lễ là result = schedules[0] vì schedules rỗng không có phần tử chỉ số 0
- giá trị khởi đầu đúng là result = [] cùng vòng lặp duyệt từ 0 đến len - 1
- giải thích: không truy cập schedules[0] nên đầu vào rỗng trả về [] không lỗi, duyệt đủ mọi chỉ số nên không bỏ sót bến cuối, đồng thời gọi merge với [] ngay từ bến đầu tiên nên 1 bến cũng luôn tạo list mới tách biệt khỏi lịch gốc

## 5. Các lần gọi merge sau khi sửa

- lần 1: merge [], ['05:30', '09:15', '22:00'] tốn 0 phép so sánh
- lần 2: merge ['05:30', '09:15', '22:00'], ['06:00', '13:00'] tốn 4 phép so sánh
- lần 3: merge ['05:30', '06:00', '09:15', '13:00', '22:00'], ['07:00', '10:30', '23:00'] tốn 7 phép so sánh

## 6. Số phép so sánh của trộn lần lượt

- với k bến mỗi bến m chuyến, lần đầu trộn [] tốn 0, các lần sau từ i = 2 đến k tốn nhiều nhất i*m - 1 phép so sánh
- tổng nhiều nhất là m * k^2 / 2 + m * k / 2 - m - k + 1 phép so sánh
- k = 3, m = 50: 0 + 99 + 149 = 248 phép so sánh
- k = 30, m = 50: 0 + 99 + 149 + ... + 1499 = 23171 phép so sánh

## 7. So với nối rồi Merge sort

- đặt tổng số chuyến N = k * m, nối mọi list tốn O N và Merge sort tốn O N log N, tổng cộng O k*m log k*m
- cách nối rồi Merge sort tốt hơn trộn lần lượt có độ phức tạp O k^2 * m khi số bến k lớn hơn nhiều so với log N, chẳng hạn k = 30, m = 50 thì Merge sort nhanh hơn rõ rệt

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| [] | [] | [] |
| [['08:00', '20:00']] | ['08:00', '20:00'] | ['08:00', '20:00'] |
| [['06:00', '12:00'], ['05:00', '10:00']] | ['05:00', '06:00', '10:00', '12:00'] | ['05:00', '06:00', '10:00', '12:00'] |
| [['05:00', '09:00'], [], ['07:00']] | ['05:00', '07:00', '09:00'] | ['05:00', '07:00', '09:00'] |

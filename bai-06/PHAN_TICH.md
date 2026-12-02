# Phân tích và thiết kế: sổ quỹ Circle K

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | Cách xem, k (số nguyên) | Toàn bộ sổ kèm số dư hoặc k giao dịch mới nhất | Lỗi: Số giao dịch phải là số nguyên dương |
| 2 | Loại (chuỗi), số tiền (số nguyên) | Mã mới và số dư | Báo sai loại, sai số tiền hoặc không đủ tiền, giữ nguyên sổ |
| 3 | Cách báo cáo (chuỗi) | Tổng thu, chi, số dư hoặc top 3 khoản chi | Chưa có khoản chi nào nếu không có khoản chi |
| 4 | Không cần nhập | Bảng thời gian và kích thước list | Không có |
| 5 | Không cần nhập thêm | Số dư cuối ca và lời chào | Không có |
| Menu chính, menu phụ | Lựa chọn (chuỗi) | Chạy chức năng đã chọn | Báo lựa chọn không hợp lệ và quay lại menu |

Chi bằng số dư vẫn hợp lệ, các khoản chi bằng nhau giữ thứ tự cũ

## 2. Luồng chương trình

- Tạo sổ mẫu và in menu
- Nhập lựa chọn, kiểm tra dữ liệu rồi thực hiện chức năng
- Nếu sai thì báo lỗi và quay lại menu
- Chọn 5 thì in số dư cuối và thoát

## 3. Hai cách tính số dư từng dòng

| Cách | Số phép cộng hoặc trừ với n giao dịch | Big-O | Ước tính với 40.000 |
|---|---|---|---|
| Cộng lại từ đầu cho mỗi dòng | n(n+1)/2 | O(n²) | 800.020.000 phép, khoảng 30,5 giây |
| Một lượt duyệt | n | O(n) | 40.000 phép, khoảng 1,52 ms |

Cách một lượt chỉ cần cập nhật số dư sau mỗi giao dịch, nhanh hơn vì không tính lại các dòng trước

Thời gian trên ước tính theo tốc độ đo balance, chưa tính chi phí tạo list kết quả

## 4. Số đo trên máy của bạn

| n | Tính số dư (ms) | getsizeof list sổ (byte) |
|---|---|---|
| 20.000 | 0,79 | 173016 |
| 40.000 | 1,52 | 351064 |
| 80.000 | 3,10 | 711960 |

Nhận xét: n tăng gấp đôi thì thời gian tăng khoảng 1,93 và 2,03 lần, kích thước list tăng khoảng 2,03 lần, phù hợp O(n)

getsizeof chỉ tính kích thước list ngoài, không tính các list con

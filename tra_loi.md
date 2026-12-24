
## 1. Số dòng của danh sách điều hướng và danh sách nhãn
Thành phần| Màn hình 390px| Màn hình 1280px
|---|---|---|
Danh sách điều hướng| 2 dòng (y=62.4;y=96)| 1 dòng (3 liên kết rồi 1 liên kết) (y=62.4)
Danh sách nhãn| 6 dòng (y=312.5; y=355.7; y=398.9; y=442.1; y=485.3; y=528.5)| 2 dòng (y=242.5; y=285.7)
## 2. Nguyên nhân danh sách nhãn ban đầu làm trang cuộn ngang

Danh sách nhãn ban đầu có tổng chiều rộng các mục lớn hơn chiều rộng màn hình nhưng chưa được phép xuống dòng bằng `flex-wrap: wrap`, khiến nội dung tràn ra ngoài viewport và xuất hiện thanh cuộn ngang.

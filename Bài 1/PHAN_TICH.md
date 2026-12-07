# Phân tích và thiết kế: đơn giao trong ngày GHTK

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) |     Kết quả in ra khi hợp lệ     | Thông báo trong các bẫy |
|-----------|---------------------|----------------------------------|-------------------------|
|     1     |        string       |        Danh sách đơn hàng        |        Không có         |
|     2     |        string       | Hiện thông tin đơn hàng mới thêm | Mã trống, mã đã tồn tại,|
|           |                     |                                  | người nhận trống, quận  |
|           |                     |                                  | trống, tiền thu hộ không| 
|           |                     |                                  | phải số nguyên không âm |
|     3     |        string       |     Hiển thị đơn hàng theo mã    | Mã tra cứu không chuẩn  |
|           |                     |                                  |    hoặc không có        |
|     4     |        string       |    Số lượng đơn thuộc quận đó    |        Không có         |
|   Menu    |        string       |          Thông tin menu          | Lựa chọn menu không hợp |
|           |                     |                                  |           lệ            |
|-----------|---------------------|----------------------------------|-------------------------|

## 2. Luồng chương trình
- Hệ thống khởi tạo danh sách đơn hàng bằng hàm make_orders(), sau đó hiện thị menu.
- Người dùng chọn từ 1 đến 5.
- Chức năng 1: Hiển thị danh sách
- Chức năng 2: Yêu cầu người dùng nhập mã, người nhận, quận, tiền thu hộ. Nếu hợp lệ thì thêm vào cuối danh sách
  nếu không hợp lệ thì thông báo lỗi.
- Chức năng 3: Yêu cầu người dùng nhập mã đơn, sau đó tìm kiếm từ đầu danh sách là đếm số lần so sánh mã. Nếu tìm
  thấy mã thì hiển thị thông tin đơn hàng, nếu không tìm thấy thì hiển thị `Không tìm thấy đơn <mã>`, kèm số lần so sánh mã.
- Chức năng 4: Yêu cầu người dùng nhập tên quận, sau đó duyệt danh sách để đếm số đơn thuộc cuộn đó. Nếu tìm thấy
thì hiển thị `Quận <tên> có <k> đơn`, nếu không tìm thấy thì thông báo không tìm thấy quận đó.
- Chức năng 5: Thoát chương trình.


## 3. Số lần so sánh của tra cứu

| Trường hợp  | 5 đơn mẫu | n đơn |
|-------------|-----------|-------|
| Mã ở đầu    |     1     |   1   |
| Mã ở cuối   |     5     |   n   |
| Mã không có |     5     |   n   |


## 4. Big-O

| Chức năng | Big-O thời gian |                    Lý do                      |
|-----------|-----------------|-----------------------------------------------|
|     1     |       O(n)      | Duyệt toàn bộ danh sách                       |
|     2     |       O(n)      | Duyệt toàn bộ danh sách để kiểm tra đơn trùng |
|     3     |       O(n)      | Đây là thuật toán Linear Search               |
|     4     |       O(n)      | Duyệt toàn bộ danh sách                       |
# Phân tích và thiết kế: kho sách Fahasa

## 1. Input / Output

| Chức năng       | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ                                              | Thông báo trong các bẫy                |
|-----------------|---------------------|-----------------------------------------------------------------------|----------------------------------------|
| 1. Xem kho sách |Không                |Danh sách sách, tổng số đầu sách, tổng số cuốn và tổng giá trị tồn kho |Kho sách đang trống                     |
| 2. Nhập sách    |string,number        |thêm sách mới khi chưa có mã, có rồi thì cộng số lượng sách đó vào     |nhập sai,nhập trùng,ko nhập             |
| 3. Bán sách     |string,number        |Số lượng sách còn lại sau khi bán                                      |nhập sai,nhập mà ko có mã               |
| 4. Top 3        |không                |Danh sách 3 sách có số lượng lớn nhất                                  |Kho sách trống, nếu ít hơn thì hiện hết |
| Menu            |string               |Thực hiện chức năng tương ứng. Nếu chọn 5 thì thoát chương trình       |Lựa chọn không hợp lệ, vui lòng nhập số |

## 2. Luồng chương trình

Khởi tạo danh sách kho sách bằng hàm make_books().
Sử dụng vòng lặp while để hiển thị menu và nhập lựa chọn.
Xử lý theo từng lựa chọn:

- Chọn 1: hiển thị thông tin, tính tổng số đầu sách, tổng số cuốn và tổng giá trị tồn kho.
- Chọn 2: Nhập mã sách, chuẩn hóa mã. Tìm kiếm mã trong kho. Nếu đã có thì nhập thêm số lượng và cộng dồn. Nếu chưa có thì nhập tên, giá bán, số lượng và thêm vào kho sau khi kiểm tra dữ liệu.
- Chọn 3: Nhập mã sách và số lượng bán. Kiểm tra sách có tồn tại không, số lượng có hợp lệ không và có vượt quá số tồn không. Nếu hợp lệ thì trừ số lượng bán khỏi số tồn.
- Chọn 4: Sắp xếp danh sách theo số lượng tồn giảm dần, sau đó lấy tối đa 3 đầu sách đầu tiên.
- Chọn 5: In thông báo Đã đóng sổ kho. Hẹn gặp lại! và kết thúc vòng lặp.
- Lựa chọn khác: In thông báo lựa chọn không hợp lệ.
Nếu dữ liệu không hợp lệ thì thông báo lỗi, giữ nguyên dữ liệu kho và không kết thúc chương trình
Quay lại menu sau khi thực hiện xong chức năng, trừ khi chọn thoát.

## 3. Top 3 và thứ tự của kho; bộ nhớ phụ

Không được sử dụng sort() trực tiếp trên danh sách kho vì hàm này sẽ làm thay đổi thứ tự ban đầu của các đầu sách.
Em sử dụng hàm sorted() để tạo ra một danh sách mới, được sắp xếp theo số lượng tồn giảm dần. Sau đó lấy 3 phần tử đầu tiên.
sorted[books, key=lambda book: book[2], reverse=True](:3)
Hàm sorted() có tính ổn định nên những đầu sách có số lượng tồn bằng nhau vẫn giữ nguyên thứ tự tương đối trong kho.
Gọi n là số đầu sách trong kho:

- Tạo danh sách đã sắp xếp: O(n) bộ nhớ phụ.
- Lấy 3 phần tử đầu tiên: O(1) bộ nhớ phụ.
- Tổng bộ nhớ phụ: O(n) + O(1) = O(n).

## 4. Big-O

| Chức năng                   | Big-O thời gian | Lý do                                                                                                      |
|-----------------------------|-----------------|------------------------------------------------------------------------------------------------------------|
|1. Xem kho sách              |O(n)             |Duyệt qua n đầu sách để hiển thị thông tin và tính tổng                                                     |
|2. Nhập sách                 |O(n)             |Duyệt tối đa n đầu sách để tìm kiếm mã. Cập nhật số lượng mất O(1), thêm cuối danh sách mất O(1) trung bình |
|3. Bán sách                  |O(n)             |Duyệt tối đa n đầu sách để tìm mã sách, sau đó kiểm tra và cập nhật số lượng mất O(1)                       |
|4. Top 3 sách tồn nhiều nhất |O(n logn)        |Sử dụng sorted() để sắp xếp n phần tử, tốn O(n logn), sau đó lấy 3 phần tử đầu mất O(1)                     |

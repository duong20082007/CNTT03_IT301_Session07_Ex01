# Phân tích và thiết kế: quầy thuốc Long Châu

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 |không cần nhập thêm |In từng thuốc và dòng 'đang lưu...' |quầy có ô trống chỉ lấy size thuốc đang lưu, kh lấy các ô None dư thừa |
| 2 |Mã thuốc: str, tên thuốc: str, số hộp: number |Mã đã có: cộng dồn số hộp và in '...', mã mời: thêm vào cuối và in '...' |Mã sai định dạng '...', số hộp không nguyên dương '...' |
| 3 |Mã thuốc: str |In 'Vị trí <i>: <tên>, còn <n> hộp' |Mã không có trên quầy in '...' với k bằng toàn bộ size() hiện tại |
| 4 |Mã thuốc: str, số hộp bán: number |Trừ số hộp và in '...' |Mã không có: '...', số hộp sai: '...', bán quá số tồn: '...' |
| Menu |Lựa chọn chức năng: str |Chạy chức năng tương ứng: chọn 5 thì in ra quầy đã đóng và dừng |Nhập sai in '...' |

## 2. Luồng chương trình
1. Khởi tạo quầy thuốc mẫu ban đầu bằng make_shelf()
2. Bắt đầu vòng lặp vô hạn để hiển thị 5 chức năng và đọc lựa chọn
3. Kiểm tra lựa chọn: 
    - CHọn 1: Lấy danh sách hiện có qua make_shelf() in từng thuốc kèm số thứ tự và trạng thái 'size/capacity' cùng số lần chép copies
    - Chọn 2: Nhập mã thuốc, tên thuốc, số hộp rồi gọi receive(). Nếu mã đã tồn tại thì cộng dồn số hộp, nếu mã mới và hợp lệ thì thêm vào cuối. Lỗi nhập liệu được bắt qua ValueError và in '...'
    - Chọn 3: Đặt lại shelf.checks = 0, nhập mã thuốc và gọi hàm shelf.find() để tìm vị trí đầu tiên, in vị trí hoặc thông báo không tìm thấy kèm số lần so sánh
    - CHọn 4: Nhập mã thuốc và số lần cần bán, gọi hàm sell() để kiểm tra tồn kho và trừ số lượng. Lỗi được bắt qua ValueError và in ... 
    - CHọn 5: In lời chào đóng quầy và thoát vòng lặp
    - Nhập sai: In thông báo nhắc nhập lại và quay về bước 2

## 3. Mảng động khi thêm 1 đến 9 thuốc

| Lần thêm | size | capacity | copies |
|---|---|---|---|
| 1 |1 |1 |0 |
| 2 |2 |2 |1 |
| 3 |3 |4 |3 |
| 4 |4 |4 |3 |
| 5 |5 |8 |7 |
| 6 |6 |8 |7 |
| 7 |7 |8 |7 |
| 8 |8 |8 |7 |
| 9 |9 |16|15|

Tổng số lần chép khi thêm n thuốc:

## 4. Tìm theo mã và Big-O

| Thao tác | Big-O | Lý do |
|---|---|---|
|append kh đổi vùng |O(1) |Vùng lưu trữ còn ô trống nên chỉ gán trực tiếp self._data[self._size]=item và tăng self._size |
|append đổi vùng |O(n) |Phải cấp phát mảng mới kích thước $2n$ và chép toàn bộ $n$ phần tử hiện có sang vùng mới |
|find |O(n) |Duyệt tuần tự từ đầu đến cuối mảng để so sánh mã thuốc |
|items |O(n) |Tạo danh sách kết quả độ dài size và sao chép lần lượt $n$ phần tử đang lưu sang |

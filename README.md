Hướng Dẫn Sử Dụng Mã Nguồn: Thuật Toán Dijkstra
Tệp thuattoandijkstra.py cung cấp một bản triển khai gọn nhẹ và dễ hiểu của thuật toán Dijkstra bằng Python. Chương trình giúp tính toán và tìm ra đường đi ngắn nhất giữa các đỉnh trong một đồ thị (hoặc bản đồ) có trọng số.

🛠 Yêu Cầu Hệ Thống
Môi trường: Máy tính cần cài đặt Python 3.x.

Thư viện: Không yêu cầu cài đặt thêm bất kỳ thư viện bên ngoài (third-party libraries) nào. Mã nguồn chỉ sử dụng thư viện heapq có sẵn trong thư viện tiêu chuẩn của Python.

🚀 Cách Chạy Chương Trình
Lưu đoạn mã vào một tệp với tên là thuattoandijkstra.py.

Mở Terminal (trên macOS/Linux) hoặc Command Prompt / PowerShell (trên Windows).

Di chuyển đến thư mục chứa tệp mã nguồn.

Chạy lệnh sau:

Bash
python thuattoandijkstra.py
Chương trình sẽ tự động thực thi với đồ thị mẫu đã cấu hình sẵn và in kết quả ra màn hình với giao diện dễ nhìn:

Plaintext
==================================================
 TÌM ĐƯỜNG ĐI NGẮN NHẤT (THUẬT TOÁN DIJKSTRA)
==================================================
📍 Điểm bắt đầu: C
🎯 Điểm đích:    E
--------------------------------------------------
🛣️ Lộ trình: C ➔ A ➔ B ➔ E
⏱️ Tổng chi phí: 5
==================================================
🧩 Cấu Trúc Mã Nguồn
Mã nguồn được chia thành hai hàm chính nhằm tách biệt logic xử lý:

dijkstra_general(graph, start):

Chức năng: Thực hiện quá trình nới lỏng (relaxation) để tìm khoảng cách ngắn nhất từ start đến tất cả các đỉnh còn lại trong đồ thị.

Trả về: Hai từ điển dist (chứa tổng chi phí ngắn nhất) và parent (lưu lại đỉnh liền trước để phục vụ việc truy vết).

get_shortest_path(parent, start, target):

Chức năng: Sử dụng từ điển parent sinh ra từ hàm trên để lần ngược lại từ đích về điểm xuất phát, qua đó xây dựng lên lộ trình cụ thể.

Trả về: Danh sách các đỉnh biểu diễn lộ trình đi, hoặc một danh sách rỗng [] nếu không có đường nối.

⚙️ Hướng Dẫn Tùy Chỉnh Bản Đồ
Bạn có thể áp dụng thuật toán này vào bài toán thực tế của mình bằng cách thay đổi các biến ở phần cuối của mã (bên trong khối if __name__ == "__main__":).

1. Thay Đổi Cấu Trúc Đồ Thị
Đồ thị được thiết kế dưới dạng từ điển lồng nhau (nested dictionary), trong đó khóa (key) là tên đỉnh, và giá trị (value) là một từ điển chứa các đỉnh kề và trọng số tương ứng.

Chỉnh sửa biến my_map để định nghĩa lại bản đồ:

Python
my_map = {
    'Trạm 1': {'Trạm 2': 10, 'Trạm 3': 15},
    'Trạm 2': {'Trạm 1': 10, 'Trạm 4': 12},
    'Trạm 3': {'Trạm 1': 15, 'Trạm 4': 2},
    'Trạm 4': {'Trạm 2': 12, 'Trạm 3': 2}
}
Lưu ý: Nếu đường đi là 2 chiều, bạn cần khai báo liên kết ở cả hai đỉnh (ví dụ: A -> B và B -> A).

2. Thiết Lập Điểm Đi Và Đến
Đổi giá trị chuỗi (string) của hai biến này sao cho khớp với tên các đỉnh đã khai báo trong bản đồ của bạn:

Python
diem_bat_dau = 'Trạm 1'
diem_dich = 'Trạm 4'

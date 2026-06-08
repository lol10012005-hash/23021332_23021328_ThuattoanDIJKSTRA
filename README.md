markdown_content = """# 🚀 Thuật Toán Dijkstra - Tìm Đường Đi Ngắn Nhất

![Python Version](https://img.shields.io/badge/python-3.x-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

Dự án này cung cấp một bản triển khai thuật toán **Dijkstra** tối ưu bằng ngôn ngữ Python, sử dụng hàng đợi ưu tiên (`Min-Heap` thông qua thư viện `heapq`). Chương trình giúp tính toán khoảng cách ngắn nhất và tự động truy vết lộ trình chi tiết từ một đỉnh nguồn đến các đỉnh khác trong đồ thị có trọng số không âm.

---

## ✨ Tính Năng Nổi Bật

- **Hiệu năng tối ưu:** Tận dụng cấu trúc dữ liệu `Min-Heap` giúp giảm độ phức tạp thời gian xuống còn $O((V + E) \\log V)$, phù hợp cho các đồ thị có kích thước lớn.
- **Cấu trúc dữ liệu trực quan:** Đồ thị đầu vào được biểu diễn dưới dạng từ điển lồng nhau (`nested dictionary`), giúp việc khai báo các đỉnh và trọng số cạnh trở nên rõ ràng, dễ hiểu.
- **Tự động truy vết (Path Tracing):** Không chỉ trả về tổng chi phí/khoảng cách, thuật toán còn cung cấp chính xác chuỗi các nút cần đi qua từ điểm bắt đầu đến điểm đích.

---

## 🛠 Yêu Cầu Hệ Thống

- **Ngôn ngữ:** Python 3.6 trở lên.
- **Thư viện:** Chỉ sử dụng thư viện tiêu chuẩn (`heapq`), hoàn toàn **không cần** cài đặt thêm bất kỳ gói mở rộng nào từ bên ngoài (`pip`).

---

## 🚀 Hướng Dẫn Cài Đặt Và Chạy

### 1. Tải mã nguồn về máy
Bạn có thể sao chép trực tiếp nội dung tệp `thuattoandijkstra.py` hoặc tải về thông qua Git (nếu mã nguồn được đẩy lên kho lưu trữ):

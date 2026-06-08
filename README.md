# 🚀 Dijkstra Pathfinding Algorithm

![Python Version](https://img.shields.io/badge/python-3.8+-blue.svg)
![Algorithm](https://img.shields.io/badge/algorithm-Dijkstra-orange.svg)
![Contributions welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

Một bản triển khai gọn nhẹ, tối ưu và dễ dàng mở rộng của thuật toán Dijkstra bằng Python. Dự án này cung cấp bộ công cụ giúp tính toán khoảng cách ngắn nhất và truy vết lộ trình trong các đồ thị có trọng số không âm.

Thuật toán đặc biệt hữu ích khi được tích hợp vào các hệ thống tự động hóa, quy hoạch quỹ đạo di chuyển, hoặc mô phỏng điều hướng.

---

## 📑 Mục lục
- [Tính năng nổi bật](#-tính-năng-nổi-bật)
- [Yêu cầu hệ thống](#-yêu-cầu-hệ-thống)
- [Cài đặt](#-cài-đặt)
- [Hướng dẫn sử dụng](#-hướng-dẫn-sử-dụng)
- [Ứng dụng thực tế: Điều hướng Robot](#-ứng-dụng-thực-tế-điều-hướng-robot)
- [Phân tích hiệu năng](#-phân-tích-hiệu-năng)
- [Đóng góp](#-đóng-góp)
- [Tác giả](#-tác-giả)
- [Giấy phép](#-giấy-phép)

---

## ✨ Tính năng nổi bật

* **Hiệu năng cao:** Sử dụng cấu trúc dữ liệu Hàng đợi ưu tiên (Min-Heap) thông qua thư viện `heapq` của Python, giúp tối ưu hóa thời gian tính toán.
* **Truy vết lộ trình (Path Tracing):** Tự động lưu vết các đỉnh liền trước để xây dựng lộ trình chi tiết từ điểm xuất phát đến đích, thay vì chỉ trả về tổng chi phí.
* **Mở rộng linh hoạt:** Cấu trúc dữ liệu đồ thị linh hoạt (Dictionary lồng nhau), dễ dàng tích hợp vào các mảng dữ liệu lớn hơn hoặc nhận dữ liệu đầu vào từ file JSON/CSV.
* **Không phụ thuộc (Zero Dependencies):** Chỉ sử dụng thư viện tiêu chuẩn của Python.

---

## 🛠 Yêu cầu hệ thống

* **Môi trường:** Python 3.6 trở lên.
* **Hệ điều hành:** Đa nền tảng (Windows, macOS, Linux).

---

## ⚙️ Cài đặt

Dự án không yêu cầu cài đặt qua `pip`. Bạn chỉ cần clone kho lưu trữ về máy:

```bash
git clone [https://github.com/your-username/dijkstra-python.git](https://github.com/your-username/dijkstra-python.git)
cd dijkstra-python

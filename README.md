1. Khởi chạy hệ thống

Mở terminal tại thư mục chứa file docker-compose.yml và chạy lệnh:

docker-compose up -d


2. Cấu hình Prometheus Data Source trên Grafana

Mở trình duyệt và truy cập vào địa chỉ http://localhost:3000.

Đăng nhập với tài khoản mặc định (admin / admin), có thể chọn Skip ở bước yêu cầu đổi mật khẩu.

Ở thanh menu bên trái, vào Connections -> Data sources (hoặc Configuration -> Data sources tùy phiên bản).

Chọn Add data source -> tìm và chọn Prometheus.

Tại mục Prometheus server URL, điền địa chỉ: http://prometheus:9090.

Kéo xuống cuối trang, nhấn Save & test. Nếu hiện thông báo xanh "Successfully queried the Prometheus API" là đã kết nối thành công.

3. Giải thích: Tại sao dùng http://prometheus:9090 thay vì http://localhost:9090?

Đáp án đúng: http://prometheus:9090

Lý do:

Trong Docker, mỗi container chạy độc lập với một không gian mạng (network namespace) riêng. Nếu dùng localhost:9090 trong cấu hình của Grafana, Grafana sẽ tự tìm cổng 9090 bên trong chính container của nó (nơi không có service nào chạy) và báo lỗi Connection refused.

Vì cả hai container được khai báo chung một mạng bridge (monitoring) trong docker-compose.yml, hệ thống Internal DNS của Docker sẽ tự động phân giải tên service (prometheus) thành địa chỉ IP nội bộ của container Prometheus. Do đó, các service có thể gọi trực tiếp nhau qua tên service.
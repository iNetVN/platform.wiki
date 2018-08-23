Hàm kiểu Expose với mục tiêu trong hệ sinh thái, các ứng dụng muốn chia sẻ thông tin cho nhau. Các gọi hàm này từ một ứng dụng đến ứng dụng khác (với ngữ cảnh quyền truy cập hoặc không) để chia sẻ thông tin thì Expose sẽ hỗ trở cho mục tiêu này.

Ví dụ: function A (app1) calls function B (app2) mà cả hai ứng dụng app1 và app2 chạy trên nhiều máy khác nhau. Trong trường hợp này, service B sẽ được đánh dấu là @ExposeAnnotation(...)

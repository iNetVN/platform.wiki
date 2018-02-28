Kiến trúc trình diễn (iCloud Presentation Architecture) được thiết kế trên nền tảng Java Web Container mà chủ đạo là Tomcat. Bằng một chuổi các sự kiện xử lý trong kiến trúc này, một yêu cầu từ trình duyệt (hay từ các ứng dụng khác) sẽ được phân tích từ ngữ cảnh (các thiết bị, đặc tính yêu cầu…) qua vùng an toàn cho tời các bộ lộc (WAF - Web Application Firewall) thông minh. Ngữ cảnh của yêu cầu sau đó được "tạm lưu" nhằm tăng tốc độ xử lý cho các yêu cầu của nó sau đó và rồi gởi vào hệ thống "xử lý nghiệp vụ" của nền tảng iCloudPlatform. 


![Kiến trúc tổng thể của nền tảng trình diễn (iCloud Presentation Architecture)](https://github.com/iNetVN/platform/blob/master/images/render-flow.png?raw=true)

Các chuổi sự kiện trên có thể mô tả một cách tổng thể theo một hệ thống các khối ngôn ngữ (được che dấu trong kiến trúc iCloud Platform) mà có thể được cụ thể hoá theo sơ đồ khối bên dưới. Từ hệ thống phân tích thông tin của yêu cầu, các ngôn ngữ CSS được biên dịch và gởi vào trong phản hồi của yêu cầu tuỳ theo ngữ cảnh cho đến các dịch vụ (BO) được nhúng vào trang thông tin được phân tích sự phụ thuộc, quyền hạn thực thi… và cuối cùng là phản hồi thông tin chính xác đến hệ thống "trình diễn nội dung cuối". 

![Kiến trúc tổng thể của nền tảng trình diễn (iCloud Presentation Architecture)](https://github.com/iNetVN/platform/blob/master/images/render-architecture.png?raw=true)

Và mỗi khi một nghiệp vụ (BO) được xử lý,  iCloud Platform sẽ bắt tay vào phân tích ngữ cảnh của yêu cầu để xem xét quyền hạn trao đổi thông tin, các dich vụ phụ thuộc (ràng buộc lẫn nhau của các nghiệp vụ)… Các xâu chuổi hành động này có thể được đáp ứng một cách "đồng bộ" hoặc "không đồng bộ" tuỳ theo mỗi mục đích và sau đó đưa các kết quả về dịch vụ sau cùng của nền tảng. Tại đây, các đối tượng dữ liệu một lần nữa được chuyển đổi về các định dạng khác nhau (như JSON, XML,…) nhằm phù hợp với yêu cầu của hệ thống.

![Kiến trúc tổng thể của nền tảng trình diễn (iCloud Presentation Architecture)](https://github.com/iNetVN/platform/blob/master/images/render-architecture-1.png?raw=true)



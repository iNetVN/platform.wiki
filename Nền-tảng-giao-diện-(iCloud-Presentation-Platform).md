Ngôn ngữ lập trình là rào cản lớn nhất để người "_**không có cơ hội tiếp cận các công nghệ tiên tiến**_" hòa nhập các dịch vụ công nghệ mới nhất. Một khi người dùng mong muốn tích hợp các dịch vụ nào đó trên "đám mây" vào hệ thống của mình sẽ gặp rất nhiều rào cản của "ngôn ngữ" để giao tiếp. Các portal hiện nay phần lớn yêu cầu người dùng phải tìm hiểu rất nhiều các ngôn ngữ lập trình như Java, C#, ASPX, PHP, Scripting... để thiết lập các "dịch vụ riêng" cho mình.

Vượt qua tất cả mọi giới hạn về chuyên môn mà các kiến trúc hiện nay đang đòi hỏi, iCloud Presentation Platform cho phép người dùng sử dụng ngôn ngữ scripting đơn giản để liên kết dịch vụ, tạo ra các widget (xem như là các mảnh ghép trong một hệ thống giao diện) mà từ đó, chúng có khả năng "nhúng" vào trong mọi trang theo nghĩa dịch vụ. Với iCloud Presentation Platform, người dùng không còn quan tâm đến việc lập trình trên ngôn ngữ mà thay vào đó là những mong muốn kết nối dịch vụ vào trang thông tin của mình.


![Kiến trúc tổng thể về nền tảng giao diện trong iCloudPlatform](https://github.com/iNetVN/platform/blob/master/images/gui-engine.png?raw=true)
_Kiến trúc tổng thể về nền tảng giao diện trong iCloudPlatform_

iCloud Presentation Platform là một kiến trúc được thiết kế nhằm tích hợp các dịch vụ hỗ trợ nền tảng điện toán đám mây. Với vai trò tích hợp dịch, iCloud Presentation Platform hỗ trợ môi trường làm việc linh hoạt , thông minh và tiết kiệm nguồn tài nguyên hệ thống đáng kể nhất. Đặc biệt iCloud Presentation Platform hỗ trợ một nền tảng tích hợp hiệu quả, từ đó cho phép người dung có khả năng thay tích hợp các dịch vụ trên nền tảng ứng dụng của mình và cho phép nhà phát triển phát triển các dịch vụ, triển khai chúng theo định hướng của mình.

    #html()
        #keyworks({"title":"Welcome to iCloud Platform"})
        #meta({"viewport": "width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=0"})
        #widget("/widget/resource/register/header")
        <div id="content">
            <div class="clear cp-content">
                #widget("/widget/resource/en/welcome")
            </div>
        </div>
        #widget("/widget/resource/register/footer")
    #end

Một ví dụ về thiết kế trang trên iCloud Platform 

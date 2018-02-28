Ngôn ngữ lập trình là rào cản lớn nhất để người "_**không có cơ hội tiếp cận các công nghệ tiên tiến**_" hòa nhập các dịch vụ công nghệ mới nhất. Một khi người dùng mong muốn tích hợp các dịch vụ nào đó trên "đám mây" vào hệ thống của mình sẽ gặp rất nhiều rào cản của "ngôn ngữ" để giao tiếp. Các portal hiện nay phần lớn yêu cầu người dùng phải tìm hiểu rất nhiều các ngôn ngữ lập trình như Java, C#, ASPX, PHP, Scripting... để thiết lập các "dịch vụ riêng" cho mình.

Vượt qua tất cả mọi giới hạn về chuyên môn mà các kiến trúc hiện nay đang đòi hỏi, iCloud Presentation Platform cho phép người dùng sử dụng ngôn ngữ scripting đơn giản để liên kết dịch vụ, tạo ra các widget (xem như là các mảnh ghép trong một hệ thống giao diện) mà từ đó, chúng có khả năng "nhúng" vào trong mọi trang theo nghĩa dịch vụ. Với iCloud Presentation Platform, người dùng không còn quan tâm đến việc lập trình trên ngôn ngữ mà thay vào đó là những mong muốn kết nối dịch vụ vào trang thông tin của mình.


![Kiến trúc tổng thể về nền tảng giao diện trong iCloudPlatform](https://github.com/iNetVN/platform/blob/master/images/gui-engine.png?raw=true)
_Kiến trúc tổng thể về nền tảng giao diện trong iCloudPlatform_

iCloud Presentation Platform là một kiến trúc được thiết kế nhằm tích hợp các dịch vụ hỗ trợ nền tảng điện toán đám mây. Với vai trò tích hợp dịch, iCloud Presentation Platform hỗ trợ môi trường làm việc linh hoạt , thông minh và tiết kiệm nguồn tài nguyên hệ thống đáng kể nhất. Đặc biệt iCloud Presentation Platform hỗ trợ một nền tảng tích hợp hiệu quả, từ đó cho phép người dung có khả năng thay tích hợp các dịch vụ trên nền tảng ứng dụng của mình và cho phép nhà phát triển phát triển các dịch vụ, triển khai chúng theo định hướng của mình.

    Một ví dụ về thiết kế trang trên iCloud Platform 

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

![Kiến trúc tổng thể về nền tảng giao diện trong iCloudPlatform](https://github.com/iNetVN/platform/blob/master/images/template-layout-1.png?raw=true)

iCloud Presentation Framework hỗ trợ một ngôn ngữ đơn giản duy nhất cho phép người dùng thiết lập kết nối các dịch vụ mà không cần hiểu biết về ngôn ngữ lập trình. Để liên kết một hay nhiều dịch vụ nào đó trong "đám mây" vào phần trình diễn của mình, người dùng chỉ đơn giản "liên kết dịch vụ" để sử dụng chúng.

Ngôn ngữ scripting của iCloud Presentation Platform được phát triển mở rộng trên ngôn ngữ Velocity (http://velocity.apache.org) - một nền tảng kỷ thuật scripting nổi tiếng của tổ chức apache phát triển. Với nền tảng này, người dùng sẽ không bị phụ thuộc vào bất kỳ ngôn ngữ nào (java, python...) để liên kết dịch vụ.

    Một ví dụ về ngôn ngữ iCloud Presentation Platform scripting

    #dataservice("cloudservice")
    <div id="wg-org-dbs" class="hide">
        #foreach($item in $cloudservice.items)
        <div class="row-fluid">
            <div class="widget-container-span ui-sortable">
            <div class="widget-box">
                <h5>$text.getText("service.title")</h5>
                 <div class="widget-body">
                    <div id= "service-name">$item.name</div>
                 </div>
            </div>
            </div>
        </div>
        #end
    </div>

Ở đây, các dịch vụ được liên kết đến trang WEB hoàn toàn tách biệt với người viết dịch vụ (Services). Nó hoàn toàn tự nhiên và được lòng trong #dataservice(...) bằng nhiều hình thức. Các dịch vụ có thể viết bất cứ ngôn ngữ nào và "dán vào" trong trang WEB theo một nghĩa của người thiết kế.

Với iCloud Presentation Platform, không một hạn chế nào để người dùng mở rộng liên kết dịch vụ lên phần trình diễn của mình một cách hợp lý. Với khả năng kết dịch vụ, iCloud Presentation Platform mở ra cơ hội cho phép các tổ chức tự thiết kế các dịch vụ của mình một cách không giới hạn.

Đặc biệt, iCloud Presentation Platform vượt qua tất cả các kiến trúc hiện nay về giao tiếp dịch vụ đám mây theo cách "nhúng dịch vụ" #dataservice(...) vào các thành phần web của mình. Bằng cách đó, người thiết kế dịch vụ hoàn toàn tách rời phần thiết kế trình diễn và chúng thường được thiết kế bởi các nhà thiết kế trang web với mắt thẩm mỹ cao và chuyên môn lập trình giới hạn. iCloud Presentation Platform không yêu cầu bất kỳ thông dịch hay biên dịch nào mà hệ thống sẽ tự động phân tích, biên dịch mỗi khi có những thay đổi từ các trình diễn.

Với khả năng "nhúng dịch vụ" #dataservice(...) vào thành phần trình diễn, iCloud Presentation Platform hỗ trợ một khả năng vô tận trong việc tách biệt (hoàn toàn) về ngôn ngữ lập trình và ngôn ngữ thiết kế hiện nay trong lập trình truyền thống. Chúng cho phép từ đó người dùng có thể "nhúng" mọi đối tượng phức tạp như hình ảnh, báo biểu, biểu đồ... trong thiết kế của mình.


Bằng khả năng mở rộng của ngôn ngữ Velocity, iCloud Platform với ý nghĩa dễ dùng, tốc độ hệ thống và dễ dàng nhất cho việc thiết kế tích hợp các dịch vụ lên trang thông tin của nền tảng điện toán đáp mây. Với iCloud Platform, việc thế kế tích hợp dịch vụ trên nền tảng điện toán đám mây đã trở thành quá dễ dàng ngay cả những người phát triển không có kinh nghiệm về khả năng lập trình.

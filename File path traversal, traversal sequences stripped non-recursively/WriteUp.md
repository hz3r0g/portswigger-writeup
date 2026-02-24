# **Lab: File path traversal, traversal sequences stripped non-recursively**

### **Mô tả ngắn gọn**

Lab này chứa một lỗ hổng path traversal trong phần hiển thị hình ảnh sản phẩm.

Ứng dụng loại bỏ các chuỗi điều hướng đường dẫn (path traversal) khỏi tên tệp do người dùng cung cấp trước khi sử dụng.

Để giải bài lab, lấy nội dung của file `/etc/passwd`.

### **Bước 1: Phân tích**

Bước đầu tiên như thường lệ là phân tích trang web. Giống như các lab trước về path traversal, đây là 1 trang web cửa hàng. Trang tham chiếu tới ảnh sản phẩm bằng tên tệp, điều này gợi ý có thể tồn tại lỗ hổng path traversal.

Để tiện xử lý path traversal, ta sẽ chặn 1 trong các yêu cầu ảnh trong Burp và gửi nó tới Repeater.

![A screenshot](./images/Picture1.png)

Như mô tả trong lab, việc dùng các chuỗi path traversal đơn giản như `../` không dẫn tới path traversal thực sự. Các chuỗi bị loại bỏ mọi xuất hiện của `../` khỏi tên tệp.

1 đầu vào như `../../../etc/passwd` sẽ trở thành đường dẫn `etc/passwd` (vì các đoạn ../ bị bỏ), và đường dẫn này không tồn tại.

Nhưng nếu chỉ loại bỏ đúng các chuỗi ký tự ../ theo nguyên văn, thì ta chỉ cần cung cấp 1 chuỗi sao cho sau khi xóa ../ thì chuỗi đó vẫn tồn tại cho 1 chuỗi path traversal. Vì vậy ....// sẽ trở thành ../ (2 dấu chấm đầu và dấu gạch chéo thứ 2 còn lại sau khi ../ bị loại bỏ). `..././` cũng hoạt động tương tự.

### **Bước 2: Payload độc hại**

Thử các trưởng hợp để tạo ra đường dẫn `/etc/passwd`, `../etc/passwd`, `../../etc/passwd`, `../../../etc/passwd`.

Kết quả đã solve được bài lab là đường dẫn `../../../etc/passwd`, ta thay yêu cầu tệp ảnh bằng đường dẫn `....//....//....//etc/passwd`

![A screenshot](./images/Picture2.png)

### **Kết quả**

![A screenshot](./images/Picture3.png)
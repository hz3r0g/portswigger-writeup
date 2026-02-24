# **Lab: File path traversal, validation of start of path**

### **Mô tả ngắn gọn**

Lab này chứa một lỗ hổng path traversal trong phần hiển thị hình ảnh sản phẩm.

Ứng dụng loại bỏ các chuỗi điều hướng đường dẫn (path traversal) khỏi tên tệp do người dùng cung cấp trước khi sử dụng.

Để giải bài lab, lấy nội dung của file `/etc/passwd`.

### **Bước 1: Phân tích**

Bước đầu tiên như thường lệ là phân tích trang web. Đây là 1 trang web cửa hàng với các sản phẩm.

Như trong các lab trước ở phần path traversal, chúng ta bắt đầu phân tích cách các tên tệp ảnh được cung cấp. Ở đây, đường dẫn tuyệt đối được cung cấp trực tiếp trong HTML:

![A screenshot](./images/Picture1.png)

Các đường dẫn tuyệt đối (`/etc/passwd`) lẫn đường dẫn tương đối (`../../../etc/passwd`) đều không thể dùng được.

![A screenshot](./images/Picture2.png)

![A screenshot](./images/Picture3.png)

Điều mà ta không biết là kiểm tra này được thực hiện trên đường dẫn như được cung cấp trong yêu cầu hay trên đường dẫn chuẩn hóa (canonical path). Đường dẫn chuẩn hóa luôn là đường dẫn trực tiếp, tuyệt đối và duy nhất từ thư mục gốc đến tệp.

Ví dụ, ta có `/var/www/images/60.jpg` vừa là đường dẫn tuyệt đối vừa là đường dẫn chuẩn hóa. Thử đường dẫn `/var/www/images/../images/60.jpg` và nó vẫn hoạt động, nó là đường dẫn tuyệt đối nhưng không phải là chuẩn hóa vì nó không phải là định danh duy nhất. Mình có thể bỏ 1 vài phần (ví dụ ../images/) mà vẫn xác định được cùng 1 tệp.

![A screenshot](./images/Picture4.png)

Do đó mình có thể tham chiếu tới bất kỳ tệp nào trên hệ thống tệp miễn là mình dùng đường dẫn không chuẩn hóa, với điều kiện đường dẫn đó là tuyệt đối và bắt đầu bằng `/var/www/images/`.

### **Bước 2: Payload độc hại**

Tham chiếu tới tệp `/etc/passwd` bằng cách sử dụng đường dẫn `/var/www/images/../../../etc/passwd`

### **Kết quả**

![A screenshot](./images/Picture5.png)
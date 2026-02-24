**Lab: File path traversal, traversal sequences blocked with absolute path bypass**

**Mục tiêu: Truy xuất nội dung của file /etc/passwd**

**Mô tả:**

**-Lab có chứa lỗ hổng path traversal trong việc hiển thị hình ảnh sản phẩm.**

**-Ứng dụng có cơ chế chặn chuỗi traversal như ../ (dấu hiệu đi lùi thư mục), nhưng vẫn xử lý tên file người dùng nhập dựa trên một thư mục mặc định**

**-** **Mục tiêu là đọc nội dung file /etc/passwd**

\*\*\*Các bước giải:

\*\*Vì theo đề bài thì bài Lab này có cơ chế chặn các chuỗi như ../ mà mà vẫn xử lí file dựa trên thư mục mặc định thì có thể nghĩ ngay thay giá trị của filename thành /etc/passd. Nhưng ta sẽ bắt đầu giải Lab này như ở Lab trước rồi triển khai với cách đó sau.

-Bước 1: Truy cập vào Lab

![A screenshot of a computer](./images/Picture1.png)

-Bước 2: Mở Burp Suit để bắt các gói tin

V bên trong phần HTTP history thì ta có thể thấy có yêu cầu GET để lấy image

![A screenshot of a computer](./images/Picture2.png)

+Và hình ảnh này nó nằm trong thư mục /image?filename=31.jpg. Tiếp theo chuyển qua repeat để kiểm tra xem có thể di chuyển đến etc/passwrd không

-Bước 3: Thực hiện di chuyển chuyển vị trí

+Giờ đang trong thư mục images ta thay đổi giá trị của filename thành ../../../../etc/passwd như ở Lab trước để xem có thể tới được file đó không

![A screenshot of a computer](./images/Picture3.png)

+Kết quả là không tìm thấy file. Ta thay đổi thành đường dẫn tuyệt đối etc/passwd để kiểm tra có truy cập được không, vì ngay đề bài đã gợi ý là Lab này vẫn xử lí tên file dựa trên thư mục mặc định

![A screenshot of a computer](./images/Picture4.png)

+Vậy ta đã hoàn thành tìm được file etc/passwd mặc dù đã bị chặn ../

![A screenshot of a computer](./images/Picture5.png)

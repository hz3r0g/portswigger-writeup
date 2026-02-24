**Lab: File path traversal, traversal sequences stripped with superfluous URL-decode**

**Mục tiêu: Truy xuất nội dung của file /etc/passwd bằng cách lợi dụng URL-decode sau khi lọc**

**Mô tả:**

**-Lab chứa lỗ hổng path traversal trong chức năng hiển thị ảnh sản phẩm.**

**-Ứng dụng cố gắng chặn các chuỗi traversal (ví dụ ../) trước khi xử lý tên file, nhưng trước khi truy xuất file nó thực hiện URL-decode (vì vậy double-encoding có thể bypass bộ lọc).**

**-** **Mục tiêu là đọc nội dung file /etc/passwd**

\*\*\*Các bước giải:

\*\*Vì đề bài cho biết ứng dụng chặn ../ nhưng vẫn xử lý tên file dựa trên thư mục mặc định, ta sẽ thử bypass bằng double-encoding để đưa trình tự traversal tới lúc server decode.

-Bước 1: Truy cập vào Lab

![A screenshot of a computer](./images/Picture1.png)

-Bước 2: Bật Burp Suite và bắt traffic

+Mở Burp → Proxy → Intercept = ON.

+Tải trang sản phẩm/thu nhỏ ảnh để Burp bắt request lấy ảnh.

+Trong HTTP history thấy request GET tới endpoint trả ảnh:

![A screenshot of a computer](./images/Picture2.png)

+Và hình ảnh này nó nằm trong thư mục /image?filename=28.jpg. Tiếp theo chuyển qua repeat.

-Bước 3: Sửa tham số filename thành payload

+Thay filename=28.jpg bằng: filename=..%252f..%252f..%252fetc/passwd

![A screenshot of a computer](./images/Picture3.png)

Response chứa /etc/passwd -> Vậy ta đã hoàn thành tìm được file etc/passwd .
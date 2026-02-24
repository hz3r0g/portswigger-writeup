**Lab: File path traversal, simple case**

**Mục tiêu: Truy xuất nội dung của file /etc/passwd**

**Mô tả: Lab có chứa lỗ hổng path traversal trong việc hiển thị hình ảnh sản phẩm.**

\*\*\*Các bước giải:

-Bước 1: Truy cập vào Lab

![A screenshot of a computer](./images/Picture1.png)

-Bước 2: Mở Burp Suit để bắt các gói tin

+Đầu tiên thực hiện load lại trang, vào bên trong phần HTTP history thì ta có thể thấy có yêu cầu GET để lấy image

![A screenshot of a computer](./images/Picture2.png)

+Và hình ảnh này nó nằm trong thư mục /image?filename=71.jpg. Tiếp theo chuyển qua repeat để kiểm tra xem có thể di chuyển đến etc/passwrd không

-Bước 3: Thực hiện di chuyển chuyển vị trí

+Giờ đang trong thư mục images ta thay đổi giá trị của filename thành ../etc/passwd để xem có thể tới được file đó không

![A screenshot of a computer](./images/Picture3.png)

+Kết quả là không tìm thấy file. Ta tiếp tục di chuyển tiếp bằng giá trị ../../etc/passwd cho đến khi thành công. Và sau khi làm tiếp công việc đó thì cuối cùng cũng có thể truy xuất được file passwd khi để giá trị của filename thành ../../../../etc/passwd

![A screenshot of a computer](./images/Picture4.png)

+Vậy ta đã hoàn thành tìm được file etc/passwd

![A screenshot of a computer](./images/Picture5.png)

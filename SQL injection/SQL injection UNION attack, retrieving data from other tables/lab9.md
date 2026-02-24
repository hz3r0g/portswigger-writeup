**Lab9: SQL injection UNION attack, retrieving data from other tables**

**Mục tiêu:  Thực hiện cuộc tấn công SQL injection UNION để lấy tất cả tên người dùng và mật khẩu, sau đó sử dụng thông tin đó để đăng nhập với tư cách là administrator.**

\*\*\*Các bước giải:

-Bước 1: Truy câp vào Lab và chọn vào mục Gift để thực hiện quá trình tấn công

![A screenshot of a computer](./images/Picture1.png)

![A screenshot of a computer](./images/Picture2.png)

-Bước 2: Xác định số cột mà trang đang truy vấn

\+ Thay đổi giá trị của category bằng câu lệnh _' UNION SELECT NULL --_ . Nếu bị lỗi Internal Server Error thì tiếp tục tăng số cột truy vấn. Ở đây, sau khi sử dụng giá trị trên thì bị lỗi Internal Server Error

![A screenshot of a computer](./images/Picture3.png)

+Tiếp tục tăng số cột truy vấn, thay đổi giá trị của category bằng câu lệnh

_' UNION SELECT NULL , NULL --_

![A screenshot of a computer](./images/Picture4.png)

-Vậy ta xác định được số cột mà trang đang truy vấn là 2 cột

-Bước 3: Sau khi đã xác định được số cột, ta sẽ thử truy vấn bảng users với 2 cột cần truy vấn là username và password

+Thay đổi giá trị của category bằng giá trị _' UNION SELECT username, password FROM users --_

![A screenshot of a computer](./images/Picture5.png)

+Kết quả ta được 1 list danh sách users bao gồm username và password:

![A screenshot of a computer](./images/Picture6.png)

-Bước 4: Đăng nhập tài khoản với tư cách là administrator với mật khẩu được cung cấp trong mục My account

![A screenshot of a computer](./images/Picture7.png)

+Kết quả: Đăng nhập với tư cách là administrator và hoàn thành bài Lab

![A screenshot of a computer](./images/Picture8.png)

\*

**Lab10: SQL injection UNION attack, retrieving multiple values in a single column**

**Mục tiêu:  Thực hiện cuộc tấn công SQL injection UNION để lấy tất cả tên người dùng và mật khẩu, sau đó sử dụng thông tin đó để đăng nhập với tư cách là administrator. Vấn đề ở bài này ta phải truy xuất nhiều dữ liệu trong 1 cột**

\*\*\*Các bước giải:

-Bước 1: Truy cập vào Lab và chọn vào mục ‘Gift’ để thực hiện cuộc tấn công

![A screenshot of a computer](./images/Picture1.png)

![A screenshot of a computer](./images/Picture2.png)

+Khi vào mục này và dựa vào tên đề bài thì có thể suy đoán rằng trang này có thể đang truy vấn 2 cột. Cột thứ nhất có thể là id, cột 2 là kiểu văn bản

-Bước 2: Xác định số cột mà trang đang truy vấn

+Thay đổi giá trị category bằng giá trị _' UNION SELECT NULL, NULL --_ . Vì như suy đoán trang có thể trang truy vấn 2 cột của bảng đó

![A screenshot of a computer](./images/Picture3.png)

![A screenshot of a computer](./images/Picture4.png)

+Qua kết quả này xác định trang này đang truy vấn 2 cột của bảng đó

-Bước 3: Kiểm tra xem kiểu dữ liệu của các cột

+Kiểm tra kiểu dữ liệu của cột 1, thay đổi giá trị của category bằng lệnh

_' UNION SELECT 'a', NULL --_

![A screenshot of a computer](./images/Picture5.png)

+Qua kết quả trên thì cột 1 có thể là id không phải kiểu văn bản

+Tiếp tục kiểm tra kiểu dữ liệu của cột 2 bằng lệnh _' UNION SELECT NULL, 'a' --_

![A screenshot of a computer](./images/Picture6.png)

+Từ kết quả này có thể xác định được cột thứ 2 có dữ liệu văn bản

-Bước 4: Truy xuất đến bảng users để lấy username và password, nhưng vấn đề ở đây là ta chỉ có một cột kiểu dữ liệu văn bản nên ta có thể dùng _|| '~' ||_ để nối với giá trị của cột khác. Chẳng hạn khi mà ta truy vấn vào cột 2 là username thì ta dùng _|| '~' || để nối với giá trị password ở cột khác._

+Ta thay đổi giá trị của category:

_' UNION SELECT NULL, username || '~' || password FROM users --_

![A screenshot of a computer](./images/Picture7.png)

+Sau khi thay bằng câu lệnh đó thì ta được 1 list username cùng với password

![A screenshot of a computer](./images/Picture8.png)

-Bước 5: Thực hiện đăng nhập tài khoản administrator mà ta đã tìm được

![A screenshot of a computer](./images/Picture9.png)

+Vậy là ta đã đăng nhập thành công với tư cách là adminstrator

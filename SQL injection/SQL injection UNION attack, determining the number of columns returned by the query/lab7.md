**Lab7: SQL injection UNION attack, determining the number of columns returned by the query**

**Mục tiêu: Xác định số cột được trả về bởi truy vấn; Sử dụng UNION attack**

-Đầu tiên truy cập vào Lab

![A screenshot of a computer](./images/Picture1.png)

-Sau khi truy cập xong, chọn Refine your search là ‘Lifestyle’

![A screenshot of a computer](./images/Picture2.png)

-Nhìn vào trang web, thì ta có thể dự đoán có lẽ cái bảng mà nó truy vấn sẽ có 3 cột, cột đầu có thể là id

**-Bước 1: Kiểm tra có bị SQL Injection hay không**

Thay đổi giá trị của category bằng dấu nháy đơn ' để xem trang web có dễ bị tấn công SQL Injection không

![A screenshot of a computer](./images/Picture3.png)

-Kết luận: Trang này dễ bị tấn công SQL Injection

**-Bước 2: Xác định số cột bằng UNION SELECT NULL**

Thử thay đổi giá trị của category bằng _' UNION SELECT NULL --_ để xem table đó có bao nhiêu cột, sau đó tăng dần lên. Vì dự đoán cột đầu có thể là cột id, nên ta sẽ bắt đầu bằng ' UNION SELECT NULL, NULL --

Nếu mà trả về lỗi internal server thì tiếp tục UNION SELECT với số cột tăng lên.

![A screenshot of a computer](./images/Picture4.png)

-Kết quả trả về là Internal Server Error

![A screenshot of a computer](./images/Picture5.png)

-Tiếp tục thử với giá trị bằng ' UNION SELECT NULL, NULL, NULL --

![A screenshot of a computer](./images/Picture6.png)

-Kết quả: 200 OK, vậy ta có thể xác định được cái bảng mà trang này truy vấn có 3 cột

![A screenshot of a computer](./images/Picture7.png)

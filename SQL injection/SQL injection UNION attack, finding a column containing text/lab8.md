**Lab8: SQL injection UNION attack, finding a column containing text**

**Mục tiêu: Tìm cột chứa văn bản, sau đó sử dụng chuỗi được được cung cấp để hoàn thành Lab**

\*\*\*Các bước giải:

-Bước 1: Truy cập vào Lab, có thể thấy ngay đầu trang ta được cung cấp 1 chuỗi ‘qWZ3Jc’. Nhiệm vụ bây giờ phải xác định được số cột, và kiểu dữ liệu của cột đó để hoàn thành bài Lab này

![A screenshot of a computer](./images/Picture1.png)

-Bước 2: Truy cập vào mục ‘Lifestyle’, để thực hiện các cuộc thử nghiệm

![A screenshot of a computer](./images/Picture2.png)

+Như bài Lab trước, nhìn vào đây ta có thể suy đoán được bảng mà web này truy vấn có thể có ít nhất 3 cột, vì cột đầu có thể là id và 2 cột sau là tên và giá

-Bước 3: Kiểm tra xem có bao nhiêu cột mà trang này truy vấn

+Thay đổi giá trị **category** với câu lệnh ' UNION SELECT NULL --, tăng dần cột NULL cho đến khi thành công. Như đã dự đoán có thể có ít nhất 3 cột nên bắt đầu dùng lệnh trên với truy vấn 2 cột dữ liệu trước ' UNION SELECT NULL, NULL --

![A screenshot of a computer](./images/Picture3.png)

\+ Kết quả trả về là Internal Server Error. Tiếp theo truy vấn 3 cột dữ liệu ' UNION SELECT NULL, NULL, NULL --

![A screenshot of a computer](./images/Picture4.png)

+Lần này thì đã thành công xác định được số cột truy vấn là 3

-Bước 4: Kiểm tra kiểu dữ liệu của từng cột

+Thử kiểm tra cột thứ nhất bằng lệnh' UNION SELECT 'a', NULL, NULL --

![A screenshot of a computer](./images/Picture5.png)

+Kết quả là bị Internal Server Error

![A screenshot of a computer](./images/Picture6.png)

+Tiếp theo kiểm tra cột dữ liệu thứ 2 bằng ' UNION SELECT NULL, 'a', NULL --

![A screenshot of a computer](./images/Picture7.png)

+Từ kết quả này có thể xác định cột này chứa văn bản

-Bước 4: Truy vấn dữ liệu với cột 2 có giá trị ‘qWZ3Jc’: ' UNION SELECT NULL, 'qWZ3Jc ', NULL --

![A screenshot of a computer](./images/Picture8.png)

+Vậy ta đã hoàn thành Lab với chuỗi được cung cấp

![A screenshot of a computer](./images/Picture9.png)

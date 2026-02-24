# **Lab 18: SQL injection with filter bypass via XML encoding**

Mục tiêu:

Khai thác lỗ hổng SQL Injection trong chức năng kiểm tra tồn kho (stock check) để lấy thông tin đăng nhập của user `administrator` và đăng nhập vào tài khoản đó.

### **1. Mô tả ngắn gọn**
Ứng dụng gửi `productId` và `storeId` tới endpoint `/product/stock` theo định dạng \*\*XML\*\*. Kết quả truy vấn được trả về trong nội dung phản hồi, vì vậy có thể dùng \*\*UNION SELECT\*\* để trích xuất dữ liệu từ các bảng khác. Ở lab này, cần khai thác để lấy `username` và `password` từ bảng `users`.

### **2. Xác định lỗ hổng**
1\. Quan sát request POST tới `/product/stock` có body XML dạng:



![Screenshot 1](./images/Picture1.png)

---

2\. Gửi request mẫu bằng Burp Repeater để kiểm tra. Thay storeId bằng biểu thức toán học <storeId>1+1</storeId> để kiểm chứng xem input có bị đánh giá/parse không:

![Screenshot 1](./images/Picture2.png)

---

Kết quả trả về cho thấy 1+1 được evaluate => ứng dụng xử lý biểu thức trong XML trước khi đưa vào truy vấn SQL — dấu hiệu có thể chèn biểu thức SQL/UNION.
### **3. Thử nghiệm ban đầu (tìm số cột)**
Thử chèn UNION SELECT NULL: <storeId>1 UNION SELECT NULL</storeId>

![Screenshot 1](./images/Picture3.png)

---

Kết quả: request bị chặn / flagged bởi WAF / filter — ứng dụng có bộ lọc chặn payload SQL rõ ràng.
### **4. Bypass WAF (XML entity encoding)**
Vì chèn payload trong XML, ta có thể obfuscate payload bằng cách dùng XML entities (hoặc dùng Hackvertor để encode).

1 UNION SELECT username || '~' || password FROM users

Sau khi mã hóa (ví dụ hex\_entities), gửi lại request — request không bị chặn nữa, ứng dụng trả về kết quả bình thường => bypass thành công.

![Screenshot 1](./images/Picture4.png)

---
### **5. Kết quả quan sát**
Khi gửi payload đã mã hóa, ứng dụng trả về danh sách kết quả từ truy vấn, ví dụ xuất hiện các dòng dạng:

![Screenshot 1](./images/Picture5.png)

---

Bằng cách lấy cặp administrator~<password>, ta dùng credential đó để đăng nhập (login) vào giao diện ứng dụng.

![Screenshot 1](./images/Picture6.png)

---


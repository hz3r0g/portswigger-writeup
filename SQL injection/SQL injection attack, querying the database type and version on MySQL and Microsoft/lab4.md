# **Lab 4: SQL injection attack, querying the database type and version on MySQL and Microsoft**

### **Mô tả ngắn gọn**

Bài lab này có một lỗ hổng SQL injection trong bộ lọc danh mục sản phẩm. Bạn có thể dùng tấn công `UNION` để truy xuất kết quả từ một truy vấn được chèn vào.

Để hoàn thành lab, hãy hiển thị chuỗi phiên bản của cơ sở dữ liệu (database version string).

### **Bước 1: Truy vấn phiên bản**

Trong [SQL injection cheat sheet](https://portswigger.net/web-security/sql-injection/cheat-sheet) có chỉ ra phương pháp để truy vấn phiên bản cơ sở dữ liệu trên MySQL and MSSQL.

Ta cần tiêm `' UNION SELECT '123', @@version#` để thu được thông tin phiên bản, tạo nên truy vấn sau:

```sql
SELECT * FROM someTable WHERE category='Pets' UNION SELECT '123', @@version#
```

![A screenshot](./images/Picture1.png)

### **Kết quả:**

![A screenshot](./images/Picture2.png)
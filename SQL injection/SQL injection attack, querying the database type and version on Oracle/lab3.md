# **Lab 3: SQL injection attack, querying the database type and version on Oracle**

### **Mô tả ngắn gọn**

Bài lab này có một lỗ hổng SQL injection trong bộ lọc danh mục sản phẩm. Bạn có thể dùng tấn công `UNION` để truy xuất kết quả từ một truy vấn được chèn vào.

Để hoàn thành lab, hãy hiển thị chuỗi phiên bản của cơ sở dữ liệu (database version string).

### **Bước 1: Truy vấn phiên bản**

Trong [SQL injection cheat sheet](https://portswigger.net/web-security/sql-injection/cheat-sheet) có hai phương pháp khác nhau để truy vấn phiên bản cơ sở dữ liệu trên Oracle.

`SELECT version FROM v$instance` chỉ trả về số phiên bản, còn câu đầu tiên `SELECT banner FROM v$version` trả về chuỗi phiên bản đầy đủ — đó là chuỗi mà ta cần.

Vì vậy ta cần tiêm `' UNION SELECT '123',banner FROM v$version--` để thu được thông tin phiên bản, tạo nên truy vấn sau:

```sql
SELECT * FROM someTable WHERE category='Accessories' UNION SELECT '123',banner FROM v$version--'
```

### **Kết quả:**

![A screenshot](./images/Picture1.png)
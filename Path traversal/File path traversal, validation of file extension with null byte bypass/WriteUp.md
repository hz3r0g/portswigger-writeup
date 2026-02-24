# **Lab: File path traversal, validation of file extension with null byte bypass**

### **Mô tả ngắn gọn**

Lab này chứa một lỗ hổng path traversal trong phần hiển thị hình ảnh sản phẩm.

Ứng dụng xác thực rằng tên tệp được cung cấp phải kết thúc bằng một phần mở rộng tệp dự kiến.

Để giải bài lab, hãy lấy nội dung của tệp `/etc/passwd`.

### **Bước 1: Phân tích**

Bước đầu tiên như thường lệ là phân tích trang web. Đây là 1 trang web cửa hàng với các sản phẩm.

Chúng ta sử dụng Burp Suite để chặn và phân tích cách các tên tệp ảnh được cung cấp. Yêu cầu ban đầu trông giống như sau, tải một tệp `.jpg` thông thường (`filename=48.jpg`):

![A screenshot](./images/Picture1.jpg)

Mô tả của lab cho biết ứng dụng có thực hiện kiểm tra phần mở rộng tệp. Điều này có nghĩa là một payload path traversal tiêu chuẩn như `../../../etc/passwd` sẽ thất bại, vì nó không kết thúc bằng một phần mở rộng tệp được chấp nhận (ví dụ: `.jpg` hoặc `.png`).

Chúng ta có thể vượt qua rào cản này bằng cách sử dụng một **ký tự null byte** (`%00`). Lỗ hổng này xảy ra do sự khác biệt trong cách diễn giải chuỗi:

1.  **Phía ứng dụng (Application-level):** Mã kịch bản (ví dụ: PHP, Java) kiểm tra toàn bộ chuỗi `../../../etc/passwd%0048.jpg` và thấy nó kết thúc bằng `.jpg`, do đó coi là hợp lệ.
2.  **Phía hệ thống tệp (Filesystem-level):** Khi chuỗi này được truyền đến hệ thống tệp, ký tự null byte (`%00`) được coi là dấu kết thúc chuỗi. Hệ thống tệp chỉ đọc `../../../etc/passwd` và bỏ qua mọi thứ phía sau.

### **Bước 2: Payload độc hại**

Tham chiếu tới tệp `/etc/passwd` bằng cách sử dụng đường dẫn:
`../../../etc/passwd%0048.jpg`

Khi gửi yêu cầu này, máy chủ thực thi nó. Thay vì trả về hình ảnh `48.jpg`, máy chủ đọc và trả về nội dung của tệp `/etc/passwd`.

![A screenshot](./images/Picture2.jpg)

### **Kết quả**

Sau khi gửi payload thành công và truy xuất được tệp, bài lab được giải quyết.

![A screenshot](./images/Picture3.jpg)

Phần 1 - Phân tích logic

Nguyên nhân khiến các ứng dụng client không thể phân tích cú pháp dữ liệu là do phương thức:

return products.toString();

đã trả về chuỗi String thông thường, không phải JSON hợp lệ.

Vấn đề gốc rễ:
products là một List<Product>
Khi gọi toString(), Java chỉ chuyển danh sách thành chuỗi dạng:
[Product@1ab23cd, Product@4ef56gh]

hoặc một chuỗi không có cấu trúc JSON chuẩn.

Client (frontend/mobile) mong đợi dữ liệu JSON như:
[
{
"id": "HP001",
"name": "Áo thun Code is Life",
"price": 199000
}
]

nên không thể parse được dữ liệu trả về.

Kết luận:

Lỗi xảy ra vì:

Web Service trả về String
Không trả về trực tiếp List<Product>
Spring Boot không thể tự động chuyển đổi dữ liệu sang JSON
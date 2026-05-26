Phần 1 - Phân tích logic
1. Sự khác biệt giữa HTTP POST và HTTP PUT
   POST	PUT
   Dùng để tạo mới tài nguyên	Dùng để cập nhật tài nguyên đã tồn tại
   Không idempotent	Có tính idempotent
   Gửi nhiều lần có thể tạo nhiều dữ liệu	Gửi nhiều lần vẫn cho cùng kết quả
   Giải thích idempotent
   POST: gửi lại nhiều lần → có thể tạo nhiều bản ghi mới.
   PUT: gửi bao nhiêu lần với cùng dữ liệu → kết quả vẫn chỉ là một bản cập nhật.
2. Tại sao dùng POST cho cả tạo mới và cập nhật gây lỗi?

Trong đoạn code:

@PostMapping
public ResponseEntity<Customer> createOrUpdateCustomer(...)

POST được dùng cho:

tạo mới
cập nhật

Khi client gửi dữ liệu cập nhật nhưng ID không tìm thấy:

customers.add(customer);

hệ thống lại tạo bản ghi mới.

Hậu quả:
Dữ liệu bị trùng lặp
Người dùng bấm cập nhật nhiều lần có thể sinh nhiều bản ghi
Sai mục đích của HTTP POST
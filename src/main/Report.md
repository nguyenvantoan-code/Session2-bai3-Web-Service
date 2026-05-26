1. Vai trò của HTTP Status Codes trong REST API

HTTP Status Codes giúp:

thông báo kết quả request cho client
giúp frontend/mobile xử lý logic chính xác
tăng tính chuẩn RESTful API

Ví dụ:

Status Code	Ý nghĩa
200 OK	Thành công
201 Created	Tạo mới thành công
204 No Content	Xóa thành công
404 Not Found	Không tìm thấy dữ liệu
400 Bad Request	Request sai
500 Internal Server Error	Lỗi server
2. Vì sao không nên trả về null?

Ví dụ sai:

return null;

hoặc:

return {};
Hậu quả:
Client không biết request thất bại hay thành công
Khó xử lý lỗi
Dễ gây crash frontend/mobile
Không đúng chuẩn REST API
3. Lợi ích của ResponseEntity

Ví dụ:

return new ResponseEntity<>(HttpStatus.NOT_FOUND);

Client sẽ biết:

dữ liệu không tồn tại
có thể hiện thông báo lỗi phù hợp
4. Vì sao cần Jackson Dataformat XML?

Spring Boot mặc định trả JSON.

Muốn hỗ trợ XML cần dependency:

implementation 'com.fasterxml.jackson.dataformat:jackson-dataformat-xml'

Dependency này giúp:

convert Java Object → XML
hỗ trợ Content Negotiation

Ví dụ:

Accept: application/json

→ trả JSON

Accept: application/xml

→ trả XML
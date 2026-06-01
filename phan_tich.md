Phần 1: Phân tích logic các thành phần quan trọng
Để xây dựng RESTful API chuẩn trong Spring Boot, ba thành phần này đóng vai trò then chốt:

@RestController: Là sự kết hợp của @Controller và @ResponseBody. Nó đánh dấu class này là bộ xử lý web, nơi mọi kết quả
trả về từ phương thức sẽ được tự động chuyển đổi thành định dạng JSON (thông qua thư viện Jackson) thay vì tìm kiếm file
HTML.

@RequestBody: Đây là "chiếc cầu" giúp Spring Boot tự động chuyển đổi dữ liệu JSON từ client gửi lên (trong phần body của
request) thành một đối tượng Java (DTO). Nếu không có cái này, bạn sẽ nhận được giá trị null.

ResponseEntity: Đây là một wrapper cực kỳ mạnh mẽ. Nó cho phép bạn kiểm soát hoàn toàn HTTP phản hồi, bao gồm: HTTP
Status Code (200, 201, 401, 409...), Header, và Body. Đây chính là cách chúng ta tạo ra API "biết nói chuyện" chuẩn với
Mobile App.
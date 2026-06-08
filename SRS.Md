KIỂM TRA THỰC HÀNH ĐẦU GIỜ JAVA WEB SERVICE SESSION 21
THỜI GIAN: 30 phút
*******************

I. MÔ TẢ BÀI TOÁN: NÂNG CẤP PHÂN HỆ BẢO MẬT (AUTH) VỚI REFRESH TOKEN VÀ REVOKE TOKEN CHO HỆ THỐNG KHO THUỐC
Trường học của chúng ta đang phát triển hệ thống quản lý kho thuốc nội bộ (Medicine Management). Trong giai đoạn trước, hệ thống đã được trang bị "trạm gác an ninh" cơ bản với Access Token (JWT). Tuy nhiên, để đảm bảo trải nghiệm người dùng (không phải đăng nhập lại liên tục khi Access Token hết hạn ngắn) và tăng cường bảo mật (có thể thu hồi quyền truy cập khi cần), hệ thống yêu cầu nâng cấp khẩn cấp.
Nhiệm vụ của bạn là dựa trên Base Project đã có sẵn luồng Đăng nhập/Đăng ký cơ bản, tiến hành xây dựng bổ sung cơ chế Refresh Token (cấp lại thẻ thông hành mới) và Revoke Token (thu hồi thẻ, đăng xuất).
Chú ý: Các bạn hãy kéo base project trên GitHub này về để làm tiếp: link github base  (Sau khi clone project thì các bạn nhớ xóa file .git để khởi tạo lại repository của riêng mình)

II. YÊU CẦU THỰC HÀNH:
Dựa vào kiến thức đã học trong Session 19, sinh viên hãy viết các đoạn code Java / cấu hình tương ứng để giải quyết 3 yêu cầu sau:
Câu 1: Cập nhật Khuôn mẫu Dữ liệu (Model và DTO) cho Refresh Token
Hệ thống cần lưu trữ Refresh Token vào cơ sở dữ liệu và trao đổi các gói dữ liệu mới với Client. Hãy viết code định nghĩa các class sau:
Lớp Entity RefreshToken: Gồm các trường id, token (chuỗi token ngẫu nhiên), expiryDate (thời gian hết hạn),revoked (Trạng thái đã revoke hay chưa) và liên kết khóa ngoại user (Tới bảng User hiện có)
Cập nhật JwtRes: Bổ sung thêm trường refreshToken bên cạnh fullName, accessToken và role để trả về cho Client sau khi đăng nhập thành công.
Lớp TokenRefreshRequest: Là một DTO gồm 1 trường duy nhất refreshToken để nhận dữ liệu từ request body khi Client muốn xin cấp lại Access Token mới.
Lớp TokenRefreshResponse: Là một DTO gồm accessToken (mới) và refreshToken (có thể giữ nguyên hoặc cấp mới tùy chiến lược) để trả về cho Client
Câu 2: Xây dựng Chức năng Refresh Token (Cấp lại Token)
Bạn hãy cập nhật lại luồng xác thực hiện tại và bổ sung các class xử lý mới:
Tạo RefreshTokenRepository để thực hiện các thao tác dữ liệu với database
Tạo RefreshTokenService: Viết logic cho các hàm:
createRefreshToken(Long userId): Tạo ra một UUID mới, thiết lập thời gian hết hạn (ví dụ: 7 ngày) và lưu vào CSDL
verifyExpiration(RefreshToken token): Kiểm tra xem Refresh Token còn hạn hay không. Nếu hết hạn, ném ra một Exception và xóa token đó khỏi CSDL
Cập nhật API Đăng nhập (POST /api/v1/auth/login): Sau khi xác thực username/password thành công và tạo Access Token, hãy gọi RefreshTokenService để tạo thêm một Refresh Token và trả về đầy đủ qua LoginResponse
Tạo API Refresh Token (POST /api/v1/auth/refresh-token): Nhận TokenRefreshRequest từ Client. Lấy chuỗi refresh token để kiểm tra trong CSDL. Nếu tồn tại và còn hạn (verifyExpiration), hãy dùng JwtTokenProvider để tạo ra một Access Token mới và trả về qua TokenRefreshResponse
Câu 3: Xây dựng Chức năng Revoke Token (Đăng xuất & Thu hồi)
Để xử lý trường hợp người dùng đăng xuất hoặc tài khoản bị lộ token, hệ thống cần cơ chế thu hồi (Revoke) ngay lập tức:
Thêm API Đăng xuất (POST /api/v1/auth/logout): API này bắt buộc phải có xác thực (cần gửi kèm Access Token hợp lệ trong Header).
Xử lý logic Revoke: Trong AuthController hoặc AuthService, khi nhận được yêu cầu logout, hệ thống sẽ lấy thông tin User hiện tại (từ Security Context), sau đó truy vấn và xóa (hoặc đánh dấu vô hiệu hóa) toàn bộ bản ghi RefreshToken của User đó trong CSDL.
Cấu hình SecurityFilterChain: Đảm bảo rằng đường dẫn /api/v1/auth/logout bắt buộc người dùng phải Authenticated, trong khi các đường dẫn như login, register và refresh-token được phép PermitAll()


III. Tiêu chí chấm điểm

Tiêu chí
Mô tả chi tiết yêu cầu chấm điểm
Điểm tối đa
Câu 1: Khuôn mẫu Dữ liệu (Model và DTO)
Kiểm tra khả năng thiết kế Database và luồng dữ liệu


Entity RefreshToken
Thiết kế đúng cấu trúc Entity với các annotations JPA. Có đầy đủ các trường id, token, expiryDate. Xây dựng quan hệ ngoại (Foreign Key) chính xác với thực thể User.
10
Cập nhật LoginResponse
Bổ sung thành công trường refreshToken bên cạnh các dữ liệu cũ, không làm vỡ cấu trúc response hiện tại.
5
Khởi tạo DTO
Tạo đúng và đủ các lớp TokenRefreshRequest và TokenRefreshResponse với các trường dữ liệu hợp lý để trao đổi với Client.
5
Câu 2: Chức năng Refresh Token
Kiểm tra tư duy logic xử lý nghiệp vụ và tương tác CSDL


Lớp RefreshTokenService
Code đầy đủ nghiệp vụ: Tạo Token ngẫu nhiên (UUID), set thời gian sống chính xác. Logic hàm verifyExpiration hoạt động đúng (ném lỗi và xóa token khỏi CSDL nếu phát hiện hết hạn).
15
Luồng Login
Tích hợp thành công việc gọi RefreshTokenService vào luồng đăng nhập cũ. Response trả về chứa đủ cả Access Token và Refresh Token.
10
API refresh-token
Lấy được token từ request, tra cứu database thành công. Validate logic chuẩn xác. Nếu hợp lệ, sinh Access Token mới qua JwtTokenProvider và trả về đúng định dạng.
20
Câu 3: Chức năng Revoke Token
Kiểm tra khả năng nắm bắt Security Context và dọn dẹp dữ liệu


Cấu hình SecurityFilterChain
Cấu hình chặn chuẩn xác: Các API login, register, refresh-token mở tự do (permitAll), riêng logout bắt buộc có xác thực (authenticated).
10
Lấy thông tin User hiện tại
Đọc và trích xuất thành công thông tin User đang gọi request từ SecurityContextHolder trong API Logout.
5
Logic thu hồi (Revoke)
Gọi JPA Repository thực thi câu lệnh xóa toàn bộ bản ghi Refresh Token của User đó trong hệ thống (hoặc cập nhật cờ revoked = true), cắt đứt hoàn toàn phiên đăng nhập dài hạn.
10
Câu 4: Chất lượng Code & Kỹ thuật
Đánh giá chuẩn mực lập trình của một dự án Monolithic thực tế


Clean Code & Data Processing
Đặt tên biến/hàm đúng chuẩn Java. Khuyến khích sử dụng Java Stream API hoặc Collections (List/Set) để thao tác dữ liệu, cấu trúc thư mục phân tầng rõ ràng, mạch lạc.
5
4.2. Exception Handling
Có cơ chế bắt lỗi tốt (ví dụ dùng @RestControllerAdvice hoặc block try/catch hợp lý) khi Token bị sai định dạng, không tồn tại hoặc đã hết hạn.
5
TỔNG CỘNG


100đ



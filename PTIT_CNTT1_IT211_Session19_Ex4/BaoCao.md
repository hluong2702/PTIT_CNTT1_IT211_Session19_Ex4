PHẦN 2: CHIẾN LƯỢC BẢO VỆ NÂNG CAO (PROPOSED SOLUTIONS)
Tôi đề xuất 3 chiến lược cốt lõi để bảo vệ hệ thống ngân hàng:

Chiến lược 1: Refresh Token Rotation (Xoay vòng Token)
Đây là chiến lược quan trọng nhất. Mỗi khi một Refresh Token cũ được sử dụng để lấy Access Token mới, hệ thống sẽ hủy luôn Refresh Token cũ đó và trả về một Refresh Token mới.

Cơ chế phát hiện xâm nhập: Nếu Refresh Token cũ (đã sử dụng) lại được gửi lên một lần nữa, hệ thống lập tức hiểu rằng đã có sự cố lộ token (vì cả client thật và kẻ tấn công đều đang giữ cùng một chuỗi token).

Hành động: Hệ thống ngay lập tức thu hồi tất cả các Refresh Token thuộc về user đó, bắt buộc đăng nhập lại từ đầu.

Chiến lược 2: Lưu trữ an toàn bằng HttpOnly & SameSite Cookie
Tuyệt đối không lưu token trong LocalStorage.

HttpOnly: Ngăn chặn JavaScript truy cập vào Cookie, vô hiệu hóa hoàn toàn rủi ro bị đánh cắp qua XSS.

SameSite=Strict/Lax: Ngăn chặn tấn công CSRF (Cross-Site Request Forgery).

Secure flag: Chỉ cho phép gửi Token qua kết nối HTTPS mã hóa.

Chiến lược 3: Fingerprinting & Context Awareness (Định danh ngữ cảnh)
Gắn chặt Refresh Token với các thông tin môi trường của người dùng:

IP Binding: Nếu Refresh Token được tạo ở Việt Nam nhưng lại thực hiện Refresh ở một quốc gia khác sau vài phút, hệ thống sẽ từ chối.

User-Agent & Device ID: Lưu trữ dấu vân tay trình duyệt. Nếu các thông số này thay đổi đột ngột trong quá trình Refresh, yêu cầu xác thực lại (Step-up Authentication).

PHẦN 3: ĐẶC TẢ CẤU TRÚC HỆ THỐNG (FILE ARCHITECTURE)
Dưới đây là các thành phần (files) cần có để triển khai chiến lược trên:

1. SecurityPolicy.md (Tài liệu quy định chung)
   Quy định thời gian sống: Access Token (15 phút), Refresh Token (7 ngày). Quy định bắt buộc HTTPS và TLS 1.3.

2. TokenEntity.java (Cấu trúc dữ liệu)
   Bổ sung các trường để theo dõi chuỗi xoay vòng token:

String parentTokenId: Liên kết với token cũ để theo dõi lịch sử.

boolean isRevoked: Đánh dấu trạng thái bị hủy.

String ipAddress, String userAgent: Lưu ngữ cảnh lúc tạo token.

3. TokenRotationService.java (Logic xử lý xoay vòng)
   Hàm rotateToken(): Kiểm tra tính hợp lệ -> Hủy token cũ -> Tạo cặp token mới -> Lưu lịch sử.

Hàm detectReuse(): Nếu nhận được token đã isRevoked = true, kích hoạt quy trình "Emergency Revoke All".

4. CookieManager.java (Quản lý phía Client)
   Thiết lập các thuộc tính bảo mật khi trả về response:

5. DetectionEngine.java (Hệ thống cảnh báo)
   Theo dõi các hành vi bất thường (Anomaly Detection) dựa trên tần suất Refresh và sự thay đổi IP.
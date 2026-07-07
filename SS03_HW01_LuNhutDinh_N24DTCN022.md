# BÀI 1: Phân tích & Lựa chọn (Áp dụng 5 thành phần Prompt để giải quyết nghiệp vụ)

**Họ và tên:** Lu Nhựt Đình
**Mã sinh viên:** N24DTCN022

## 1. Đáp án lựa chọn
**Phương án B** là đáp án chính xác và tối ưu nhất.

## 2. Phân tích chi tiết sự tối ưu của Phương án B
Phương án B đã áp dụng triệt để và xuất sắc cấu trúc 5 thành phần cốt lõi của một Prompt chuẩn mực, giúp AI không cần đoán mò và trả về kết quả chính xác ngay từ lần đầu:
- **Role (Vai trò):** *"Hãy đóng vai trò là một Java Developer chuyên nghiệp."* -> Định hướng AI sử dụng văn phong và tiêu chuẩn mã hóa (coding convention) của một kỹ sư bậc cao, mã nguồn sẽ sạch và tuân thủ OOP.
- **Goal (Mục tiêu):** *"viết class UserService xử lý đăng ký tài khoản (registerUser)."* -> Xác định rõ ràng công việc cần làm, tên class và tên hàm mong muốn.
- **Context (Ngữ cảnh):** *"Dự án sử dụng Spring Boot 3.x và Java 17."* -> Vô cùng quan trọng. Giúp AI sử dụng đúng cú pháp mới của Java 17 và thư viện chuẩn của Spring Boot 3.x (tránh việc AI sinh code cũ, không tương thích).
- **Constraint (Ràng buộc):** *"Phải kiểm tra trùng email qua userRepository.existsByEmail(), nếu trùng ném ra DuplicateEmailException; mật khẩu phải được mã hóa bằng PasswordEncoder."* -> Siết chặt logic nghiệp vụ, ép AI dùng đúng phương thức của repository và tung đúng tên Exception yêu cầu.
- **Format (Định dạng):** *"khối mã nguồn Java kèm chú thích tiếng Việt rõ ràng ở từng bước."* -> Đảm bảo đầu ra trực quan, dễ đọc, dễ hiểu theo đúng ngôn ngữ mong muốn của người dùng.

## 3. Phân tích điểm yếu của các phương án còn lại
- **Phương án A:** 
  - *Thiếu sót:* Bị thiếu hoàn toàn **Role, Context, Format** và phần **Constraint** lại quá sơ sài.
  - *Hệ quả:* Do thiếu Context, AI có thể sinh ra code Java 8 hoặc Spring Boot 2.x cũ. Việc thiếu Format sẽ khiến AI có thể không thêm chú thích hoặc chú thích bằng tiếng Anh. Constraint lỏng lẻo khiến AI tự bịa ra cách kiểm tra email (thay vì dùng `existsByEmail`) và ném ra ngoại lệ chung chung như `RuntimeException`.
- **Phương án C:**
  - *Thiếu sót:* Không có **Role**, **Context** quá mơ hồ (chỉ nói Spring Boot mà không có phiên bản), **Constraint** bị thiếu ý (quên mất yêu cầu mã hóa mật khẩu), và **Format** không rõ ràng.
  - *Hệ quả:* Đoạn code sinh ra sẽ bị thiếu logic mã hóa mật khẩu, dẫn đến lỗ hổng bảo mật nghiêm trọng. Hơn nữa, vì không giới hạn định dạng chi tiết, code có thể trình bày lộn xộn, thiếu comment tiếng Việt và không đảm bảo chuẩn OOP.

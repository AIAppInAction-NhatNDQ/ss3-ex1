# BÀI 1: Phân tích & Lựa chọn (Áp dụng 5 thành phần Prompt để giải quyết nghiệp vụ)

## Đáp án lựa chọn: **B**

---

## Phân tích chi tiết tại sao phương án B tối ưu nhất

Phương án B hội tụ đầy đủ **5 thành phần Prompt cốt lõi**:

| Thành phần | Nội dung trong phương án B | Vai trò |
|---|---|---|
| **Role (Vai trò)** | "Hãy đóng vai trò là một Java Developer chuyên nghiệp" | Định hướng AI trả lời với chất lượng và góc nhìn của một lập trình viên giàu kinh nghiệm. |
| **Goal (Mục tiêu)** | "viết class UserService xử lý đăng ký tài khoản (registerUser)" | Mục tiêu cụ thể, rõ ràng, không chung chung. |
| **Context (Ngữ cảnh)** | "Dự án sử dụng Spring Boot 3.x và Java 17" | Cung cấp thông tin nền tảng giúp AI sinh code đúng phiên bản thư viện và tính năng ngôn ngữ. |
| **Constraint (Ràng buộc)** | "Kiểm tra trùng email qua userRepository.existsByEmail(), nếu trùng ném ra DuplicateEmailException; mật khẩu phải được mã hóa bằng PasswordEncoder" | 3 ràng buộc nghiệp vụ chính xác, không thiếu sót, ngăn AI làm sai logic. |
| **Format (Định dạng)** | "khối mã nguồn Java kèm chú thích tiếng Việt rõ ràng ở từng bước" | Đầu ra có cấu trúc, dễ đọc, dễ kiểm tra, có chú thích giúp hiểu code. |

Nhờ hội đủ 5 thành phần, prompt B giúp AI sinh ra mã nguồn đúng nghiệp vụ, đúng nền tảng, đúng định dạng ngay từ lần đầu tiên.

---

## Phân tích tại sao các phương án còn lại chưa đạt chuẩn

### Phương án A: "Hãy viết code Java Spring Boot xử lý đăng ký tài khoản người dùng, nhớ mã hóa mật khẩu và kiểm tra xem email đã tồn tại chưa."

| Thành phần còn thiếu | Hệ quả |
|---|---|
| **Thiếu Role** | AI có thể trả lời ở mức cơ bản, không áp dụng best practice. |
| **Thiếu Context cụ thể** | Không nói rõ Java 17 và Spring Boot 3.x, AI có thể dùng deprecated API hoặc cú pháp cũ. |
| **Thiếu Constraint chi tiết** | "Kiểm tra trùng email" chung chung: AI không biết cần ném ra `DuplicateEmailException` hay chỉ log warning. Không nói rõ dùng `PasswordEncoder`. |
| **Thiếu Format** | Đầu ra có thể là mô tả, pseudocode, hoặc code thiếu annotation, thiếu chú thích. |

### Phương án C: "Tôi có một dự án Spring Boot. Hãy tạo hàm đăng ký tài khoản. Ràng buộc là phải check trùng email và ném lỗi DuplicateEmailException. Định dạng là code Java."

| Thành phần còn thiếu | Hệ quả |
|---|---|
| **Thiếu Role** | Không có vai trò, AI thiếu định hướng về chất lượng và chuyên môn. |
| **Thiếu Context quan trọng** | Không nói Java 17 và Spring Boot 3.x, AI có thể sinh code dùng phiên bản cũ hoặc sai cú pháp. |
| **Thiếu Constraint về PasswordEncoder** | Bỏ qua yêu cầu mã hóa mật khẩu – lỗ hổng bảo mật nghiêm trọng. |
| **Format quá sơ sài** | "Định dạng là code Java" – không yêu cầu chú thích, AI có thể sinh code trần khó hiểu. |

---

## Kết luận

**Phương án B** là lựa chọn tối ưu duy nhất nhờ đáp ứng đầy đủ 5 thành phần: Role → Goal → Context → Constraint → Format, đảm bảo AI sinh mã nguồn chính xác, đầy đủ, an toàn và dễ bảo trì ngay từ lần đầu.

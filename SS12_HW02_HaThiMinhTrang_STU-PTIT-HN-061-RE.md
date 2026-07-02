# Bài 2: Xây dựng tài liệu Đặc tả phần mềm (SRS) cho tính năng eKYC

---

## 1. Prompt 1

Dựa trên kết quả phân tích nghiệp vụ eKYC của ABC Bank ở bài toán trước (gồm các luồng: Khách hàng tải app -> Đăng ký thông tin -> Chụp 2 mặt CCCD -> Quét khuôn mặt Liveness Check -> Đối chiếu và Cấp tài khoản tự động), hãy đóng vai là một Senior BA để viết 2 phần đầu tiên của tài liệu Software Requirements Specification (SRS) theo cấu trúc chuẩn mực:

Phần 1: Introduction

Purpose: Mục đích của tài liệu SRS này đối với đội ngũ Dev và QA.

Scope: Phạm vi chi tiết của hệ thống eKYC tại ABC Bank.

Definitions, Acronyms: Định nghĩa rõ ràng các thuật ngữ kỹ thuật sử dụng trong dự án: eKYC, OCR, Liveness Check, SDK, API, Biometrics.

Phần 2: Overall Description

Product Perspective: Góc nhìn hệ thống (Mobile App tương tác với Backend và các dịch vụ eKYC Core/Third-party).

User Classes and Characteristics: Đặc điểm của nhóm người dùng (Khách hàng vãng lai, Quản trị viên hệ thống, Giao dịch viên xử lý hậu kiểm ngoại lệ).

Constraints: Các giới hạn về luật pháp (Luật an ninh mạng, quy định Ngân hàng Nhà nước) và công nghệ (Độ phân giải camera, kết nối internet mạng di động).

Hãy viết bằng Tiếng Việt, sử dụng định dạng Markdown rõ ràng, chuyên nghiệp.

## 2. Prompt 2

Rất tốt. Hãy viết tiếp Phần 3 và Phần 4 cho tài liệu SRS này với các yêu cầu cụ thể sau:

Phần 3: Specific Functional Requirements (Yêu cầu chức năng chi tiết)
Chia thành các module cụ thể, mỗi module nêu rõ: Mô tả, Dữ liệu đầu vào (Input), Luồng xử lý và Kết quả đầu ra (Output):

Module 1: Đăng ký tài khoản: Nhập SĐT, Email, OTP xác thực.

Module 2: Upload & Đọc CCCD (OCR): Chụp/Tải ảnh 2 mặt, bóc tách thông tin tự động (Họ tên, Số CCCD, Ngày sinh, Quê quán...).

Module 3: Xác thực khuôn mặt: Thực hiện Liveness Check để chống giả mạo (Deepfake, ảnh chụp lại) và đối chiếu với ảnh trên CCCD.

Module 4: Kích hoạt tài khoản: Kiểm tra điều kiện loại trừ gian lận, sinh số tài khoản tự động và gửi thông báo kích hoạt thành công.

Phần 4: Non-Functional Requirements (Yêu cầu phi chức năng)
Thiết lập các tiêu chuẩn định lượng cụ thể cho hệ thống:

Security: Bảo mật dữ liệu cá nhân theo chuẩn mã hóa AES-256, truyền tải HTTPS, bảo mật dữ liệu sinh trắc học.

Performance: Thời gian xử lý API OCR và Liveness Check (ví dụ: < 3 giây), khả năng chịu tải đồng thời (Concurrent Users).

Availability: Tính sẵn sàng của hệ thống (ví dụ: 99.9%), khả năng tự động khôi phục khi gặp sự cố.

## 3. Prompt 3

Bây giờ hãy thực hiện Phần 5: Visual Diagram. Hãy viết mã Mermaid để vẽ một Use Case Diagram mô tả trọn vẹn luồng thao tác của User (Khách hàng) và các tương tác của System (Hệ thống ABC Bank, OCR Engine, Liveness Check Service).

Đảm bảo mã Mermaid chuẩn cú pháp, hiển thị rõ ràng các tác nhân (Actors) và các ca sử dụng (Use Cases) như: Đăng ký, Chụp CCCD, Trích xuất OCR, Quét khuôn mặt, Cấp tài khoản.

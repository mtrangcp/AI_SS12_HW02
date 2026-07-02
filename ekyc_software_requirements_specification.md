# TÀI LIỆU ĐẶC TẢ YÊU CẦU PHẦN MỀM (SOFTWARE REQUIREMENTS SPECIFICATION - SRS)
## DỰ ÁN: HỆ THỐNG MỞ TÀI KHOẢN NGÂN HÀNG TRỰC TUYẾN QUA eKYC (ABC BANK)

---

## PHẦN 1: GIỚI THIỆU (INTRODUCTION)

### 1.1. Mục đích tài liệu (Purpose)
Tài liệu Đặc tả Yêu cầu Phần mềm (SRS) này được xây dựng nhằm cung cấp một bản mô tả chi tiết, rõ ràng và chuẩn hóa về toàn bộ các yêu cầu chức năng, phi chức năng và kiến trúc kỹ thuật của hệ thống mở tài khoản trực tuyến qua eKYC tại ABC Bank. 

Tài liệu này là căn cứ kỹ thuật chính thức dành cho hai đối tượng nòng cốt:
*   **Đội ngũ Phát triển Phần mềm (Development Team):**
    *   Sử dụng để hiểu rõ kiến trúc, các API cần xây dựng/tích hợp, luồng dữ liệu nghiệp vụ và các thuật toán xử lý OCR, Face Matching, NFC Reader.
    *   Làm căn cứ thiết kế cơ sở dữ liệu (Database Schema) và lập trình các Module chức năng trên thiết bị di động (Frontend) và hệ thống xử lý trung tâm (Backend).
*   **Đội ngũ Kiểm thử chất lượng (QA/QC Team):**
    *   Sử dụng làm tài liệu tham chiếu gốc để xây dựng các Kịch bản kiểm thử (Test Cases), Kịch bản kiểm thử tích hợp hệ thống (System Integration Testing - SIT) và Kịch bản kiểm thử chấp nhận người dùng (User Acceptance Testing - UAT).
    *   Làm tiêu chí đánh giá mức độ hoàn thành dự án dựa trên các điều kiện nghiệm thu (Acceptance Criteria - AC) của từng tính năng.

---

### 1.2. Phạm vi hệ thống (System Scope)

Hệ thống eKYC của ABC Bank bao gồm các cấu phần kỹ thuật và nghiệp vụ được phân định cụ thể như sau:

#### 1.2.1. Thuộc phạm vi dự án (In-Scope)
*   **Ứng dụng di động (ABC Bank Mobile App):**
    *   Module đăng ký thông tin liên hệ (SĐT, Email) và xác thực qua OTP.
    *   Module chụp ảnh giấy tờ (CCCD) tích hợp tính năng tự động phát hiện và kiểm tra chất lượng ảnh thời gian thực.
    *   Module đọc chip bảo mật của CCCD thông qua công nghệ NFC trên các dòng điện thoại hỗ trợ.
    *   Module quét khuôn mặt (Liveness Check) động tích hợp camera trước.
*   **Hệ thống xử lý trung tâm (eKYC Core Backend):**
    *   Các Microservices xử lý OCR trích xuất thông tin văn bản từ ảnh CCCD.
    *   Bộ lọc kiểm tra tính hợp lệ và chống giả mạo tài liệu ảnh.
    *   Công cụ đối sánh khuôn mặt (Face Matching) và nhận diện thực thể sống (Liveness Engine).
*   **Tích hợp hệ thống nội bộ & bên thứ ba:**
    *   API kết nối hệ thống Core Banking để khởi tạo mã khách hàng (CIF) và số tài khoản thanh toán tự động.
    *   API kết nối hệ thống Quản trị rủi ro & Phòng chống rửa tiền (AML/PEP Risk Engine).
    *   API kết nối Cơ sở dữ liệu Dân cư Quốc gia (C06 - Bộ Công An) để đối chiếu thông tin định danh và sinh trắc học gốc.
    *   SMS/Email Gateway phục vụ gửi OTP và thông tin kích hoạt tài khoản Ngân hàng số.
*   **Hệ thống quản trị và kiểm soát (Web Portal Back-office):**
    *   Trang Dashboard quản lý hồ sơ đăng ký eKYC, phân phối và xử lý hàng đợi phê duyệt ngoại lệ dành cho Giao dịch viên.
    *   Phân hệ lưu vết kiểm toán (Audit Trail) phục vụ công tác thanh tra.

#### 1.2.2. Nằm ngoài phạm vi dự án (Out-of-Scope)
*   Quy trình in ấn, chuyển phát và kích hoạt thẻ vật lý (ATM/Visa/Mastercard) đến địa chỉ của khách hàng (thuộc phân hệ Dịch vụ Thẻ riêng biệt).
*   Các giao dịch tài chính phát sinh sau khi mở tài khoản thành công (Chuyển tiền, gửi tiết kiệm trực tuyến, thanh toán hóa đơn, vay tiêu dùng).
*   Quy trình cấp và quản lý hạn mức tín dụng trực tuyến (nếu có).

---

### 1.3. Định nghĩa và Thuật ngữ viết tắt (Definitions, Acronyms)

| Thuật ngữ / Từ viết tắt | Định nghĩa | Giải thích kỹ thuật |
| :--- | :--- | :--- |
| **eKYC** | electronic Know Your Customer | Định danh khách hàng bằng phương thức điện tử trực tuyến, loại bỏ việc gặp mặt trực tiếp và đối chiếu giấy tờ vật lý tại quầy. |
| **OCR** | Optical Character Recognition | Công nghệ nhận dạng ký tự quang học, chuyển đổi hình ảnh chứa chữ viết (trên ảnh chụp CCCD) thành dữ liệu văn bản số. |
| **Liveness Check** | Sinh trắc thực thể sống | Công nghệ kiểm tra để đảm bảo hình ảnh khuôn mặt được ghi nhận từ camera trước là một con người thật đang tương tác trực tiếp, ngăn chặn ảnh giả, video giả hoặc mặt nạ. |
| **Face Matching** | Đối sánh khuôn mặt | Thuật toán so sánh các điểm đặc trưng trên hai hình ảnh chân dung khác nhau để đưa ra tỷ lệ tương đồng (%), xác nhận hai ảnh là của cùng một người. |
| **SDK** | Software Development Kit | Bộ công cụ phát triển phần mềm, chứa các thư viện lập trình được nhà cung cấp eKYC đóng gói sẵn để tích hợp trực tiếp vào ứng dụng ABC Bank Mobile App. |
| **API** | Application Programming Interface | Giao diện lập trình ứng dụng, cung cấp các phương thức kết nối chuẩn hóa để các hệ thống phần mềm độc lập trao đổi dữ liệu với nhau. |
| **Biometrics** | Sinh trắc học | Các đặc điểm sinh lý học độc bản của con người (như khuôn mặt, vân tay) được số hóa để phục vụ nhận dạng và bảo mật. |
| **STP** | Straight Through Processing | Quy trình xử lý tự động xuyên suốt từ đầu đến cuối không cần sự can thiệp của con người tại bất kỳ bước nào. |
| **CIF** | Customer Information File | Tệp thông tin khách hàng, là hồ sơ định danh duy nhất chứa toàn bộ thông tin của một khách hàng trên hệ thống Core Banking. |
| **PII** | Personally Identifiable Information | Thông tin định danh cá nhân nhạy cảm cần bảo mật tuyệt đối theo các quy định pháp luật về bảo vệ quyền riêng tư. |

---
---

## PHẦN 2: MÔ TẢ TỔNG QUAN (OVERALL DESCRIPTION)

### 2.1. Góc nhìn sản phẩm (Product Perspective)

Hệ thống eKYC được thiết kế theo kiến trúc Microservices hướng dịch vụ, tích hợp sâu vào hệ sinh thái ngân hàng số của ABC Bank. Hệ thống không hoạt động độc lập mà đóng vai trò là "cổng kiểm soát định danh đầu vào" (Identity Gateway), tương tác trực tiếp với các hệ thống lõi trong và ngoài ngân hàng.

Dưới đây là mô hình phân tầng tương tác của hệ thống eKYC:

```mermaid
graph TD
    subgraph Client Layer
        App[ABC Bank Mobile App]
        WebPortal[Web Portal Back-office]
    end

    subgraph Integration & API Gateway
        GW[eKYC API Gateway]
    end

    subgraph Service Layer
        OCR[OCR Service]
        Live[Liveness & Face Match Service]
        NFC[NFC Verification Service]
    end

    subgraph Core Banking & Security
        Core[Core Banking ABC Bank]
        AML[AML/PEP Risk Engine]
        SMS[SMS/Email Gateway]
    end

    subgraph External Systems
        BCA[CSDL Dân cư Quốc gia C06]
    end

    %% Connections
    App -->|HTTPS / REST API| GW
    WebPortal -->|HTTPS / REST API| GW
    
    GW --> OCR
    GW --> Live
    GW --> NFC
    
    GW --> Core
    GW --> AML
    GW --> SMS
    
    NFC --> BCA
    Live --> BCA
```

*   **Tương tác phía Client (Client Layer):** Mobile App sử dụng Camera SDK và NFC Reader để tương tác trực tiếp với phần cứng điện thoại, đảm bảo thu thập dữ liệu thô chuẩn hóa trước khi đẩy qua API Gateway.
*   **Hạ tầng xử lý trung tâm (eKYC API Gateway & Service Layer):** Tiếp nhận dữ liệu, thực hiện kiểm tra tính toàn vẹn và phân tải yêu cầu đến các microservices chuyên sâu như OCR, Liveness và xác thực chữ ký số NFC.
*   **Tích hợp hệ thống lõi & Bên ngoài:** Đảm bảo kết nối bảo mật đến hệ thống Core Banking qua Enterprise Service Bus (ESB) để tạo tài khoản thời gian thực, đồng thời duy trì kết nối an toàn bảo mật cao đến cổng CSDL Quốc gia (C06).

---

### 2.2. Nhóm người dùng và Đặc điểm (User Classes and Characteristics)

Hệ thống eKYC phục vụ ba nhóm đối tượng người dùng chính với các đặc điểm hành vi và quyền hạn truy cập hệ thống khác nhau:

| Nhóm Người Dùng | Số Lượng dự kiến | Trình Độ Công Nghệ | Quyền Hạn trên Hệ Thống | Đặc Điểm & Yêu Cầu Giao Diện |
| :--- | :--- | :--- | :--- | :--- |
| **Khách hàng vãng lai (End User / Customer)** | Lớn (hàng triệu người dùng di động) | Đa dạng từ thấp đến cao | Chỉ thực hiện các thao tác đăng ký thông tin, chụp ảnh CCCD, quét NFC và quét khuôn mặt theo luồng hướng dẫn trên Mobile App. | Yêu cầu giao diện ứng dụng trực quan, các chỉ dẫn rõ ràng bằng hình ảnh động (Animation) và âm thanh hỗ trợ. Các bước thao tác được tối giản tối đa để tránh bỏ cuộc giữa chừng. |
| **Giao dịch viên / Kiểm soát viên rủi ro (Back-office Operator)** | Nhỏ (20 - 50 nhân sự vận hành) | Trung bình đến Khá (được đào tạo nghiệp vụ ngân hàng và hệ thống) | Truy cập Web Portal để xem danh sách hồ sơ nghi vấn, đối chiếu trực quan bằng mắt ảnh chân dung/giấy tờ, phê duyệt hoặc từ chối thủ công. | Giao diện dạng Dashboard tối ưu hóa năng suất xử lý (Split Screen hiển thị song song ảnh chụp và ảnh CCCD), hỗ trợ phím tắt và khả năng trích xuất báo cáo nhanh. |
| **Quản trị viên hệ thống (System Administrator)** | Rất nhỏ (3 - 5 kỹ sư hệ thống) | Rất cao (Kỹ sư CNTT / Chuyên gia DevOps) | Toàn quyền cấu hình hệ thống: điều chỉnh ngưỡng điểm tin cậy eKYC, quản lý quyền truy cập Portal, giám sát hiệu năng API và bảo trì hệ thống. | Giao diện điều khiển kỹ thuật (Console/Admin Portal), cung cấp các công cụ cấu hình tham số động và biểu đồ giám sát hệ thống thời gian thực (Grafana/Kibana). |

---

### 2.3. Các giới hạn và Ràng buộc (Constraints)

Để hệ thống eKYC hoạt động hợp pháp và chính xác, các ràng buộc sau đây phải được tuân thủ nghiêm ngặt trong quá trình thiết kế và phát triển phần mềm:

#### 2.3.1. Ràng buộc về Pháp lý và Tuân thủ (Regulatory Constraints)
*   **Thông tư 16/2020/TT-NHNN:** Quy định giới hạn hạn mức giao dịch đối với tài khoản thanh toán mở bằng phương thức điện tử (eKYC) tối đa là **100 triệu VND/khách hàng/tháng** trừ khi khách hàng thực hiện xác thực sinh trắc học trực tiếp hoặc bằng các giải pháp chữ ký số an toàn.
*   **Nghị định 13/2023/NĐ-CP về Bảo vệ dữ liệu cá nhân (PII):** 
    *   Hệ thống bắt buộc phải hiển thị điều khoản và xin sự đồng ý rõ ràng (Consent Form) của khách hàng trước khi thu thập, xử lý hình ảnh khuôn mặt và dữ liệu căn cước công dân.
    *   Tất cả dữ liệu sinh trắc học phải được lưu trữ và xử lý trên hạ tầng đặt tại Việt Nam, không được chuyển giao cho bên thứ ba khi chưa được sự đồng ý của khách hàng hoặc cơ quan có thẩm quyền.
*   **Luật An ninh mạng 2018:** Yêu cầu hệ thống log (nhật ký hệ thống) phải được bảo vệ chống xóa, sửa đổi và sẵn sàng cung cấp cho cơ quan chức năng khi có yêu cầu điều tra gian lận tài chính.

#### 2.3.2. Ràng buộc về Công nghệ và Thiết bị (Technical & Hardware Constraints)
*   **Ràng buộc về Phần cứng Thiết bị di động:**
    *   **Camera:** Thiết bị di động của khách hàng phải trang bị camera trước và sau hoạt động bình thường, độ phân giải tối thiểu đạt **5.0 Megapixels** để đảm bảo ảnh chụp giấy tờ rõ nét và không làm sai lệch kết quả OCR.
    *   **NFC Reader:** Để thực hiện quét CCCD gắn chip qua NFC, thiết bị iOS phải từ iPhone 7 trở lên chạy hệ điều hành iOS 13.0+, và thiết bị Android phải có tích hợp và kích hoạt tính năng NFC trong cấu hình hệ thống.
*   **Ràng buộc về Kết nối Mạng:**
    *   Khách hàng phải có kết nối Internet (Wifi hoặc mạng di động 3G/4G/5G) với băng thông tải lên/tải xuống tối thiểu ổn định là **2.0 Mbps** nhằm hạn chế việc mất gói dữ liệu (packet loss) trong quá trình truyền tải luồng video quét khuôn mặt thời gian thực.
*   Ràng buộc về Dịch vụ kết nối bên ngoài:
    *   Hệ thống phụ thuộc vào sự sẵn sàng (Availability) và thời gian phản hồi của API kết nối CSDL Dân cư Quốc gia (C06). Mọi sự cố gián đoạn dịch vụ từ phía C06 sẽ giới hạn khả năng phê duyệt tự động của ABC Bank.

---
---

## PHẦN 3: YÊU CẦU CHỨC NĂNG CHI TIẾT (SPECIFIC FUNCTIONAL REQUIREMENTS)

Để đạt mục tiêu STP $\ge$ 95%, hệ thống eKYC của ABC Bank được chia nhỏ thành 04 module chức năng chính. Chi tiết các đặc tả kỹ thuật đầu vào, luồng xử lý và đầu ra của từng module như sau:

### 3.1. Module 01: Đăng ký & Xác thực liên hệ (Contact Registration)
*   **Mô tả:** Tiếp nhận thông tin liên hệ ban đầu của khách hàng, kiểm tra định dạng và thực hiện xác thực tính chính chủ của số điện thoại qua giao thức OTP trước khi cho phép đi vào luồng eKYC sinh trắc học.
*   **Dữ liệu đầu vào (Input):**
    *   Số điện thoại di động (chuỗi số, đúng định dạng độ dài 10 chữ số của các nhà mạng Việt Nam).
    *   Địa chỉ Email (chuỗi ký tự, tuân thủ định dạng RFC 5322).
    *   Mã OTP do người dùng nhập (chuỗi 6 số).
*   **Luồng xử lý (Process Flow):**
    1.  Người dùng nhập Số điện thoại và Email trên ứng dụng. 
    2.  Ứng dụng kiểm tra biểu thức chính quy (Regex) của dữ liệu đầu vào. Nếu dữ liệu không hợp lệ (sai cấu trúc email hoặc số điện thoại không tồn tại đầu số Việt Nam), hiển thị cảnh báo lỗi trực quan tại Client.
    3.  Nếu hợp lệ, eKYC Core Backend sinh ngẫu nhiên mã OTP (6 chữ số) có thời hạn hiệu lực 60 giây và gửi yêu cầu truyền tin sang SMS/Email Gateway.
    4.  Màn hình ứng dụng hiển thị đếm ngược 60 giây. Khách hàng nhập mã OTP nhận được.
    5.  Hệ thống đối sánh mã OTP nhập từ ứng dụng và mã OTP lưu trữ trên Redis cache của máy chủ:
        *   *Trùng khớp:* Đánh dấu Số điện thoại là "Đã xác thực", tạo mới mã phiên giao dịch (Session Token) và chuyển tiếp khách hàng sang Module 02.
        *   *Không khớp:* Báo lỗi nhập sai và tăng biến đếm số lần thử (tối đa 3 lần thử sai/mã OTP). Nếu vượt quá 3 lần, vô hiệu hóa mã OTP hiện tại, yêu cầu gửi lại OTP.
        *   *Hết thời gian đếm ngược:* Đánh dấu mã OTP hết hiệu lực, hiển thị nút "Gửi lại OTP".
*   **Kết quả đầu ra (Output):**
    *   Mã phiên giao dịch (Session Token) có trạng thái xác thực SĐT/Email thành công.
    *   Màn hình ứng dụng chuyển sang giao diện quét giấy tờ tùy thân.

### 3.2. Module 02: Upload & Đọc CCCD - OCR & NFC (Identity Document Verification)
*   **Mô tả:** Hướng dẫn khách hàng định vị và chụp ảnh 2 mặt của Căn cước công dân (hoặc quét chip qua kết nối NFC), tiến hành bóc tách toàn bộ dữ liệu chữ bằng công nghệ OCR thời gian thực và xác thực tính toàn vẹn của giấy tờ.
*   **Dữ liệu đầu vào (Input):**
    *   Ảnh chụp mặt trước và mặt sau CCCD (độ phân giải tối thiểu 1920x1080px, định dạng JPEG/PNG).
    *   Dữ liệu nhị phân đọc trực tiếp từ chip bảo mật CCCD qua kết nối NFC (bao gồm ảnh gốc, thông tin văn bản mã hóa và chữ ký số gốc của Bộ Công An) - đối với thiết bị hỗ trợ NFC.
*   **Luồng xử lý (Process Flow):**
    1.  Ứng dụng kích hoạt Camera của thiết bị, hiển thị khung căn chỉnh tài liệu chuẩn.
    2.  Ứng dụng sử dụng eKYC Camera SDK quét chất lượng ảnh thời gian thực (real-time quality check): nhận diện độ sáng, độ nhòe, lóa sáng phản chiếu vật lý và độ nghiêng. Hệ thống tự động kích hoạt chụp khi ảnh đạt chuẩn chất lượng hoặc cho phép chụp thủ công.
    3.  Ảnh chụp được tải lên OCR Service của eKYC Core Engine qua kênh HTTPS.
    4.  OCR Service sử dụng mạng nơ-ron tích chập (CNN) để phân tích hình ảnh:
        *   Bóc tách các trường thông tin: Số định danh cá nhân (Số CCCD), Họ và tên, Ngày sinh, Giới tính, Quốc tịch, Quê quán, Nơi thường trú, Ngày cấp, Ngày hết hạn.
        *   Phân tích cấu trúc tài liệu để phát hiện dấu hiệu tẩy xóa, chèn ép ảnh, giấy tờ photo hoặc giả mạo.
    5.  Hệ thống trả kết quả dữ liệu OCR về ứng dụng hiển thị dạng biểu mẫu để khách hàng kiểm tra chéo.
    6.  *Luồng NFC dự phòng:* Nếu thiết bị hỗ trợ NFC, ứng dụng yêu cầu khách hàng đặt thẻ CCCD áp sát vào đầu đọc NFC. Hệ thống sử dụng giao thức truyền thông an toàn để đọc dữ liệu bảo mật trong chip và giải mã bằng chữ ký số quốc gia (ICA).
*   **Kết quả đầu ra (Output):**
    *   Cấu trúc dữ liệu JSON chứa toàn bộ thông tin cá nhân trích xuất và điểm tin cậy OCR (OCR Confidence Score).
    *   Hình ảnh cắt (crop) chân dung và ảnh cắt 2 mặt CCCD.
    *   Trạng thái xác thực giấy tờ (Giấy tờ thật / Nghi ngờ gian lận / Lỗi chất lượng ảnh).

### 3.3. Module 03: Xác thực sinh trắc khuôn mặt (Face Liveness & Matching)
*   **Mô tả:** Đảm bảo khách hàng thao tác là một thực thể sống đang trực tiếp đăng ký (chống giả mạo qua hình ảnh, video, mặt nạ, deepfake) và xác nhận khuôn mặt đó trùng khớp với ảnh trên giấy tờ định danh (CCCD/NFC chip).
*   **Dữ liệu đầu vào (Input):**
    *   Luồng dữ liệu video hoặc chuỗi ảnh chụp chân dung động từ camera trước thiết bị (Live Face Stream).
    *   Ảnh chân dung tĩnh trích xuất từ CCCD hoặc ảnh gốc thu thập từ chip NFC (ở Module 02).
*   **Luồng xử lý (Process Flow):**
    1.  Ứng dụng mở camera trước, hướng dẫn khách hàng đưa khuôn mặt vào vòng tròn định vị.
    2.  Hệ thống thực hiện quy trình kiểm tra thực thể sống kép (Hybrid Liveness Check):
        *   *Active Liveness:* Yêu cầu khách hàng thực hiện các hành động ngẫu nhiên theo thời gian thực (chớp mắt, mỉm cười, quay trái, quay phải).
        *   *Passive Liveness:* Chụp và phân tích cấu trúc da, chiều sâu 3D của khuôn mặt, phản chiếu ánh sáng màn hình để phát hiện ảnh in hoặc màn hình video giả mạo.
    3.  Liveness Engine trả về kết quả Xác nhận thực thể sống. Nếu Fail, dừng quy trình và thông báo lỗi.
    4.  Face Matching Engine trích xuất các điểm đặc trưng sinh trắc học trên khuôn mặt live (Best Portrait) và so sánh với ảnh chân dung trên giấy tờ tùy thân (Module 02) bằng thuật toán so sánh vector khoảng cách.
    5.  Tính toán và trả về điểm số tương đồng (Matching Score) tính theo tỷ lệ phần trăm (%).
*   **Kết quả đầu ra (Output):**
    *   Trạng thái kiểm tra thực thể sống (Liveness Pass / Fail).
    *   Điểm số đối sánh khuôn mặt (Face Match Score %).
    *   Hình ảnh chân dung live tốt nhất (Best Portrait Image) phục vụ lưu trữ ảnh hồ sơ CIF.

### 3.4. Module 04: Kích hoạt tài khoản tự động (Straight Through Processing - STP)
*   **Mô tả:** Thực thi các quy tắc kiểm tra rủi ro cuối cùng, tự động gọi API Core Banking để tạo mã CIF, mở số tài khoản thanh toán và gửi thông tin kích hoạt dịch vụ Ngân hàng số trực tuyến cho khách hàng.
*   **Dữ liệu đầu vào (Input):**
    *   Thông tin cá nhân (từ OCR/NFC).
    *   Ảnh chân dung live và điểm số eKYC (Face Match Score, Liveness Status).
    *   Số điện thoại và Email xác thực.
*   **Luồng xử lý (Process Flow):**
    1.  Hệ thống tự động chạy kiểm tra trùng lặp (Deduplication Check) trong CSDL ABC Bank. Nếu Số CCCD hoặc SĐT đã tồn tại CIF hoạt động, từ chối luồng STP và hướng dẫn xử lý.
    2.  Gọi API truy vấn hệ thống AML/PEP Engine để kiểm tra xem khách hàng có nằm trong danh sách đen phòng chống rửa tiền hoặc danh sách chính trị gia PEP hay không.
    3.  Gửi yêu cầu xác thực chéo thông tin định danh và khuôn mặt sang API CSDL Dân cư Quốc gia (C06 - Bộ Công An).
    4.  Hệ thống tích hợp quy tắc tự động chấm điểm rủi ro để đưa ra quyết định:
        *   *Phê duyệt tự động (STP):* Khi tất cả các kiểm tra đều PASS, C06 xác nhận khớp, điểm Face Match $\ge$ 85% và AML trả về Low Risk. Hệ thống gọi API Core Banking tạo CIF mới và mở tài khoản thanh toán trực tuyến.
        *   *Chuyển hàng đợi hậu kiểm (Manual Review):* Khi điểm Face Match nằm trong khoảng $[75\% - 85\%)$ hoặc phát hiện sai sót nhỏ về chữ viết OCR. Hệ thống chuyển trạng thái hồ sơ sang "Chờ phê duyệt" và đẩy lên Web Portal cho Kiểm soát viên xử lý bằng tay.
        *   *Từ chối tự động (Auto-reject):* Khi Face Match < 75%, Liveness thất bại, C06 xác nhận sai lệch sinh trắc học hoặc trùng lặp số CCCD, nằm trong blacklist AML.
    5.  Đối với luồng STP thành công, hệ thống gửi SMS/Email thông báo thông tin số tài khoản và mật khẩu tạm thời của Ngân hàng số để khách hàng kích hoạt dịch vụ Smart OTP và sử dụng.
*   **Kết quả đầu ra (Output):**
    *   Mã khách hàng (CIF) và số tài khoản thanh toán được kích hoạt thành công trên Core Banking.
    *   SMS/Email thông báo thông tin kích hoạt gửi đến khách hàng thành công.
    *   Trạng thái giao dịch lưu log eKYC cập nhật thành "Success".

---
---

## PHẦN 4: YÊU CẦU PHI CHỨC NĂNG CHI TIẾT (NON-FUNCTIONAL REQUIREMENTS)

Để hệ thống eKYC vận hành tin cậy, an toàn và tối ưu hóa trải nghiệm người dùng, các yêu cầu phi chức năng được thiết lập bằng các chỉ tiêu định lượng cụ thể:

### 4.1. Bảo mật dữ liệu & An toàn sinh trắc học (Security)
*   **Mã hóa dữ liệu lưu trữ (AES-256):** Toàn bộ cơ sở dữ liệu lưu trữ thông tin định danh cá nhân nhạy cảm (PII) như Họ tên, Số CCCD, Địa chỉ thường trú, ảnh chân dung và video liveness phải được mã hóa ở tầng vật lý (Database Encryption) bằng thuật toán **AES-256**. Khóa giải mã được quản lý tập trung bằng Module HSM chuyên dụng hoặc Key Management System (KMS) bảo mật cao.
*   **An toàn truyền tải dữ liệu (HTTPS/TLS 1.3):** 100% các kết nối API giữa ABC Bank Mobile App, eKYC Core Engine, Core Banking và hệ thống C06 của Bộ Công An bắt buộc sử dụng giao thức **HTTPS với TLS phiên bản tối thiểu 1.3**. Áp dụng kỹ thuật ghim chứng chỉ số (SSL Pinning) trên Mobile App để ngăn chặn triệt để tấn công giả mạo trung gian (Man-in-the-Middle).
*   **Bảo vệ dữ liệu sinh trắc học:** Hệ thống eKYC không lưu trữ ảnh khuôn mặt gốc dưới dạng file ảnh công khai để làm dữ liệu so sánh. Ảnh chân dung phải được trích xuất thành các đặc điểm vector sinh trắc học (Biometric Templates) bằng các hàm băm một chiều toán học. Quá trình so khớp sinh trắc học bắt buộc phải thực hiện trên môi trường máy chủ bảo mật độc lập (Secure Enclave).

### 4.2. Hiệu năng & Khả năng chịu tải (Performance & Scalability)
*   **Thời gian phản hồi API (SLA tối đa):**
    *   Thời gian xử lý OCR trích xuất chữ viết: $\le$ **2.0 giây** trong môi trường kết nối mạng thông thường (3G/4G/Wifi).
    *   Thời gian xử lý Liveness Check và Face Matching: $\le$ **3.0 giây**.
    *   Thời gian đối chiếu API CSDL Quốc gia (C06): $\le$ **5.0 giây**.
    *   Tổng thời gian xử lý phê duyệt tự động luồng STP (từ khi khách hàng bấm gửi hồ sơ đến khi nhận kết quả số tài khoản hiển thị trên màn hình app): $\le$ **15.0 giây** (không tính thời gian trễ do mạng của khách hàng hoặc sự cố gián đoạn từ API C06).
*   **Tải trọng thiết kế và Khả năng chịu tải:**
    *   Hệ thống Backend eKYC phải đáp ứng tải trọng tối thiểu **20,000 người dùng hoạt động đồng thời (Concurrent Users - CCU)** mà không làm tăng thời gian phản hồi API quá SLA quy định.
    *   Khả năng xử lý giao dịch đạt tối thiểu **500 TPS** (Transactions Per Second) ở chế độ hoạt động bình thường, và hạ tầng Kubernetes phải hỗ trợ tự động mở rộng (Auto-scaling) nâng công suất xử lý lên **1,500 TPS** trong vòng 3 phút khi phát hiện tải tăng đột biến ở các đợt chạy chiến dịch marketing.

### 4.3. Tính sẵn sàng & Khả năng khắc phục sự cố (Availability & Reliability)
*   **Độ sẵn sàng của hệ thống (Availability SLA):** Hệ thống eKYC Core Engine và các dịch vụ tích hợp định danh bắt buộc cam kết độ sẵn sàng hoạt động tối thiểu đạt **99.9%** (Tương đương tổng thời gian dừng hệ thống ngoài kế hoạch không vượt quá 8.76 giờ trong cả năm).
*   **Dự phòng & Khắc phục thảm họa (Disaster Recovery):**
    *   Hạ tầng hệ thống được phân bổ chạy song song Active-Active trên 02 Trung tâm dữ liệu độc lập (DC và DR). Dữ liệu giao dịch được đồng bộ thời gian thực.
    *   Chỉ số thời gian phục hồi dịch vụ (RTO - Recovery Time Objective) khi xảy ra sự cố sập một Trung tâm dữ liệu vật lý: $\le$ **10 phút**.
    *   Chỉ số điểm phục hồi dữ liệu tối đa chấp nhận được (RPO - Recovery Point Objective): **0 giây** (đảm bảo không mất mát bất kỳ dữ liệu định danh nào của khách hàng nhờ cơ chế ghi log phân tán Write-Ahead Logging).
*   **Cơ chế bảo vệ hệ thống tự động (Fault Tolerance):**
    *   Áp dụng mô hình **Circuit Breaker (Cầu dao tự động)** đối với các kết nối API ngoại vi (như API đối soát C06 của Bộ Công An, SMS Gateway). Khi cổng API bên thứ ba gặp sự cố gián đoạn hoặc phản hồi chậm quá 10 giây trong 5 yêu cầu liên tiếp, hệ thống tự động ngắt kết nối tạm thời và chuyển sang cơ chế xếp hàng đợi ngoại lệ (Retry Queue) hoặc hiển thị thông báo hướng dẫn khách hàng phù hợp, ngăn ngừa hiện tượng nghẽn cổ chai làm sập toàn bộ hệ thống eKYC Core.

---
---

## PHẦN 5: BIỂU ĐỒ HỆ THỐNG (VISUAL DIAGRAM)

Dưới đây là biểu đồ ca sử dụng (Use Case Diagram) mô tả toàn bộ luồng tương tác giữa Khách hàng (User), Nhân viên vận hành (Operator) và các hệ thống/dịch vụ cốt lõi trong luồng eKYC của ABC Bank:

```mermaid
graph LR
    %% Định nghĩa các Tác nhân chính (Primary Actors)
    Customer((Khách hàng))
    Operator((Kiểm soát viên))
    
    %% Ranh giới hệ thống eKYC
    subgraph eKYC_System [Ranh giới Hệ thống eKYC ABC Bank]
        UC01(UC-01: Đăng ký & Xác thực OTP)
        UC02(UC-02: Chụp CCCD & OCR)
        UC03(UC-03: Quét NFC Chip CCCD)
        UC04(UC-04: Quét khuôn mặt Liveness)
        UC05(UC-05: Đối chiếu Face Match vs CCCD)
        UC06(UC-06: Mở CIF & Tài khoản tự động STP)
        UC07(UC-07: Rà soát & Phê duyệt ngoại lệ)
    end

    %% Định nghĩa các Tác nhân hỗ trợ / Hệ thống ngoài (Supporting Actors)
    SMS_Gateway[SMS/Email Gateway]
    OCR_Engine[eKYC OCR Engine]
    Live_Service[Liveness & Matching Engine]
    C06_System[CSDL Dân cư Quốc gia C06]
    Core_Banking[Core Banking System]

    %% Tương tác của Khách hàng (Customer Interactions)
    Customer --> UC01
    Customer --> UC02
    Customer --> UC03
    Customer --> UC04

    %% Tương tác của Kiểm soát viên (Operator Interactions)
    Operator --> UC07

    %% Kết nối & Quan hệ giữa các Ca sử dụng và Hệ thống hỗ trợ
    UC01 --> SMS_Gateway
    
    UC02 --> OCR_Engine
    
    UC03 -.-> |include| UC02
    
    UC04 --> Live_Service
    UC04 -.-> |include| UC05
    
    UC05 --> Live_Service
    UC05 -.-> |include| C06_System
    
    UC06 --> Core_Banking
    UC06 --> SMS_Gateway
    
    UC07 --> Core_Banking

    %% Phong cách trực quan hóa (Styling)
    style eKYC_System fill:#fafafa,stroke:#333,stroke-width:2px;
    style Customer fill:#e1f5fe,stroke:#0288d1,stroke-width:2px;
    style Operator fill:#e8f5e9,stroke:#388e3c,stroke-width:2px;
    style SMS_Gateway fill:#fff3e0,stroke:#f57c00,stroke-width:2px;
    style OCR_Engine fill:#eceff1,stroke:#455a64,stroke-width:2px;
    style Live_Service fill:#eceff1,stroke:#455a64,stroke-width:2px;
    style C06_System fill:#fce4ec,stroke:#c2185b,stroke-width:2px;
    style Core_Banking fill:#fffde7,stroke:#fbc02d,stroke-width:2px;
```


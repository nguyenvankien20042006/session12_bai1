# Báo cáo Phân tích Nghiệp vụ: Hệ thống Mở Tài khoản Trực tuyến & Định danh Điện tử Tự động (eKYC)
**Áp dụng quy trình Xử lý Xuyên suốt Tự động (Straight-Through Processing - STP)**

**Người thực hiện:** Chuyên viên Phân tích Nghiệp vụ Cao cấp (FinTech & Digital Banking)  
**Khách hàng:** Ngân hàng ABC (ABC Bank)  
**Dự án:** Nền tảng eKYC & Mở tài khoản trực tuyến tích hợp  
**Mục tiêu kinh doanh:** "Zero Manual Operation" (Không vận hành thủ công)

---

## 1. Tóm tắt Dự án (Executive Summary)

Trong bối cảnh nền kinh tế số phát triển nhanh chóng, hiệu quả thu hút khách hàng mới là động lực tăng trưởng cốt lõi của các ngân hàng bán lẻ. Sáng kiến chiến lược của Ngân hàng ABC nhằm số hóa toàn bộ quy trình mở tài khoản giúp loại bỏ các rào cản từ việc phải đến trực tiếp chi nhánh vật lý, thay thế bằng quy trình định danh điện tử (eKYC) trực quan, bảo mật và hoàn toàn tự động trên thiết bị di động.

Tài liệu này trình bày chi tiết phân tích nghiệp vụ cho nền tảng mở tài khoản số. Được thiết kế xoay quanh định hướng **"Không vận hành thủ công" (Zero Manual Operation)**, hệ thống áp dụng các công nghệ tiên tiến như Nhận diện ký tự quang học (OCR), Phát hiện thực thể sống (Liveness Detection - chủ động và bị động), đối khớp sinh trắc học khuôn mặt thời gian thực kết hợp với việc tích hợp trực tiếp vào hệ thống Ngân hàng lõi (Core Banking), cơ sở dữ liệu phòng chống rửa tiền (AML) và hệ thống phát hiện gian lận.

Bằng cách tự động hóa xác thực ở tất cả các giai đoạn, Ngân hàng ABC sẽ đạt được:
*   **Mở tài khoản tức thì:** Số tài khoản được tạo và gửi đến khách hàng trong vòng chưa đầy 3 phút.
*   **Tối ưu hóa vận hành:** Giảm thiểu tối đa chi phí vận hành thủ công, giúp nhân viên chi nhánh tập trung vào các dịch vụ tư vấn giá trị cao.
*   **Bảo mật nâng cao:** Giảm thiểu đáng kể tình trạng giả mạo danh tính, gian lận hồ sơ và lỗi nhập liệu thủ công.
*   **Tuân thủ quy định pháp luật:** Đảm bảo phù hợp hoàn toàn với các thông tư của Ngân hàng Nhà nước và luật phòng chống rửa tiền.

---

## 2. Các Tác nhân Tham gia Hệ thống (Actors)

Bảng dưới đây xác định và mô tả các tác nhân (cả con người và hệ thống) tham gia vào toàn bộ vòng đời của quy trình eKYC và mở tài khoản.

| Tên Tác nhân | Loại | Mô tả | Trách nhiệm chính |
| :--- | :--- | :--- | :--- |
| **Khách hàng tiềm năng** | Con người (Bên ngoài) | Cá nhân đăng ký mở tài khoản thanh toán thông qua ứng dụng di động của ngân hàng. | • Tải ứng dụng và bắt đầu quy trình đăng ký.<br>• Nhập thông tin liên hệ cơ bản.<br>• Chụp ảnh hai mặt Căn cước công dân (CCCD).<br>• Thực hiện quét khuôn mặt (Liveness check).<br>• Kiểm tra lại thông tin và xác nhận gửi yêu cầu. |
| **Hệ thống eKYC / AI Engine** | Hệ thống (Bên trong) | Bộ xử lý trung tâm điều phối các tác vụ OCR, đối khớp khuôn mặt và kiểm tra thực thể sống. | • Nhận và kiểm tra chất lượng ảnh chụp CCCD.<br>• Trích xuất thông tin văn bản từ CCCD bằng OCR và trả về độ tin cậy.<br>• Kiểm tra thực thể sống (chủ động/bị động) để ngăn chặn giả mạo.<br>• So sánh khuôn mặt quét trực tiếp với ảnh trên CCCD để tính điểm tương đồng. |
| **Hệ thống Core Banking (CBS)** | Hệ thống (Bên trong) | Hệ thống sổ cái và quản trị tài khoản trung tâm của ngân hàng. | • Kiểm tra trùng lặp thông tin khách hàng (Deduplication).<br>• Tự động tạo Hồ sơ thông tin khách hàng (CIF) khi eKYC thành công.<br>• Tạo và kích hoạt số tài khoản thanh toán ngay lập tức. |
| **Hệ thống Quản trị Rủi ro & Tuân thủ** | Hệ thống (Bên trong) | Nền tảng kiểm tra thời gian thực danh sách đen, AML (Rửa tiền) và PEP (Chính trị gia). | • Tra cứu thông tin khách hàng với danh sách cấm vận, danh sách PEP quốc tế/nội địa.<br>• Đánh giá thông số thiết bị (Device fingerprint), vị trí IP và các dấu hiệu gian lận. |
| **Hệ thống Thông báo** | Hệ thống (Bên trong) | Cổng gửi tin nhắn SMS, Email hoặc thông báo đẩy (Push Notification). | • Gửi mã OTP xác thực trong quá trình đăng ký.<br>• Gửi thông tin chào mừng, số tài khoản (đã mã hóa một phần) và hướng dẫn kích hoạt dịch vụ cho khách hàng. |
| **Kiểm soát viên Tuân thủ / Kiểm toán viên** | Con người (Bên trong) | Nhân viên hậu kiểm hoặc kiểm toán viên nội bộ xử lý các trường hợp ngoại lệ. | • Thực hiện hậu kiểm chất lượng định kỳ đối với các tài khoản duyệt tự động.<br>• Xử lý thủ công các hồ sơ bị hệ thống nghi vấn hoặc có cảnh báo AML mức độ nhẹ. |
| **Quản trị viên Hệ thống** | Con người (Bên trong) | Nhân viên kỹ thuật chịu trách nhiệm vận hành và cấu hình nền tảng. | • Cấu hình các tham số hệ thống, điều chỉnh ngưỡng tin cậy OCR, ngưỡng đối khớp khuôn mặt. |

---

## 3. Quy trình Nghiệp vụ Chi tiết (Business Flow)

Quy trình từng bước dưới đây thể hiện luồng nghiệp vụ mở tài khoản trực tuyến được thiết kế tối ưu cho việc xử lý tự động xuyên suốt (STP), hạn chế tối đa sự can thiệp thủ công.

### Ma trận Luồng Nghiệp vụ eKYC & Mở tài khoản

| Bước | Tác nhân | Hoạt động | Dữ liệu đầu vào | Dữ liệu đầu ra | Phản hồi từ Hệ thống | Trường hợp ngoại lệ / Luồng thay thế |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | Khách hàng | Tải & Khởi chạy ứng dụng | Thao tác trên App Store / Play Store. | Ứng dụng được mở trên thiết bị. | Hệ thống hiển thị màn hình Chào mừng và điều khoản Đồng ý bảo mật thông tin. | Ứng dụng không khởi chạy được. *(Biện pháp: Ghi log lỗi thiết bị, hiển thị thông báo yêu cầu thử lại).* |
| **2** | Khách hàng / App | Đăng ký thông tin cơ bản | Số điện thoại, Email, đồng ý điều khoản. | Yêu cầu đăng ký (Payload). | Hệ thống tạo mã OTP 6 chữ số và gửi qua tin nhắn SMS đến số điện thoại đăng ký. | **E2.1:** Định dạng số điện thoại không hợp lệ. *(Hiển thị thông báo lỗi).*<br>**E2.2:** Số điện thoại đã tồn tại. *(Yêu cầu đăng nhập hoặc khôi phục tài khoản).* |
| **3** | Khách hàng / Hệ thống | Xác thực mã OTP | Nhập mã OTP 6 chữ số. | Yêu cầu xác thực OTP. | Hệ thống kiểm tra mã OTP. Nếu khớp, cho phép chuyển sang bước chụp giấy tờ tùy thân. | **E3.1:** OTP sai hoặc hết hạn. *(Hệ thống yêu cầu nhập lại hoặc gửi lại OTP. Giới hạn tối đa 3 lần).* |
| **4** | Khách hàng | Chụp ảnh CCCD (Hai mặt) | Chụp mặt trước và mặt sau CCCD bằng camera trong ứng dụng. | File ảnh CCCD đã được nén và mã hóa bảo mật. | Hệ thống đánh giá chất lượng ảnh (độ mờ, chói sáng, góc nghiêng, bị mất góc) theo thời gian thực. | **E4.1:** Kiểm tra chất lượng ảnh thất bại. *(Hiển thị khung hướng dẫn trên màn hình yêu cầu khách hàng chụp lại trong điều kiện ánh sáng tốt hơn).* |
| **5** | Hệ thống OCR | Trích xuất thông tin | Ảnh CCCD đã tải lên. | Dữ liệu cấu trúc dạng JSON (Họ tên, Số CCCD, Ngày sinh, Địa chỉ, Ngày hết hạn...). | Trích xuất các trường dữ liệu văn bản và tính toán điểm tin cậy OCR. Hiển thị form xem trước. | **E5.1:** Điểm tin cậy OCR < Ngưỡng quy định. *(Yêu cầu khách hàng tự kiểm tra và chỉnh sửa thủ công; đánh dấu để hậu kiểm).* |
| **6** | Khách hàng | Quét khuôn mặt (Liveness) | Chụp selfie video hoặc làm theo chuyển động hướng dẫn trên camera. | Luồng dữ liệu sinh trắc học khuôn mặt. | Phân tích thực thể sống (phát hiện ảnh chụp lại, mặt nạ, màn hình kỹ thuật số, deepfake). | **E6.1:** Xác thực thực thể sống thất bại. *(Yêu cầu thực hiện lại tối đa 2 lần, nếu tiếp tục lỗi sẽ khóa luồng eKYC trong 24 giờ).* |
| **7** | Hệ thống eKYC | So khớp khuôn mặt | Sinh trắc học selfie so với ảnh chân dung trên CCCD. | Điểm số tương đồng (%). | Hệ thống so sánh khuôn mặt động với ảnh trích xuất từ CCCD để kiểm tra xem có phải là một người hay không. | **E7.1:** Điểm tương đồng < Ngưỡng quy định (ví dụ < 85%). *(Từ chối mở tài khoản. Hướng dẫn khách hàng ra chi nhánh).* |
| **8** | Hệ thống Rủi ro & Tuân thủ | Kiểm tra An toàn & AML | Thông tin khách hàng đã xác minh (Họ tên, Ngày sinh, Số CCCD). | Trạng thái kiểm tra (Đạt / Cảnh báo). | Truy vấn dữ liệu khách hàng trùng lặp (CIF trùng), hạn dùng CCCD và quét danh sách đen AML/PEP. | **E8.1:** Trùng số CCCD trong hệ thống. *(Chuyển hướng người dùng sang luồng khôi phục tài khoản).*<br>**E8.2:** Phát hiện trùng danh sách AML/PEP. *(Từ chối mở tài khoản tự động, khóa trạng thái hồ sơ để Compliance kiểm tra).* |
| **9** | Hệ thống Core Banking | Tự động tạo Tài khoản | Payload thông tin khách hàng đã phê duyệt. | Số CIF, Số tài khoản thanh toán, Mã chi nhánh. | Hệ thống Core Banking khởi tạo hồ sơ CIF và mở tài khoản thanh toán cho khách hàng. | **E9.1:** Lỗi kết nối API Core Banking. *(Hệ thống đưa yêu cầu vào hàng đợi tự động thực hiện lại và thông báo khách hàng chờ trong giây lát).* |
| **10**| Hệ thống Thông báo | Gửi thông tin chào mừng | Thông tin tài khoản đã tạo. | Email/SMS chào mừng (đã che bớt thông tin nhạy cảm). | Hệ thống gửi thông tin tài khoản qua SMS/Email và gửi đường dẫn tạo mật khẩu đăng nhập dịch vụ số. | **E10.1:** Lỗi gửi tin nhắn SMS/Email. *(Đưa vào hàng đợi gửi lại thông qua kênh dự phòng).* |

---

## 4. Yêu cầu Chức năng (Functional Requirements)

### 4.1 Phân hệ Đăng ký (Registration)
*   **FR-REG-01 (Xác thực số điện thoại):** Hệ thống PHẢI kiểm tra tính duy nhất của số điện thoại và định dạng đầu số của nhà mạng viễn thông trong nước.
*   **FR-REG-02 (Tạo & Gửi OTP):** Hệ thống PHẢI tạo mã OTP ngẫu nhiên gồm 6 chữ số có hiệu lực trong vòng 120 giây và gửi qua SMS.
*   **FR-REG-03 (Giới hạn thử OTP):** Hệ thống PHẢI giới hạn số lần nhập sai OTP tối đa là 3 lần. Nếu vượt quá, số điện thoại đăng ký sẽ bị khóa trong 15 phút.
*   **FR-REG-04 (Thu thập sự đồng ý):** Hệ thống PHẢI hiển thị và ghi nhận sự đồng ý rõ ràng của khách hàng đối với các Điều khoản sử dụng dịch vụ và chính sách bảo mật thông tin cá nhân.

### 4.2 Phân hệ Nhận diện Ký tự Quang học (OCR)
*   **FR-OCR-01 (Đánh giá chất lượng ảnh cục bộ):** Ứng dụng trên thiết bị di động PHẢI tích hợp thuật toán kiểm tra độ mờ, lóa, nghiêng và phát hiện biên của thẻ CCCD trước khi tải ảnh lên máy chủ.
*   **FR-OCR-02 (Trích xuất các trường dữ liệu):** Hệ thống PHẢI trích xuất chính xác các thông tin sau từ ảnh CCCD:
    *   Họ và tên
    *   Số Căn cước công dân (CCCD)
    *   Ngày, tháng, năm sinh
    *   Giới tính
    *   Quốc tịch
    *   Quê quán (Nơi đăng ký khai sinh)
    *   Nơi thường trú (Địa chỉ thường trú)
    *   Ngày hết hạn của thẻ
*   **FR-OCR-03 (Đánh giá độ tin cậy):** Bộ máy OCR PHẢI trả về điểm tin cậy (confidence score) cho từng trường dữ liệu được trích xuất cũng như điểm tin cậy tổng thể của tài liệu.
*   **FR-OCR-02 (Cho phép điều chỉnh dữ liệu):** Hệ thống PHẢI hiển thị form thông tin trích xuất để khách hàng xác nhận hoặc sửa lỗi chính tả nếu điểm tin cậy OCR nằm dưới ngưỡng tự động duyệt nhưng vẫn nằm trên ngưỡng từ chối.

### 4.3 Phân hệ Xác minh Danh tính & Đối khớp khuôn mặt
*   **FR-IDV-01 (Tạo khuôn mẫu sinh trắc học):** Hệ thống PHẢI tạo ra một tệp dữ liệu đặc trưng (biometric template) mã hóa từ ảnh chân dung trên thẻ CCCD và luồng quét khuôn mặt thực tế.
*   **FR-IDV-02 (So sánh sinh trắc học):** Hệ thống PHẢI đối so sánh hai tệp dữ liệu đặc trưng khuôn mặt nói trên và trả về điểm phần trăm tương đồng.
*   **FR-IDV-03 (Quyết định đối khớp):** Nếu điểm tương đồng lớn hơn hoặc bằng ngưỡng quy định của ngân hàng (ví dụ: 85%), hệ thống sẽ đánh dấu là "Hợp lệ". Nếu thấp hơn, hệ thống tự động đánh dấu "Không hợp lệ".

### 4.4 Phân hệ Phát hiện Thực thể Sống (Liveness Detection)
*   **FR-LIV-01 (Chống giả mạo):** Hệ thống PHẢI thực hiện cả kiểm tra thực thể sống bị động (phân tích chiều sâu, chất liệu da, độ tương phản ánh sáng để phát hiện ảnh chụp lại) và chủ động (yêu cầu khách hàng thực hiện các hành động ngẫu nhiên như chớp mắt, quay đầu, mỉm cười).
*   **FR-LIV-02 (Xử lý gián đoạn):** Trình quét khuôn mặt PHẢI tự động thiết lập lại và yêu cầu quét lại nếu phát hiện khuôn mặt thứ hai xuất hiện trong khung hình hoặc điều kiện ánh sáng thay đổi quá đột ngột.

### 4.5 Phân hệ Khởi tạo Tài khoản (Account Creation)
*   **FR-ACC-01 (Kiểm tra trùng lặp):** Hệ thống PHẢI thực hiện truy vấn tự động vào hệ thống Core Banking để kiểm tra xem số CCCD của khách hàng đã được đăng ký mã CIF nào trước đó chưa.
*   **FR-ACC-02 (Quét danh sách đen thời gian thực):** Hệ thống PHẢI truy vấn thông tin khách hàng đối chiếu với danh sách cấm vận AML và danh sách chính trị gia (PEP) trước khi ra quyết định tạo tài khoản.
*   **FR-ACC-03 (Gọi API Core tạo tài khoản):** Sau khi các bước xác thực hoàn thành và đạt yêu cầu, hệ thống PHẢI gọi API của Core Banking để tự động tạo mã CIF và số tài khoản thanh toán trực tuyến.

### 4.6 Phân hệ Thông báo (Notification)
*   **FR-NOT-01 (Gửi thông báo chào mừng):** Hệ thống PHẢI tự động gửi tin nhắn SMS và Email chào mừng chứa số tài khoản đã được che ẩn một phần thông tin bảo mật (ví dụ: `102XXXX890`) kèm đường dẫn kích hoạt dịch vụ cho khách hàng.

### 4.7 Phân hệ Nhật ký Hệ thống (Audit Log)
*   **FR-AUD-01 (Nhật ký giao dịch):** Hệ thống PHẢI lưu vết toàn bộ hoạt động đăng ký bao gồm: kết quả gọi API, thời gian xử lý, điểm tin cậy OCR, điểm tương đồng khuôn mặt và địa chỉ IP của thiết bị.
*   **FR-AUD-02 (Tính toàn vẹn của nhật ký):** Nhật ký hệ thống PHẢI được ghi vào các phân vùng lưu trữ chỉ ghi một lần và đọc nhiều lần (WORM storage) để đảm bảo tính chống chối bỏ phục vụ công tác thanh tra.

### 4.8 Phân hệ Quản trị & Báo cáo (Administration & Analytics)
*   **FR-ADM-01 (Cấu hình tham số):** Người dùng quản trị được cấp quyền PHẢI có khả năng điều chỉnh các thông số vận hành (ngưỡng tin cậy OCR, ngưỡng đối khớp khuôn mặt, thời gian hiệu lực OTP) trực tiếp trên trang quản trị mà không cần dừng hệ thống.
*   **FR-ADM-02 (Báo cáo thống kê hiệu năng):** Hệ thống PHẢI cung cấp bảng thông tin trực quan theo thời gian thực (Dashboard) thể hiện các chỉ số quan trọng như: tỷ lệ chuyển đổi qua từng bước, tỷ lệ bỏ cuộc (drop-off rate), thời gian xử lý trung bình và tỷ lệ lỗi OCR/Liveness.

---

## 5. Yêu cầu Phi chức năng (Non-Functional Requirements)

### 5.1 Hiệu năng (Performance)
*   **NFR-PER-01 (Thời gian phản hồi):** Quá trình trích xuất OCR phải hoàn tất trong vòng 2 giây. Việc so khớp khuôn mặt và phân tích liveness phải trả kết quả trong vòng 3 giây kể từ khi dữ liệu được tải lên máy chủ thành công.
*   **NFR-PER-02 (Tổng thời gian xử lý):** Tổng thời gian từ khi khách hàng bắt đầu quy trình đến khi nhận được số tài khoản thanh toán không được quá 180 giây (ở điều kiện kết nối mạng thông thường 3G/4G/5G).
*   **NFR-PER-03 (Khả năng xử lý đồng thời):** Hệ thống phải đáp ứng tối thiểu 200 phiên mở tài khoản đồng thời tại cùng một thời điểm mà không xảy ra hiện tượng trễ hoặc nghẽn mạng.

### 5.2 Độ khả dụng (Availability)
*   **NFR-AV-01 (Thời gian hoạt động):** Hệ thống eKYC và mở tài khoản trực tuyến phải hoạt động liên tục 24/7/365 với cam kết tỷ lệ hoạt động (Uptime SLA) đạt tối thiểu 99.99%, ngoại trừ các khoảng thời gian bảo trì định kỳ đã được thông báo trước.

### 5.3 Bảo mật (Security)
*   **NFR-SEC-01 (Mã hóa đường truyền):** Tất cả các kết nối trao đổi dữ liệu giữa ứng dụng di động, máy chủ API và hệ thống nội bộ phải được mã hóa bằng giao thức bảo mật TLS 1.3.
*   **NFR-SEC-02 (Mã hóa dữ liệu lưu trữ):** Toàn bộ thông tin định danh cá nhân (PII) và dữ liệu sinh trắc học lưu trữ trong cơ sở dữ liệu phải được mã hóa bằng thuật toán tiêu chuẩn AES-256.
*   **NFR-SEC-03 (Giảm thiểu lưu trữ cục bộ):** Ảnh chụp CCCD và video liveness không được phép lưu trữ trên bộ nhớ đệm của thiết bị di động sau khi luồng đăng ký kết thúc hoặc bị hủy bỏ.

### 5.4 Xác thực & Phân quyền (Authentication & Authorization)
*   **NFR-AUT-01 (Xác thực quản trị):** Truy cập vào hệ thống quản trị eKYC (Admin Dashboard) của ngân hàng bắt buộc phải sử dụng cơ chế xác thực đa nhân tố (MFA).
*   **NFR-AUT-02 (Phân quyền RBAC):** Hệ thống phải áp dụng phân quyền dựa trên vai trò (Role-Based Access Control) để tách biệt rõ ràng quyền hạn giữa nhân viên phát triển hệ thống, kiểm soát viên tuân thủ và quản trị viên hệ thống.

### 5.5 Quyền riêng tư & Tuân thủ pháp lý (Privacy & Compliance)
*   **NFR-PRV-01 (Quyền riêng tư dữ liệu):** Hệ thống phải đáp ứng đầy đủ các quy định về bảo vệ dữ liệu cá nhân theo pháp luật hiện hành (ví dụ: Nghị định 13/2023/NĐ-CP của Chính phủ Việt Nam về bảo vệ dữ liệu cá nhân) cũng như các thông tư hướng dẫn về mở tài khoản thanh toán bằng phương thức điện tử của Ngân hàng Nhà nước.

### 5.6 Logging & Kiểm toán (Logging & Audit)
*   **NFR-LOG-01 (Lưu trữ lịch sử kiểm toán):** Toàn bộ nhật ký kiểm toán (audit trails) ghi lại các quyết định của hệ thống phải được lưu trữ an toàn trong thời gian tối thiểu là 10 năm để phục vụ công tác thanh tra, giám sát định kỳ.

### 5.7 Khả năng mở rộng & Độ tin cậy (Scalability & Reliability)
*   **NFR-SCA-01 (Tự động co giãn):** Các dịch vụ vi mô (microservices) xử lý OCR và đối khớp sinh trắc học phải được thiết lập cơ chế tự động mở rộng theo chiều ngang (Horizontal Auto-scaling) khi dung lượng CPU hoặc số lượng kết nối tăng cao đột biến.
*   **NFR-REL-01 (Suy giảm dịch vụ có kiểm soát):** Trong trường hợp hệ thống xác thực CCCD của bên thứ ba gặp sự cố, hệ thống eKYC phải tạm lưu hồ sơ đăng ký vào hàng đợi và hiển thị thông báo tài khoản đang được xử lý để tránh gây gián đoạn đột ngột cho khách hàng.

### 5.8 Khả năng bảo trì & Tính dễ sử dụng (Maintainability & Usability)
*   **NFR-MNT-01 (Thiết kế mô-đun):** Các thành phần chính (công cụ OCR, công cụ so khớp khuôn mặt, dịch vụ tích hợp Core) phải được tách biệt về mặt kiến trúc để có thể nâng cấp thuật toán mà không ảnh hưởng tới hoạt động của các bộ phận khác.
*   **NFR-USA-01 (Khả năng tiếp cận):** Giao diện ứng dụng di động phải trực quan, dễ sử dụng, hỗ trợ hướng dẫn bằng giọng nói và hiển thị các gợi ý đồ họa động giúp người khuyết tật cũng có thể thực hiện đăng ký eKYC thuận lợi.

### 5.9 Khắc phục sự cố sau thiên tai (Disaster Recovery)
*   **NFR-DR-01 (Chỉ số khôi phục):** Mục tiêu điểm khôi phục dữ liệu (RPO) phải $\le 1$ giờ. Mục tiêu thời gian khôi phục dịch vụ (RTO) phải $\le 4$ giờ bằng cách thiết lập cấu hình cơ sở dữ liệu dự phòng hoạt động song song tại hai trung tâm dữ liệu độc lập (Active-Active Geo-redundancy).

---

## 6. Các Giả định (Assumptions)

*   **A-01 (Thiết bị của khách hàng):** Khách hàng sử dụng điện thoại thông minh có camera tự động lấy nét (độ phân giải tối thiểu 8 megapixel) và cài đặt hệ điều hành được hỗ trợ (iOS 14 trở lên hoặc Android 9.0 trở lên).
*   **A-02 (Kết nối mạng):** Thiết bị của khách hàng có kết nối mạng Internet ổn định với tốc độ tải lên/tải xuống tối thiểu là 1 Mbps.
*   **A-03 (Chất lượng giấy tờ):** Khách hàng sở hữu thẻ Căn cước công dân (CCCD) hợp lệ, không bị rách nát, mờ số, mất góc hoặc hết hạn sử dụng.
*   **A-04 (Tính sẵn sàng của bên thứ ba):** Các dịch vụ kết nối ngoài như Cổng tra cứu thông tin quốc gia, cổng đối chiếu AML/PEP toàn cầu và cổng gửi tin nhắn SMS của nhà mạng viễn thông hoạt động ổn định và đáp ứng đúng cam kết chất lượng dịch vụ (SLA).
*   **A-05 (Quy định pháp lý):** Quy chế quản lý của Ngân hàng Nhà nước tiếp tục thừa nhận tính pháp lý của việc mở tài khoản bằng phương thức điện tử và ký kết hợp đồng số không cần chữ ký tay truyền thống.

---

## 7. Quy tắc Nghiệp vụ (Business Rules)

| Mã Quy tắc | Tên Quy tắc | Mô tả / Điều kiện đánh giá | Hành động khi vi phạm |
| :--- | :--- | :--- | :--- |
| **BR-AGE-01** | Giới hạn độ tuổi | Khách hàng đăng ký phải từ đủ 18 tuổi trở lên tại thời điểm mở tài khoản ($Ngày\ sinh \le Ngày\ hiện\ tại - 18\ năm$). | Tự động từ chối. Hiển thị: "Dịch vụ mở tài khoản trực tuyến chỉ áp dụng cho công dân từ đủ 18 tuổi trở lên." |
| **BR-EXP-01** | Hiệu lực của giấy tờ | Ngày hết hạn trích xuất trên CCCD phải lớn hơn ngày hiện tại ($Ngày\ hết\ hạn > Ngày\ hiện\ tại$). | Tự động từ chối. Hiển thị: "Thẻ Căn cước công dân của bạn đã hết hạn sử dụng." |
| **BR-LIV-01** | Ngưỡng thực thể sống | Điểm tin cậy đánh giá thực thể sống (liveness score) phải lớn hơn hoặc bằng: $Score \ge 95\%$. | Yêu cầu khách hàng thực hiện lại thao tác quét khuôn mặt (tối đa 3 lần mỗi phiên). |
| **BR-FAC-01** | Ngưỡng đối khớp mặt | Điểm so khớp ảnh thẻ CCCD và ảnh quét liveness phải lớn hơn hoặc bằng: $Score \ge 85\%$. | Tự động từ chối. Hiển thị: "Nhận diện khuôn mặt không trùng khớp. Vui lòng đến chi nhánh gần nhất để được hỗ trợ." |
| **BR-DUP-01** | Trùng lặp căn cước | Số CCCD đăng ký không được trùng khớp với bất kỳ hồ sơ CIF đang hoạt động nào trong Core Banking. | Ngăn chặn tạo tài khoản mới. Chuyển hướng người dùng đến luồng khôi phục thông tin tài khoản hiện tại. |
| **BR-AML-01** | Quét danh sách cấm | Khách hàng đăng ký không được nằm trong danh sách đen cấm vận hoặc danh sách PEP có rủi ro cao. | Dừng luồng mở tài khoản tự động. Khóa tài khoản tạm thời và chuyển hồ sơ cho phòng Tuân thủ hậu kiểm. |
| **BR-OCR-01** | Ngưỡng tin cậy OCR | Điểm tin cậy trích xuất dữ liệu tổng thể của thẻ phải đạt: $Score \ge 90\%$. | Nếu $75\% \le Score < 90\%$, cho phép người dùng sửa đổi thủ công trên form hiển thị. Nếu $Score < 75\%$, yêu cầu chụp lại ảnh. |
| **BR-LIMIT-01**| Hạn mức giao dịch | Tài khoản thanh toán mở qua kênh eKYC chưa xác thực NFC/Gặp mặt trực tiếp sẽ bị giới hạn tổng hạn mức giao dịch là $100.000.000$ VND/tháng. | Hệ thống Core Banking tự động áp dụng phân lớp tài khoản "eKYC Restricted" với các hạn mức tương ứng. |

---

## 8. Câu chuyện Người dùng (User Stories)

### US-01: Xem điều khoản & Đồng ý bảo mật
*   **Với vai trò là** một khách hàng tiềm năng,  
    **Tôi muốn** xem các điều khoản bảo mật dữ liệu và bấm nút đồng ý,  
    **Để tôi có thể** bắt đầu quy trình eKYC một cách an tâm rằng thông tin cá nhân của mình được bảo mật đúng pháp luật.
*   **Tiêu chí chấp nhận (Acceptance Criteria):**
    *   **Giả sử (Given)** Khách hàng đã mở màn hình đăng ký tài khoản mới trên ứng dụng di động,
    *   **Khi (When)** Khách hàng nhấn nút "Bắt đầu đăng ký",
    *   **Thì (Then)** Ứng dụng phải hiển thị hộp thoại Điều khoản & Chính sách bảo mật dữ liệu cá nhân, nút "Tiếp tục" chỉ được kích hoạt sau khi khách hàng đã tích chọn "Tôi đồng ý".

### US-02: Xác thực mã OTP qua điện thoại
*   **Với vai trò là** một khách hàng tiềm năng,  
    **Tôi muốn** xác thực số điện thoại di động của mình bằng mã khóa OTP gửi qua SMS,  
    **Để** đảm bảo thông tin liên hệ là chính xác và tránh bị kẻ xấu lợi dụng đăng ký giả mạo.
*   **Tiêu chí chấp nhận (Acceptance Criteria):**
    *   **Giả sử** Khách hàng nhập số điện thoại hợp lệ và bấm "Gửi mã OTP",
    *   **Khi** Khách hàng nhập đúng mã OTP nhận được trong vòng 120 giây,
    *   **Thì** Hệ thống xác thực thành công và tự động chuyển sang bước tiếp theo của quy trình. Nếu nhập sai hoặc hết hạn, hiển thị thông báo lỗi và nút "Gửi lại mã".

### US-03: Khung hướng dẫn chụp ảnh giấy tờ
*   **Với vai trò là** một khách hàng tiềm năng,  
    **Tôi muốn** hiển thị khung hướng dẫn rõ ràng trên camera khi chụp ảnh CCCD,  
    **Để tôi có thể** chụp đúng góc độ, đảm bảo chất lượng hình ảnh tốt nhất để hệ thống nhận diện nhanh chóng.
*   **Tiêu chí chấp nhận (Acceptance Criteria):**
    *   **Giả sử** Giao diện camera chụp giấy tờ tùy thân đang hoạt động trong app,
    *   **Khi** Khách hàng hướng camera vào thẻ CCCD,
    *   **Thì** Ứng dụng hiển thị khung chữ nhật định vị màu xanh và tự động chụp hình khi thẻ nằm khớp trong khung, ảnh rõ nét và không bị rung tay.

### US-04: Tự động trích xuất thông tin bằng OCR
*   **Với vai trò là** một hệ thống xử lý,  
    **Tôi muốn** quét và phân tích hình ảnh CCCD bằng công nghệ OCR,  
    **Để** tự động điền các thông tin của khách hàng vào biểu mẫu mà khách hàng không cần gõ phím thủ công.
*   **Tiêu chí chấp nhận (Acceptance Criteria):**
    *   **Giả sử** Ảnh mặt trước và mặt sau CCCD đã được gửi về máy chủ xử lý,
    *   **Khi** Bộ xử lý OCR hoạt động,
    *   **Thì** Hệ thống trích xuất chính xác các thông tin: Họ tên, Số CCCD, Ngày sinh, Địa chỉ, Nơi thường trú và Ngày hết hạn thành các biến dữ liệu tương ứng.

### US-05: Kiểm tra và sửa lỗi OCR
*   **Với vai trò là** một khách hàng tiềm năng,  
    **Tôi muốn** kiểm tra lại và chỉnh sửa các thông tin hệ thống đã trích xuất tự động từ CCCD,  
    **Để** đảm bảo thông tin đăng ký tài khoản của tôi hoàn toàn chính xác.
*   **Tiêu chí chấp nhận (Acceptance Criteria):**
    *   **Giả sử** Quá trình trích xuất OCR hoàn tất và hiển thị form thông tin trên màn hình,
    *   **Khi** Có lỗi nhận diện ký tự do ảnh chụp hơi mờ,
    *   **Thì** Khách hàng có thể nhấn vào trường thông tin đó để gõ sửa lại cho đúng trước khi xác nhận gửi đi.

### US-06: Xác minh thực thể sống (Liveness Check)
*   **Với vai trò là** một khách hàng tiềm năng,  
    **Tôi muốn** quét khuôn mặt chuyển động theo hướng dẫn của hệ thống,  
    **Để** chứng minh tôi là người thật đang trực tiếp thao tác đăng ký chứ không sử dụng hình ảnh hay video tĩnh.
*   **Tiêu chí chấp nhận (Acceptance Criteria):**
    *   **Giả sử** Khách hàng mở camera trước để thực hiện eKYC khuôn mặt,
    *   **Khi** Camera yêu cầu thực hiện hành động ngẫu nhiên (chớp mắt, quay trái, quay phải) và khách hàng hoàn thành đúng hướng dẫn,
    *   **Thì** Hệ thống ghi nhận kết quả xác minh thực thể sống hợp lệ trong vòng 3 giây và chuyển sang bước tiếp theo.

### US-07: So sánh khuôn mặt sinh trắc học
*   **Với vai trò là** một hệ thống xử lý,  
    **Tôi muốn** so sánh khuôn mặt quét trực tiếp với ảnh chân dung trích xuất từ thẻ CCCD,  
    **Để** xác minh chắc chắn rằng người đang thực hiện đăng ký chính là chủ sở hữu hợp pháp của thẻ CCCD đó.
*   **Tiêu chí chấp nhận (Acceptance Criteria):**
    *   **Giả sử** Hệ thống đã có mẫu khuôn mặt quét trực tiếp (liveness) và ảnh chân dung cắt từ thẻ CCCD,
    *   **Khi** Chạy thuật toán đối sánh đặc điểm sinh trắc học khuôn mặt,
    *   **Thì** Hệ thống tính toán điểm tương đồng; nếu điểm đạt từ 85% trở lên thì phê duyệt bước xác thực danh tính này.

### US-08: Tự động kiểm tra thẻ hết hạn
*   **Với vai trò là** một hệ thống xử lý,  
    **Tôi muốn** tự động kiểm tra ngày hết hạn của thẻ CCCD vừa quét,  
    **Để** từ chối các thẻ đã quá hạn sử dụng, tuân thủ đúng quy định về hồ sơ của ngân hàng.
*   **Tiêu chí chấp nhận (Acceptance Criteria):**
    *   **Giả sử** Thông tin Ngày hết hạn của thẻ CCCD đã được OCR trích xuất,
    *   **Khi** So sánh ngày này với ngày hiện tại của hệ thống,
    *   **Thì** Nếu ngày hết hạn nhỏ hơn hoặc bằng ngày hiện tại, hệ thống lập tức từ chối và thông báo lỗi thẻ hết hạn cho khách hàng.

### US-09: Chặn đăng ký đối với người dưới 18 tuổi
*   **Với vai trò là** một kiểm soát viên rủi ro,  
    **Tôi muốn** hệ thống tự động kiểm tra ngày sinh của khách hàng để chặn người dưới 18 tuổi,  
    **Để** đảm bảo tài khoản thanh toán trực tuyến chỉ được cấp cho công dân có đủ năng lực hành vi dân sự theo quy định.
*   **Tiêu chí chấp nhận (Acceptance Criteria):**
    *   **Giả sử** Ngày sinh đã được trích xuất từ CCCD,
    *   **Khi** Tính toán tuổi của khách hàng tại thời điểm đăng ký,
    *   **Thì** Nếu tuổi chưa đủ 18, hệ thống dừng quy trình và thông báo khách hàng không đủ điều kiện mở tài khoản trực tuyến.

### US-10: Kiểm tra trùng lặp thông tin khách hàng (CIF)
*   **Với vai trò là** một hệ thống xử lý,  
    **Tôi muốn** đối chiếu số CCCD mới với danh sách khách hàng hiện hữu trong hệ thống ngân hàng lõi,  
    **Để** tránh tạo ra nhiều mã khách hàng (CIF) khác nhau cho cùng một cá nhân.
*   **Tiêu chí chấp nhận (Acceptance Criteria):**
    *   **Giả sử** Số CCCD của khách hàng đã được trích xuất thành công,
    *   **Khi** Thực hiện tìm kiếm trùng lặp trên cơ sở dữ liệu khách hàng của ngân hàng,
    *   **Thì** Nếu số CCCD đã tồn tại dưới một mã CIF khác, hệ thống chặn mở tài khoản mới và hướng dẫn khách hàng sử dụng dịch vụ khôi phục thông tin đăng nhập.

### US-11: Quét danh sách cấm vận AML thời gian thực
*   **Với vai trò là** một kiểm soát viên phòng chống rửa tiền,  
    **Tôi muốn** hệ thống tự động kiểm tra danh sách trừng phạt/PEP trước khi tạo tài khoản,  
    **Để** ngăn ngừa việc mở tài khoản cho các đối tượng vi phạm pháp luật hoặc có rủi ro chính trị cao mà không qua phê duyệt đặc biệt.
*   **Tiêu chí chấp nhận (Acceptance Criteria):**
    *   **Giả sử** Họ tên và thông tin cá nhân của khách hàng đã được xác minh đầy đủ,
    *   **Khi** Hệ thống gọi API kiểm tra danh sách AML/PEP,
    *   **Thì** Nếu phát hiện trùng khớp thông tin, hệ thống tự động gắn cờ đỏ "Red Flag", dừng luồng mở tự động và gửi thông báo cảnh báo đến bộ phận tuân thủ xử lý.

### US-12: Gọi API Core tạo tài khoản tự động
*   **Với vai trò là** một hệ thống xử lý,  
    **Tôi muốn** gửi gói tin thông tin khách hàng hợp lệ đến hệ thống Core Banking qua API,  
    **Để** tự động khởi tạo hồ sơ khách hàng (CIF) và số tài khoản thanh toán mà không cần nhân viên nhập liệu.
*   **Tiêu chí chấp nhận (Acceptance Criteria):**
    *   **Giả sử** Khách hàng đã vượt qua tất cả các bước xác thực tự động (OCR, Liveness, Face Match, AML, Age),
    *   **Khi** Hệ thống gửi lệnh yêu cầu tạo tài khoản đến API Core Banking,
    *   **Thì** Hệ thống Core Banking phản hồi tạo thành công, trả về số CIF và số tài khoản thanh toán trong vòng 2 giây.

### US-13: Gửi tin nhắn SMS chào mừng ngay lập tức
*   **Với vai trò là** một khách hàng vừa mở tài khoản thành công,  
    **Tôi muốn** nhận ngay một tin nhắn SMS và Email chào mừng chứa số tài khoản mới mở,  
    **Để** tôi biết chắc chắn tài khoản của mình đã hoạt động và có thể bắt đầu giao dịch.
*   **Tiêu chí chấp nhận (Acceptance Criteria):**
    *   **Giả sử** Hệ thống Core Banking đã tạo xong số tài khoản thanh toán,
    *   **Khi** Giao diện đăng ký báo thành công,
    *   **Thì** Hệ thống gửi ngay tin nhắn SMS và thư điện tử Email chào mừng hiển thị số tài khoản của khách hàng (đã được che ẩn bớt số ở giữa để bảo mật).

### US-14: Ghi nhật ký eKYC phục vụ kiểm toán
*   **Với vai trò là** một kiểm toán viên ngân hàng,  
    **Tôi muốn** hệ thống ghi lại chi tiết các bước xử lý và điểm số eKYC của từng giao dịch đăng ký,  
    **Để** tôi có thể truy vết lịch sử phê duyệt khi có yêu cầu thanh tra của các cơ quan quản lý nhà nước.
*   **Tiêu chí chấp nhận (Acceptance Criteria):**
    *   **Giả sử** Một giao dịch đăng ký eKYC kết thúc (cho dù thành công hay bị từ chối),
    *   **Khi** Dữ liệu được cập nhật trạng thái cuối,
    *   **Thì** Hệ thống tự động ghi lại toàn bộ lịch sử thao tác, điểm số xác thực khuôn mặt, độ tin cậy OCR, thời gian xử lý và lưu trữ trong phân vùng dữ liệu an toàn của ngân hàng.

### US-15: Thay đổi ngưỡng so khớp khuôn mặt
*   **Với vai trò là** một quản trị viên hệ thống,  
    **Tôi muốn** điều chỉnh tỷ lệ phần trăm đối khớp khuôn mặt tối thiểu trên giao diện quản lý,  
    **Để** tôi có thể tối ưu hóa tỷ lệ đăng ký thành công của khách hàng mà vẫn đảm bảo an toàn rủi ro theo từng thời kỳ.
*   **Tiêu chí chấp nhận (Acceptance Criteria):**
    *   **Giả sử** Quản trị viên hệ thống đăng nhập thành công vào Admin Dashboard bằng tài khoản có xác thực MFA,
    *   **Khi** Quản trị viên thay đổi tham số "Ngưỡng đối khớp khuôn mặt" từ 85% thành 80% và lưu lại,
    *   **Thì** Tham số mới ngay lập tức được áp dụng cho tất cả các giao dịch đăng ký eKYC được khởi tạo sau thời điểm đó.

---

## 9. Ca Sử Dụng (Use Cases)

### Ca Sử Dụng 1: Quy trình mở tài khoản tự động thành công (Happy Path)

*   **Mã ca sử dụng:** UC-01
*   **Tên ca sử dụng:** Mở tài khoản tự động qua eKYC (STP)
*   **Tác nhân chính:** Khách hàng tiềm năng, Hệ thống eKYC, Core Banking, Hệ thống gửi thông báo, Hệ thống kiểm soát rủi ro.
*   **Điều kiện tiên quyết:** Khách hàng chưa có tài khoản tại Ngân hàng ABC, sở hữu CCCD hợp lệ và điện thoại thông minh kết nối mạng.
*   **Tác nhân kích hoạt:** Khách hàng bấm chọn "Đăng ký mở tài khoản trực tuyến" trên ứng dụng di động.
*   **Luồng xử lý chính:**
    1. Khách hàng nhập số điện thoại và tích chọn đồng ý điều khoản bảo mật dữ liệu.
    2. Hệ thống gửi mã OTP; Khách hàng nhập đúng mã OTP để xác nhận số điện thoại.
    3. Khách hàng thực hiện chụp ảnh mặt trước và mặt sau của thẻ CCCD.
    4. Khách hàng quay video khuôn mặt theo hướng dẫn của ứng dụng (Liveness check).
    5. Bộ máy OCR của hệ thống trích xuất thông tin cá nhân từ CCCD với điểm tin cậy đạt 94%.
    6. Hệ thống thực hiện đối so khớp khuôn mặt giữa ảnh quét liveness và ảnh thẻ CCCD đạt kết quả tương đồng 91% (lớn hơn ngưỡng yêu cầu 85%).
    7. Hệ thống rủi ro chạy tầm soát dữ liệu, xác nhận không trùng số CCCD hiện hữu và không nằm trong danh sách đen AML/PEP.
    8. Hệ thống gọi API Core Banking thực hiện tạo mã CIF khách hàng mới và khởi tạo tài khoản thanh toán thành công.
    9. Hệ thống thông báo tự động gửi SMS chào mừng chứa số tài khoản đã che ẩn và Email hướng dẫn tạo mật khẩu đăng nhập.
    10. Ứng dụng di động hiển thị thông báo chúc mừng kèm số tài khoản mới mở của khách hàng.
*   **Luồng thay thế:**
    *   *Tại bước 5:* Điểm tin cậy trích xuất OCR chỉ đạt 82%. Hệ thống hiển thị form điền sẵn và yêu cầu khách hàng kiểm tra, tự chỉnh sửa các chữ cái bị lỗi trước khi bấm nút xác nhận.
*   **Luồng ngoại lệ:**
    *   *Tại bước 2:* Khách hàng nhập sai mã OTP quá 3 lần. Hệ thống tự động khóa tính năng đăng ký của số điện thoại đó trong 15 phút.
    *   *Tại bước 3:* Ảnh chụp thẻ CCCD bị lóa hoặc mất góc. Ứng dụng di động hiển thị cảnh báo và yêu cầu chụp lại ảnh.
*   **Điều kiện sau khi hoàn thành:** Hồ sơ khách hàng và tài khoản thanh toán đã được tạo lập trên hệ thống ngân hàng lõi, thông báo kích hoạt được gửi đi, nhật ký giao dịch được lưu vết hoàn toàn.
*   **Mức độ ưu tiên:** Cao.

---

### Ca Sử Dụng 2: Từ chối mở tài khoản do không khớp nhận diện khuôn mặt

*   **Mã ca sử dụng:** UC-02
*   **Tên ca sử dụng:** Từ chối mở tài khoản do lỗi đối khớp sinh trắc học
*   **Tác nhân chính:** Khách hàng tiềm năng, Hệ thống eKYC
*   **Điều kiện tiên quyết:** Khách hàng đã hoàn thành xác thực OTP và tải lên ảnh CCCD hợp lệ.
*   **Tác nhân kích hoạt:** Khách hàng hoàn thành bước quét khuôn mặt liveness.
*   **Luồng xử lý chính:**
    1. Khách hàng thực hiện quét liveness khuôn mặt qua camera trước.
    2. Hệ thống eKYC xác nhận vượt qua bài kiểm tra thực thể sống (Liveness Pass).
    3. Hệ thống tiến hành so sánh dữ liệu khuôn mặt quét động với ảnh chân dung trên thẻ CCCD đã chụp trước đó.
    4. Thuật toán trả về điểm tương đồng chỉ đạt 65% (nhỏ hơn ngưỡng quy định là 85%).
    5. Hệ thống xác định khuôn mặt không trùng khớp với giấy tờ tùy thân và dừng quy trình đăng ký.
    6. Màn hình ứng dụng hiển thị thông báo từ chối: *"Rất tiếc, chúng tôi không thể xác minh danh tính của bạn tự động. Vui lòng mang CCCD bản gốc đến chi nhánh Ngân hàng ABC gần nhất để được hỗ trợ trực tiếp."*
*   **Luồng thay thế:** Không có.
*   **Luồng ngoại lệ:**
    *   *Tại bước 1:* Quá trình quét khuôn mặt bị lỗi do ánh sáng yếu. Hệ thống yêu cầu quét lại. Nếu quét lại lỗi quá 3 lần, ứng dụng sẽ tạm khóa tài khoản đăng ký này trong 24 giờ.
*   **Điều kiện sau khi hoàn thành:** Giao dịch mở tài khoản bị hủy bỏ hoàn toàn. Không có CIF hay tài khoản nào được tạo lập trong hệ thống Core Banking. Hồ sơ giao dịch lỗi được ghi vào nhật ký hệ thống kèm điểm đối khớp 65% để phục vụ hậu kiểm.
*   **Mức độ ưu tiên:** Cao.

---

### Ca Sử Dụng 3: Dừng mở tài khoản tự động do phát hiện cảnh báo rủi ro AML/PEP

*   **Mã ca sử dụng:** UC-03
*   **Tên ca sử dụng:** Dừng mở tài khoản tự động do phát hiện cảnh báo rủi ro
*   **Tác nhân chính:** Khách hàng tiềm năng, Hệ thống kiểm soát rủi ro, Core Banking
*   **Điều kiện tiên quyết:** Khách hàng đã hoàn tất bước OCR và xác minh sinh trắc học khuôn mặt đạt yêu cầu.
*   **Tác nhân kích hoạt:** Hệ thống chạy kiểm tra thông tin khách hàng trên cơ sở dữ liệu quản trị rủi ro.
*   **Luồng xử lý chính:**
    1. Hệ thống gửi thông tin Họ tên, Ngày sinh của khách hàng để đối chiếu với danh sách cấm vận AML và danh sách chính trị gia PEP toàn cầu.
    2. Hệ thống kiểm soát rủi ro phát hiện họ tên khách hàng trùng khớp hoàn toàn với một thực thể nằm trong danh sách cấm vận tài chính.
    3. Hệ thống lập tức hủy bỏ luồng xử lý tự động xuyên suốt (STP).
    4. Không có tài khoản thanh toán nào được kích hoạt tự động trên hệ thống Core Banking.
    5. Ứng dụng di động hiển thị thông báo chung chung để đảm bảo nghiệp vụ: *"Cảm ơn bạn đã đăng ký thông tin. Hồ sơ của bạn đang được xử lý kiểm tra bổ sung. Chúng tôi sẽ liên hệ lại với bạn qua số điện thoại đăng ký trong vòng 24 giờ."*
    6. Hệ thống tự động đẩy hồ sơ eKYC này vào hàng chờ phê duyệt đặc biệt của Kiểm soát viên Tuân thủ để điều tra làm rõ.
*   **Luồng thay thế:**
    *   *Tại bước 2:* Phát hiện trùng khớp thông tin dạng nghi vấn nhẹ (không trùng ngày sinh). Tài khoản vẫn được tạo lập nhưng tự động gắn cờ khóa chiều ghi nợ và ghi có (Blocked status) cho đến khi phòng Tuân thủ kiểm tra phê duyệt thủ công.
*   **Luồng ngoại lệ:** Không có.
*   **Điều kiện sau khi hoàn thành:** Giao dịch eKYC tự động bị chặn. Hồ sơ đăng ký được đẩy vào luồng xử lý thủ công của bộ phận kiểm soát rủi ro.
*   **Mức độ ưu tiên:** Đặc biệt quan trọng.

---

## 10. Rủi ro & Biện pháp Giảm thiểu (Risks & Mitigations)

| Rủi ro | Tác động | Khả năng xảy ra | Biện pháp giảm thiểu |
| :--- | :--- | :--- | :--- |
| **Giả mạo danh tính bằng công nghệ cao (Deepfake/Video Replay)** | Nghiêm trọng | Trung bình | Tích hợp thuật toán **Phát hiện thực thể sống (Liveness Detection)** đa lớp, yêu cầu hành động tương tác ngẫu nhiên kết hợp phân tích chiều sâu hình ảnh để ngăn chặn sử dụng ảnh in hoặc màn hình trình chiếu video. |
| **Sai sót trong nhận diện OCR (đặc biệt đối với thẻ cũ, xước mờ)** | Trung bình | Cao | 1. Thiết lập thư viện hướng dẫn chụp ảnh thông minh trên ứng dụng di động.<br>2. Thiết kế màn hình xác nhận thông tin sau trích xuất, cho phép khách hàng tự sửa đổi thủ công và tự động đánh dấu các tài khoản sửa đổi để hậu kiểm ngẫu nhiên. |
| **Sự cố gián đoạn kết nối hệ thống Core Banking** | Cao | Thấp | Xây dựng cơ chế hàng đợi xử lý bất đồng bộ (Queue Message). Nếu API Core Banking phản hồi lỗi timeout, hệ thống eKYC ghi nhận trạng thái chờ xử lý, gửi tin nhắn xin lỗi khách hàng và tự động kích hoạt tạo tài khoản khi đường truyền Core Banking khôi phục. |
| **Rò rỉ thông tin cá nhân khách hàng (Data Leak)** | Nghiêm trọng | Thấp | 1. Không lưu trữ tệp ảnh thô hay video quét khuôn mặt trên thiết bị di động của khách hàng.<br>2. Thực hiện mã hóa dữ liệu đầu cuối (End-to-End Encryption) trên đường truyền và mã hóa toàn bộ dữ liệu PII lưu trong cơ sở dữ liệu bằng thuật toán AES-256. |
| **Tỷ lệ báo động giả (False-Positive) danh sách đen AML quá cao** | Trung bình | Trung bình | Nâng cấp thuật toán tìm kiếm mờ (fuzzy search) kết hợp đối chiếu nhiều trường thông tin cùng lúc (Họ tên + Ngày sinh + Số CCCD) để thu hẹp kết quả trùng khớp, giảm thiểu công sức hậu kiểm của nhân viên tuân thủ. |
| **Tấn công bằng nông trại thiết bị (Device Farm / Đăng ký hàng loạt)** | Cao | Trung bình | Áp dụng giải pháp định danh thiết bị (Device Fingerprinting), kết nối kiểm tra địa lý IP và giới hạn số lượng đăng ký tài khoản mới tối đa trên một thiết bị/một địa chỉ IP trong vòng 24 giờ. |

---

## 11. Các Cải tiến trong Tương lai (Future Enhancements)

Khi giai đoạn đầu của dự án mở tài khoản tự động (eKYC) vận hành ổn định, Ngân hàng ABC có thể cân nhắc tích hợp thêm các công nghệ sau để nâng cao trải nghiệm và quản trị rủi ro tốt hơn:

1.  **Đăng nhập bằng Sinh trắc học (Biometric Login):** Tích hợp vân tay (TouchID) và nhận diện khuôn mặt (FaceID) sẵn có của điện thoại để đăng nhập ứng dụng nhanh chóng, thay thế hoàn toàn cho mật khẩu ký tự truyền thống.
2.  **Đọc thông tin bằng chip NFC:** Khai thác tính năng quét NFC trên thiết bị di động để đọc trực tiếp dữ liệu mã hóa lưu trong chip của thẻ CCCD gắn chip mới. Điều này mang lại tính xác thực danh tính tuyệt đối và không lo ngại lỗi trích xuất ký tự OCR.
3.  **Video KYC hỗ trợ từ xa (rKYC):** Phát triển tính năng gọi video trực tuyến trong app để kết nối trực tiếp khách hàng với nhân viên ngân hàng đối với các dịch vụ cấp hạn mức tín dụng hoặc đăng ký gói dịch vụ tài chính cao cấp có rủi ro lớn.
4.  **Hệ thống phân tích hành vi gian lận bằng AI:** Sử dụng mô hình học máy theo dõi các cử chỉ chạm màn hình, tốc độ điền form và hướng di chuyển thiết bị của khách hàng trong quá trình đăng ký để phát hiện sớm các dấu hiệu thao túng của robot tự động hoặc kẻ gian giả mạo.
5.  **Tích hợp chữ ký số cá nhân (e-Signature):** Kết nối với các tổ chức cung cấp dịch vụ chứng thực chữ ký số công cộng, cho phép khách hàng ký kết trực tuyến các hợp đồng vay vốn, mở thẻ tín dụng ngay trên ứng dụng mà không cần đến quầy giao dịch.

---

## 12. Kết luận

Mục tiêu hiện thực hóa **"Không vận hành thủ công" (Zero Manual Operation)** của Ngân hàng ABC là hoàn toàn khả thi và thực tiễn nếu áp dụng đồng bộ các giải pháp công nghệ eKYC tiên tiến đi kèm quy trình tích hợp hệ thống chặt chẽ. Việc tự động hóa tối đa từ khâu quét thông tin, đối khớp sinh trắc học đến tầm soát rủi ro AML và khởi tạo tài khoản trên Core Banking giúp ngân hàng tối ưu hóa quy mô khách hàng mới với chi phí vận hành tiệm cận bằng 0.

Tài liệu Phân tích Nghiệp vụ này tạo ra nền tảng yêu cầu vững chắc cho các đội ngũ thiết kế, phát triển và kiểm thử hệ thống. Đảm bảo tuân thủ nghiêm ngặt các quy định pháp luật cùng với trải nghiệm khách hàng mượt mà sẽ là chìa khóa giúp Ngân hàng ABC bứt phá và khẳng định vị thế dẫn đầu trong kỷ nguyên ngân hàng số.

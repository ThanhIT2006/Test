# Yêu Cầu Phi Chức Năng (Non-Functional Requirements) - Hệ Thống Smart Hospital

Tài liệu này đặc tả chi tiết các yêu cầu phi chức năng (NFR) nhằm đảm bảo hệ thống Smart Hospital vận hành ổn định, an toàn, có khả năng mở rộng tốt và tuân thủ các quy chuẩn y tế nghiêm ngặt.

---

## Danh Sách Các Yêu Cầu Phi Chức Năng (NFR)

| Mã NFR | Nhóm Yêu Cầu | Tên Yêu Cầu | Tiêu Chí Đo Lường & Đặc Tả Kỹ Thuật | Mức Độ Quan Trọng |
| :--- | :--- | :--- | :--- | :--- |
| **NFR-01** | **Performance** | Thời gian phản hồi hệ thống (Response Time) | - 95% số lượng request API cơ bản (tiếp nhận, tra cứu lịch sử khám) phải có thời gian phản hồi `< 200ms`. <br>- Các câu truy vấn báo cáo nghiệp vụ phức tạp phải hoàn thành `< 5s`.<br>- Tải phim chẩn đoán hình ảnh đã nén từ hệ thống PACS về HIS viewer `< 3s`. | **High** |
| **NFR-02** | **Performance** | Khả năng tải đồng thời (Concurrency) | - Hệ thống phải đáp ứng tối thiểu `2,000` người dùng nội bộ (bác sĩ, thu ngân, dược sĩ) hoạt động đồng thời (Active Users) không trễ.<br>- Đáp ứng `10,000` bệnh nhân truy cập, đặt lịch từ xa qua App/Web tại cùng một thời điểm. | **High** |
| **NFR-03** | **Security** | Mã hóa dữ liệu (Data Encryption) | - Toàn bộ dữ liệu truyền tải trên mạng (Data in Transit) bắt buộc sử dụng giao thức HTTPS bảo mật chuẩn `TLS 1.3`.<br>- Dữ liệu lưu trữ trong DB (Data at Rest), đặc biệt là bệnh án EMR và thông tin cá nhân bệnh nhân phải được mã hóa chuẩn `AES-256`. | **High** |
| **NFR-04** | **Security** | Xác thực & Phân quyền (Auth & RBAC) | - Hệ thống sử dụng giao thức `OAuth2 / OpenID Connect` cho xác thực.<br>- Áp dụng xác thực hai yếu tố (2FA/OTP) đối với tài khoản Bác sĩ khi ký số bệnh án và tài khoản Quản trị viên hệ thống.<br>- Phân quyền dựa trên vai trò nghiệp vụ (Role-Based Access Control - RBAC) đến từng chức năng/nút cụ thể. | **High** |
| **NFR-05** | **Availability** | Độ sẵn sàng hệ thống (Uptime) | - Cam kết độ khả dụng của hệ thống đạt tối thiểu `99.99%` (Uptime 24/7/365).<br>- Thời gian ngừng hoạt động ngoài kế hoạch (Unplanned Downtime) không vượt quá 52.56 phút/năm. | **High** |
| **NFR-06** | **Availability** | Khôi phục thảm họa (Disaster Recovery) | - Hệ thống hoạt động theo mô hình High Availability (HA) trên môi trường Multi-Zone.<br>- Chỉ số mục tiêu điểm phục hồi: `RPO (Recovery Point Objective) < 15 phút` (tối đa mất 15 phút dữ liệu).<br>- Chỉ số mục tiêu thời gian phục hồi: `RTO (Recovery Time Objective) < 4 giờ` để chuyển đổi sang hệ thống dự phòng (Failover). | **High** |
| **NFR-07** | **Scalability** | Khả năng mở rộng chiều ngang (Horizontal Scaling) | - Các service lõi (HIS, API Gateway) phải được đóng gói container (Docker/Kubernetes) và có khả năng tự động co giãn (Auto-scaling) theo tải lượng CPU (khi CPU Load `> 70%` trong 2 phút liên tục). | **Medium** |
| **NFR-08** | **Scalability** | Khả năng mở rộng lưu trữ (Storage Scalability) | - Hạ tầng lưu trữ hình ảnh y khoa PACS phải có khả năng mở rộng linh hoạt theo dạng Object Storage để đáp ứng dung lượng lưu trữ tăng trung bình `5-10 TB` mỗi năm của một bệnh viện đa khoa lớn. | **High** |
| **NFR-09** | **Maintainability** | Kiến trúc Microservices | - Hệ thống được xây dựng trên kiến trúc Microservices để đảm bảo các lỗi cục bộ tại một module (ví dụ: lỗi Module Portal bệnh nhân) không làm gián đoạn các module lõi khác như Khám chữa bệnh (HIS) hay Xét nghiệm (LIS). | **Medium** |
| **NFR-10** | **Maintainability** | Tài liệu hóa API (API Documentation) | - 100% API hệ thống phải có tài liệu đặc tả chuẩn `OpenAPI 3.0 (Swagger)` tự động tạo từ code nhằm phục vụ cho việc tích hợp, mở rộng chức năng với các đối tác thứ ba (như ví điện tử, phần mềm nhân sự). | **Medium** |
| **NFR-11** | **Reliability** | Nhất quán dữ liệu (Data Consistency) | - Đảm bảo tính toàn vẹn và nhất quán dữ liệu tuyệt đối (ACID Transaction) khi thực hiện thu viện phí, cấp phát thuốc, và cập nhật bệnh án.<br>- Áp dụng Saga pattern cho các giao dịch liên dịch vụ (Distributed Transactions). | **High** |
| **NFR-12** | **Reliability** | Khả năng chịu lỗi (Fault Tolerance) | - Khi cổng BHYT hoặc SMS Gateway bên ngoài mất kết nối, hệ thống không được crash mà phải lưu các thông điệp vào hàng đợi (Message Queue) để tự động gửi lại khi kết nối được phục hồi. Bệnh nhân vẫn khám bệnh bình thường. | **High** |
| **NFR-13** | **Logging** | Nhật ký hệ thống tập trung (Centralized Logging) | - Lưu trữ tập trung toàn bộ nhật ký ứng dụng và hệ thống (Application & System Logs) qua mô hình ELK Stack hoặc Grafana Loki.<br>- Phân cấp rõ ràng các mức độ log: `INFO`, `WARN`, `ERROR` và cấu hình cảnh báo tự động qua Slack/Telegram khi có log `FATAL/ERROR` liên tục. | **Medium** |
| **NFR-14** | **Backup** | Chiến lược sao lưu (Backup Strategy) | - Tự động sao lưu dữ liệu (Automated Database Backup) định kỳ hàng ngày (Daily Full Backup) vào lúc 01h00 sáng.<br>- Lưu trữ bản backup tại tối thiểu 2 địa điểm vật lý khác nhau hoặc 2 Cloud Regions khác nhau.<br>- Dữ liệu sao lưu phải được mã hóa và lưu trữ tối thiểu trong `5 năm` theo quy định lưu trữ hồ sơ y tế. | **High** |
| **NFR-15** | **Audit** | Nhật ký giám sát hành vi (Audit Trail) | - Mọi hành động thao tác dữ liệu nhạy cảm như xem bệnh án EMR, thay đổi đơn thuốc, xóa/chỉnh sửa thông tin viện phí phải được ghi vết tự động (chứa thông tin: User ID, IP, Action, Timestamp, Giá trị cũ, Giá trị mới).<br>- Nhật ký Audit Trail này được lưu trữ riêng biệt ở chế độ Chỉ đọc (Read-only) và không ai có quyền xóa hoặc sửa đổi (kể cả admin cấp cao). | **High** |
| **NFR-16** | **Compliance** | Tiêu chuẩn trao đổi dữ liệu y tế | - Hệ thống phải tuân thủ chuẩn `HL7 FHIR` cho việc tích hợp, trao đổi dữ liệu y tế liên viện.<br>- Tích hợp hình ảnh y khoa chuẩn `DICOM` cho module PACS.<br>- Khai báo thuốc tuân thủ chuẩn danh mục Bộ Y tế và cổng Dược quốc gia. | **High** |
| **NFR-17** | **Compliance** | Tuân thủ an toàn dữ liệu cá nhân | - Hệ thống phải tuân thủ Nghị định 13/2023/NĐ-CP về Bảo vệ dữ liệu cá nhân (Việt Nam) và các tiêu chuẩn bảo mật dữ liệu sức khỏe quốc tế tương đương HIPAA (Mỹ), đảm bảo thông tin bệnh nhân không bị rò rỉ hoặc khai thác trái phép. | **High** |

---

## Nhận Xét Của Solution Architect Về Thiết Kế Hệ Thống:

Các yêu cầu phi chức năng trên được xây dựng dựa trên đặc thù **y khoa và cứu chữa người bệnh**:
1. **Tính sẵn sàng (NFR-05) và Chịu lỗi (NFR-12)** được đặt lên hàng đầu: Hệ thống HIS tại bệnh viện không được phép dừng hoạt động, vì một phút dừng hệ thống có thể ảnh hưởng trực tiếp đến tính mạng của bệnh nhân trong phòng cấp cứu/phòng mổ.
2. **Tính bảo mật và Nhật ký kiểm toán (NFR-03, NFR-04, NFR-15, NFR-17)** là bắt buộc về mặt pháp lý: Dữ liệu y khoa là thông tin cá nhân cực kỳ nhạy cảm. Hệ thống bắt buộc phải kiểm soát chặt chẽ ai đã xem bệnh án của ai vào lúc nào để phục vụ công tác thanh tra khi có sự cố y khoa xảy ra.

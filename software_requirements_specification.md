# Tài Liệu Đặc Tả Yêu Cầu Phần Mềm (Software Requirements Specification - SRS)
## Dự Án: Hệ Thống Bệnh Viện Thông Minh (Smart Hospital)
### Tiêu chuẩn áp dụng: IEEE Std 830-1998

---

## 1. Introduction (Giới Thiệu)

### 1.1. Purpose (Mục Đích)
Tài liệu Đặc tả Yêu cầu Phần mềm (SRS) này xác định toàn bộ các yêu cầu chức năng, phi chức năng, kiến trúc hệ thống, thiết kế dữ liệu và giao diện cho dự án xây dựng hệ thống **Smart Hospital (Hệ thống Quản lý Bệnh viện Đa khoa)**. Đối tượng sử dụng tài liệu này bao gồm Đội ngũ phát triển (Developers, QAs), Quản trị dự án (PMs), Khách hàng (Ban Giám Đốc bệnh viện) và các chuyên gia tư vấn giám sát.

### 1.2. Scope of Project (Phạm Vi Dự Án)
Dự án Smart Hospital nhằm số hóa toàn bộ quy trình khám chữa bệnh ngoại trú và điều trị nội trú của bệnh viện đa khoa quy mô lớn. Hệ thống bao gồm 5 cấu phần chính:
1.  **HIS (Hospital Information System):** Quản lý tiếp đón và khám bệnh lâm sàng.
2.  **EMR (Electronic Medical Record):** Bệnh án điện tử liên thông ký số thay thế hoàn toàn hồ sơ giấy.
3.  **LIS & PACS (Cận lâm sàng):** Quản lý xét nghiệm kết nối máy y tế và quản lý lưu trữ hình ảnh DICOM không in phim.
4.  **Billing & BHYT:** Quyết toán tài chính viện phí và tự động giám định chống xuất toán bảo hiểm y tế.
5.  **Patient Portal (App/Web):** Cổng thông tin tương tác số cho bệnh nhân (đặt lịch, xem kết quả, thanh toán).

### 1.3. Definitions, Acronyms, and Abbreviations
*   **HIS (Hospital Information System):** Hệ thống thông tin quản lý bệnh viện.
*   **EMR (Electronic Medical Record):** Bệnh án điện tử của người bệnh.
*   **LIS (Laboratory Information System):** Hệ thống quản lý thông tin phòng xét nghiệm.
*   **PACS (Picture Archiving and Communication System):** Hệ thống lưu trữ và truyền hình ảnh y khoa.
*   **DICOM (Digital Imaging and Communications in Medicine):** Tiêu chuẩn truyền tải và lưu trữ ảnh y khoa.
*   **HL7 / FHIR (Fast Healthcare Interoperability Resources):** Tiêu chuẩn trao đổi dữ liệu y tế quốc tế.
*   **BHYT (Bảo hiểm Y tế):** Hệ thống Bảo hiểm Xã hội/Bảo hiểm y tế quốc gia.

---

## 2. Overall Description (Mô Tả Tổng Quan)

### 2.1. Product Perspective
Hệ thống Smart Hospital là một giải pháp kiến trúc phân tán (Microservices) chạy trên mô hình 3-Tier kinh điển. Hệ thống kết nối trực tiếp với các thiết bị phần cứng cận lâm sàng (máy xét nghiệm, máy chụp X-Quang, CT, MRI) thông qua các giao thức chuẩn y tế, đồng thời tích hợp API hai chiều với Cổng giám định BHYT Quốc gia và Cổng Dược Quốc gia.

### 2.2. Work Flow (Luồng Nghiệp Vụ Tổng Quát)
Quy trình hoạt động khép kín của hệ thống được tóm tắt như sau:
1.  **Đăng ký:** Bệnh nhân đặt lịch trực tuyến qua App hoặc check-in quét QR tại Kiosk của bệnh viện.
2.  **Lâm sàng:** Bác sĩ khám lâm sàng, xem EMR cũ và ra chỉ định cận lâm sàng (nếu cần).
3.  **Xét nghiệm/Chụp phim:** Bệnh nhân thanh toán phí CLS trực tuyến hoặc tại quầy, KTV lấy mẫu/chụp phim, kết quả tự động đồng bộ về EMR.
4.  **Kết luận:** Bác sĩ kết luận bệnh theo mã ICD-10 và kê đơn thuốc điện tử ký số CA.
5.  **Thanh toán:** Thu ngân quyết toán chi phí, tự động tính chênh lệch BHYT chi trả.
6.  **Cấp phát:** Dược sĩ quét mã vạch cấp thuốc cho bệnh nhân ra về.

---

## 3. Product Perspective (Bối Cảnh Sản Phẩm)

Smart Hospital không hoạt động độc lập mà là hạt nhân trung tâm kết nối các hệ thống công nghệ y tế và hành chính công:

```
                  ┌───────────────────────────────┐
                  │   Cổng Giám Định BHYT QG      │
                  └───────────────▲───────────────┘
                                  │ API
┌────────────────────────┐  ┌─────▼─────┐  ┌────────────────────────┐
│ Máy Xét Nghiệm (LIS)   ├──►  SYSTEM   ◄──┤ Cổng Dược Quốc Gia     │
└────────────────────────┘  │   SMART   │  └────────────────────────┘
┌────────────────────────┐  │  HOSPITAL │  ┌────────────────────────┐
│ Thiết bị Chụp (PACS)   ├──►           ◄──┤ Ngân Hàng / VietQR     │
└────────────────────────┘  └───────────┘  └────────────────────────┘
```

---

## 4. User Classes and Characteristics (Phân Lớp Người Dùng)

Hệ thống phân quyền truy cập nghiêm ngặt dựa trên vai trò (Role-Based Access Control - RBAC):

| Nhóm Người Dùng (User Class) | Số lượng dự kiến | Trình độ tin học | Quyền truy cập chính trên hệ thống |
| :--- | :--- | :--- | :--- |
| **Bệnh nhân (Patient)** | Hàng trăm ngàn người | Phổ thông | Đặt lịch khám, thanh toán hóa đơn, tra cứu lịch sử bệnh án cá nhân, nhận thông báo. |
| **Bác sĩ (Doctor)** | 200 - 500 bác sĩ | Khá | Xem lịch sử EMR, ghi nhận thông tin khám lâm sàng, chỉ định CLS, kê đơn thuốc điện tử, ký số phê duyệt. |
| **Điều dưỡng (Nurse)** | 500 - 1000 người | Trung bình | Tiếp nhận bệnh nhân tại phòng khám, đo và ghi nhận chỉ số sinh tồn (vitals), hỗ trợ thủ thuật điều trị. |
| **Nhân viên thu ngân / Tiếp đón** | 50 - 100 người | Khá | Thực hiện đăng ký khám tại quầy, thu tiền tạm ứng, quyết toán BHYT, xuất hóa đơn điện tử. |
| **Dược sĩ (Pharmacist)** | 50 - 100 người | Khá | Tiếp nhận đơn thuốc đã thanh toán, đối khớp barcode kiểm tra thuốc, cấp phát thuốc, quản lý kho dược lẻ. |
| **Kỹ thuật viên xét nghiệm / CĐHA** | 100 - 200 người | Khá | Quản lý mẫu xét nghiệm, điều khiển máy chụp chiếu cận lâm sàng, nhập kết luận cận lâm sàng số. |
| **Ban Giám Đốc / Admin** | 5 - 10 người | Khá | Xem báo cáo Dashboard BI vận hành và tài chính thời gian thực, quản trị hệ thống và phân quyền. |

---

## 5. Functional Requirements (Yêu Cầu Chức Năng)

Dưới đây là bảng tổng hợp các yêu cầu chức năng (FR) chính của hệ thống Smart Hospital:

| Mã FR | Tên Chức Năng | Mô Tả Yêu Cầu Nghiệp Vụ | Actor | Độ Ưu Tiên |
| :--- | :--- | :--- | :--- | :---: |
| **FR-01** | Đăng ký & phân buồng tự động | Quét QR trên CCCD/BHYT, tự động phân phòng khám dựa trên chuyên khoa và tải lượng phòng khám thực tế. | Tiếp đón, Bệnh nhân | **High** |
| **FR-02** | Ghi nhận khám lâm sàng | Nhập triệu chứng, chỉ số sinh tồn, chẩn đoán bệnh theo mã ICD-10/ICD-11. | Bác sĩ, Điều dưỡng | **High** |
| **FR-03** | Kê đơn thuốc điện tử | Kê đơn thuốc từ danh mục, tự động kiểm tra tương tác thuốc, liên thông lên Cổng Dược Quốc gia. | Bác sĩ | **High** |
| **FR-04** | Chỉ định dịch vụ Cận lâm sàng | Tạo chỉ định xét nghiệm, siêu âm, chụp chiếu phim DICOM gửi phòng chuyên môn. | Bác sĩ | **High** |
| **FR-05** | Quản lý & Ký số EMR | Lưu trữ hồ sơ bệnh án số hóa trọn đời của bệnh nhân, bác sĩ ký số CA phê duyệt. | Bác sĩ, Ban Giám Đốc | **High** |
| **FR-06** | Quản lý mẫu xét nghiệm (LIS) | Gán mã vạch định danh (Barcode) cho mẫu bệnh phẩm, cập nhật trạng thái lấy mẫu và phân tích. | Kỹ thuật viên, Điều dưỡng | **High** |
| **FR-07** | Đồng bộ kết quả xét nghiệm | Đọc kết quả tự động từ máy xét nghiệm qua giao thức ASTM/HL7 cập nhật thẳng vào EMR. | Hệ thống tự động | **High** |
| **FR-08** | PACS Viewer chuyên dụng | Cho phép truyền tải và hiển thị hình ảnh chuẩn DICOM chất lượng cao trên màn hình bác sĩ. | Bác sĩ CĐHA, Bác sĩ điều trị | **High** |
| **FR-09** | AI hỗ trợ chẩn đoán hình ảnh | Tự động phân tích, khoanh vùng bất thường trên ảnh X-Quang phổi/MRI hỗ trợ chẩn đoán. | Bác sĩ chẩn đoán hình ảnh | **Medium** |
| **FR-10** | Tra cứu thẻ BHYT trực tuyến | Kết nối API cổng giám định BHXH Việt Nam kiểm tra hiệu lực thẻ và điều kiện thông tuyến. | Nhân viên tiếp đón/Thu ngân | **High** |
| **FR-11** | Tính viện phí tự động | Tổng hợp mọi chi phí đợt khám, phân tách số tiền BHYT chi trả và tiền đồng chi trả của bệnh nhân. | Thu ngân, Hệ thống | **High** |
| **FR-12** | Thanh toán VietQR Dynamic | Sinh mã QR thanh toán động cho từng giao dịch viện phí, nhận thông báo thanh toán thành công qua Webhook. | Bệnh nhân, Thu ngân | **High** |
| **FR-13** | Kiểm soát lỗi xuất toán BHYT | Rule Engine tự động chạy đối khớp đơn thuốc, chỉ định với luật BHYT để cảnh báo nguy cơ xuất toán. | Thu ngân, Bác sĩ | **High** |
| **FR-14** | Cấp phát thuốc qua Barcode | Dược sĩ quét mã vạch hộp thuốc đối khớp đơn y lệnh trước khi giao để tránh cấp phát sai thuốc. | Dược sĩ lâm sàng | **High** |
| **FR-15** | Quản lý kho dược đa cấp | Theo dõi tồn kho thực tế thời gian thực tại Kho tổng, Kho lẻ nhà thuốc và Tủ trực khoa lâm sàng. | Thủ kho dược, Dược sĩ | **High** |
| **FR-16** | Cảnh báo hạn dùng & tồn kho | Tự động phát thông báo khi thuốc cận date (dưới 6 tháng) hoặc lượng tồn dưới ngưỡng tối thiểu. | Thủ kho dược, Admin | **Medium** |
| **FR-17** | Vật tư tiêu hao phòng mổ | Ghi nhận và tự động trừ kho vật tư tiêu hao (chỉ khâu, kim tiêm, găng tay) sử dụng trực tiếp trong ca phẫu thuật. | Điều dưỡng phòng mổ | **High** |
| **FR-18** | Đặt lịch khám trực tuyến | Bệnh nhân tự chọn chuyên khoa, bác sĩ, khung giờ khám và trả phí khám trước qua App/Portal. | Bệnh nhân | **High** |
| **FR-19** | Nhận kết quả cận lâm sàng số | Tra cứu lịch sử khám bệnh, xem đơn thuốc cũ và kết quả cận lâm sàng trực tuyến trên điện thoại. | Bệnh nhân | **High** |
| **FR-20** | Hệ thống nhắc lịch tự động | Tự động gửi thông báo nhắc lịch khám, nhắc giờ uống thuốc và thông báo khi có kết quả CLS. | Hệ thống tự động | **Medium** |
| **FR-21** | Tư vấn từ xa (Telehealth) | Thực hiện cuộc gọi video tư vấn y tế trực tuyến giữa bác sĩ và bệnh nhân sau điều trị hoặc tái khám. | Bệnh nhân, Bác sĩ | **Medium** |

---

## 6. Non-Functional Requirements (Yêu Cầu Phi Chức Năng)

Các tiêu chuẩn vận hành kỹ thuật được thiết lập cho Smart Hospital:

| Mã NFR | Nhóm Yêu Cầu | Tiêu Chí Đo Lường & Đặc Tả Kỹ Thuật | Priority |
| :--- | :--- | :--- | :--- : |
| **NFR-01** | **Performance** | - Thời gian phản hồi API cơ bản `< 200ms`. <br>- Tải phim chẩn đoán hình ảnh PACS về trình xem Viewer `< 3s`. | **High** |
| **NFR-02** | **Performance** | - Hỗ trợ ít nhất `2,000` người dùng nội bộ đồng thời không trễ.<br>- Đạt `10,000` bệnh nhân truy cập đặt lịch ngoài hệ thống tại cùng một thời điểm. | **High** |
| **NFR-03** | **Security** | - Truyền tải dữ liệu qua HTTPS chuẩn mã hóa `TLS 1.3`.<br>- Mã hóa dữ liệu bệnh án EMR lưu trong DB bằng thuật toán `AES-256`. | **High** |
| **NFR-04** | **Security** | - Xác thực bằng `OAuth2/OIDC JWT`. Phân quyền theo vai trò RBAC.<br>- Áp dụng xác thực hai yếu tố (2FA) cho Bác sĩ ký đơn và tài khoản Admin. | **High** |
| **NFR-05** | **Availability** | - Độ khả dụng hệ thống đạt `99.99%` (Uptime 24/7/365).<br>- Thời gian ngừng hoạt động ngoài kế hoạch tối đa 52.56 phút/năm. | **High** |
| **NFR-06** | **Availability** | - Dự phòng thảm họa (Disaster Recovery) với mô hình High Availability.<br>- Mục tiêu thời gian phục hồi: `RTO < 4 giờ`. Mục tiêu điểm phục hồi: `RPO < 15 phút`. | **High** |
| **NFR-07** | **Scalability** | - Các dịch vụ được đóng gói Docker/K8s, tự động mở rộng (Auto-scaling) chiều ngang khi CPU load vượt quá `70%`. | **Medium** |
| **NFR-08** | **Scalability** | - Dung lượng lưu trữ PACS mở rộng linh hoạt theo kiến trúc Object Storage, lưu trữ tối thiểu `10 năm` dữ liệu hình ảnh. | **High** |
| **NFR-09** | **Maintainability** | - Thiết kế hệ thống theo kiến trúc Microservices để dễ nâng cấp, vá lỗi (hot-fix) độc lập từng phân hệ mà không làm gián đoạn hệ thống. | **Medium** |
| **NFR-10** | **Logging** | - Lưu trữ log hệ thống tập trung qua ELK Stack/Grafana Loki. Cảnh báo tự động qua Slack/Telegram khi có log lỗi cấp độ `FATAL/ERROR` xảy ra liên tục. | **Medium** |
| **NFR-11** | **Backup** | - Tự động sao lưu dữ liệu DB hàng ngày lúc 01h00 sáng. Lưu giữ bản backup tại 2 vùng vật lý khác nhau trong thời hạn tối thiểu `5 năm`. | **High** |
| **NFR-12** | **Audit** | - Toàn bộ các thao tác chỉnh sửa EMR, đơn thuốc, thanh toán viện phí phải được ghi vết tự động (chứa User ID, Action, Timestamp, Old value, New value) vào log Audit Trail chỉ đọc (Read-only). | **High** |
| **NFR-13** | **Compliance** | - Tuân thủ tiêu chuẩn giao tiếp y tế `HL7 FHIR` và lưu hình ảnh chuẩn `DICOM`. Tuân thủ Nghị định 13/2023/NĐ-CP về Bảo vệ dữ liệu cá nhân. | **High** |

---

## 7. Use Case Analysis (Phân Tích Use Case)

### 7.1. Sơ Đồ Use Case Diagram (Mermaid)

```mermaid
useCaseDiagram
    actor Patient as "Bệnh Nhân"
    actor Doctor as "Bác Sĩ"
    actor Cashier as "Thu Ngân"
    actor Pharmacist as "Dược Sĩ"
    actor Admin as "Ban Giám Đốc"

    usecase UC01 as "UC-01: Đặt lịch khám trực tuyến"
    usecase UC02 as "UC-02: Đăng ký & Phân buồng tự động"
    usecase UC03 as "UC-03: Khám bệnh & Ghi nhận bệnh án"
    usecase UC04 as "UC-04: Kê đơn thuốc điện tử"
    usecase UC07 as "UC-07: Tính viện phí & Quyết toán BHYT"
    usecase UC08 as "UC-08: Cấp phát thuốc & Trừ kho"
    usecase UC10 as "UC-10: Xem báo cáo Dashboard BI"

    Patient --> UC01
    Patient --> UC02
    Patient --> UC07
    
    Cashier --> UC02
    Cashier --> UC07

    Doctor --> UC03
    Doctor --> UC04
    
    Pharmacist --> UC08
    Admin --> UC10
```

### 7.2. Đặc Tả Use Case Tiêu Biểu: UC-04 (Kê đơn thuốc điện tử)
*   **Actor Chính:** Bác sĩ
*   **Tiền điều kiện:** Bác sĩ đang thực hiện phiên khám bệnh lâm sàng cho bệnh nhân trên HIS.
*   **Luồng chính (Main Flow):**
    1.  Bác sĩ chọn tính năng "Kê đơn thuốc" trên màn hình HIS.
    2.  Bác sĩ tìm kiếm và chọn thuốc từ danh mục nhà thuốc bệnh viện.
    3.  Bác sĩ nhập số lượng, liều dùng và tần suất uống thuốc.
    4.  Hệ thống tự động kiểm tra tương tác thuốc và hiển thị kết quả cảnh báo an toàn.
    5.  Bác sĩ hoàn tất kê đơn và thực hiện ký số phê duyệt.
    6.  Hệ thống lưu đơn vào hồ sơ EMR và đẩy thông tin đơn thuốc lên Cổng Dược Quốc gia.
*   **Luồng thay thế (Alternative Flow):**
    *   *Trường hợp phát hiện tương tác thuốc nguy hiểm:* Hệ thống hiển thị cảnh báo đỏ. Bác sĩ xem chi tiết, chọn điều chỉnh loại thuốc khác hoặc nhập lý do y khoa bắt buộc để tiếp tục kê đơn thuốc đó.

---

## 8. Database Design (Thiết Kế Cơ Sở Dữ Liệu)

Hệ thống thiết kế theo cơ sở dữ liệu quan hệ kết hợp NoSQL để đạt hiệu năng tối ưu. Dưới đây là sơ đồ ERD của các thực thể cốt lõi:

### 8.1. Sơ Đồ Thực Thể Mối Quan Hệ ER Diagram (Mermaid)

```mermaid
erDiagram
    PATIENTS ||--o{ APPOINTMENTS : "places"
    DOCTORS ||--o{ APPOINTMENTS : "receives"
    DEPARTMENTS ||--o{ DOCTORS : "belongs_to"
    PATIENTS ||--o{ MEDICAL_RECORDS : "has"
    DOCTORS ||--o{ MEDICAL_RECORDS : "treats"
    MEDICAL_RECORDS ||--o{ PRESCRIPTIONS : "generates"
    PRESCRIPTIONS ||--o{ PRESCRIPTION_DETAILS : "contains"
    DRUGS ||--o{ PRESCRIPTION_DETAILS : "referenced_in"
    MEDICAL_RECORDS ||--o{ BILLS : "billed_under"

    PATIENTS {
        uuid patient_id PK
        varchar national_id
        varchar bhxh_code
        varchar full_name
        date dob
        varchar phone
    }
    DOCTORS {
        uuid doctor_id PK
        int dept_id FK
        varchar full_name
        varchar specialty
        text digital_sig_cert
    }
    DEPARTMENTS {
        int dept_id PK
        varchar dept_name
        varchar location
    }
    APPOINTMENTS {
        uuid appointment_id PK
        uuid patient_id FK
        uuid doctor_id FK
        datetime appointment_time
        varchar status
    }
    MEDICAL_RECORDS {
        uuid record_id PK
        uuid patient_id FK
        uuid doctor_id FK
        datetime visit_date
        text symptoms
        varchar icd_code
        text diagnosis
        text digital_signature
    }
    PRESCRIPTIONS {
        uuid prescription_id PK
        uuid record_id FK
        uuid doctor_id FK
        datetime created_time
        varchar national_prescription_id
    }
    DRUGS {
        int drug_id PK
        varchar drug_code
        varchar drug_name
        decimal unit_price
        int stock_qty
    }
    PRESCRIPTION_DETAILS {
        uuid prescription_id PK, FK
        int drug_id PK, FK
        int quantity
        varchar dosage
    }
    BILLS {
        uuid bill_id PK
        uuid record_id FK
        decimal total_amount
        decimal insurance_amount
        decimal patient_amount
        varchar status
    }
```

---

## 9. User Interface Description (Mô Tả Giao Diện Người Dùng)

Thiết kế giao diện người dùng của Smart Hospital tuân thủ triết lý tối giản (Minimalism), hỗ trợ chế độ tương phản cao cho người lớn tuổi và các phím tắt nhanh cho nhân viên nghiệp vụ:

1.  **Giao diện HIS Desktop (Dành cho Bác sĩ & Thu ngân):**
    *   *Bác sĩ:* Chia màn hình làm 3 phần logic: Bên trái là danh sách chờ khám; Ở giữa là Form nhập thông tin khám bệnh (triệu chứng, chẩn đoán ICD-10); Bên phải là bảng xem nhanh lịch sử EMR cũ và các nút ra chỉ định xét nghiệm/đơn thuốc nhanh bằng 1 click.
    *   *Thu ngân:* Tập trung tối đa vào tốc độ quét mã vạch và hiển thị số tiền chênh lệch rõ ràng. Màn hình phụ hướng về bệnh nhân hiển thị mã QR thanh toán động.
2.  **Giao diện Kiosk tự phục vụ (Self-Service Kiosk):**
    *   Màn hình cảm ứng 24 inch, nút bấm lớn, hướng dẫn bằng giọng nói.
    *   Luồng đăng ký khám tối giản: Quét CCCD/BHYT -> Chọn khoa khám -> Nhận thẻ khám bệnh in nhiệt chứa QR code buồng khám.
3.  **Giao diện Mobile App (Dành cho Bệnh nhân):**
    *   Trang chủ hiển thị thẻ y tế điện tử chứa QR Code định danh.
    *   Bảng theo dõi trạng thái lượt khám thời gian thực (Ví dụ: "Hiện tại số của bạn đang là 15, phòng khám đang phục vụ số 12").
    *   Trình xem tệp cận lâm sàng zoom chất lượng cao (hiển thị ảnh X-Quang, siêu âm).

---

## 10. System Architecture (Kiến Trúc Hệ Thống 3-Tier)

Kiến trúc phân tầng 3 lớp (3-Tier) đảm bảo hiệu năng và bảo mật hệ thống:

```mermaid
graph TB
    %% Presentation Layer
    subgraph Presentation_Tier [Presentation Layer - Clients]
        Kiosk[Kiosk App]
        Mobile[Patient Mobile App]
        Desktop[HIS Desktop Client]
    end

    %% Gateway Boundary
    Gateway[API Gateway Kong / HTTPS Security]

    %% Business Layer
    subgraph Business_Tier [Business Layer - Application Services]
        Auth[Auth Service OAuth2]
        HIS[HIS & EMR Service]
        Billing[Billing & BHYT Service]
        LIS[LIS & PACS Service]
        Broker[Kafka Message Broker]
    end

    %% Data Layer
    subgraph Data_Tier [Data Layer - Databases]
        PostgreSQL[(PostgreSQL - transactional)]
        MongoDB[(MongoDB - unstructured EMR)]
        Redis[(Redis Cache & Session)]
        S3[(Object Storage - DICOM Images)]
    end

    Presentation_Tier -->|HTTPS/WSS| Gateway
    Gateway --> Auth
    Gateway --> HIS
    Gateway --> Billing
    Gateway --> LIS

    HIS --> PostgreSQL
    HIS --> MongoDB
    HIS --> Redis
    Billing --> PostgreSQL
    LIS --> S3
    LIS --> MongoDB
    HIS -.->|Publish Event| Broker
```

---

## 11. Security Specification (Đặc Tả Bảo Mật)

Bảo mật là tiêu chí sống còn đối với dữ liệu y khoa của bệnh nhân:
*   **Kiểm soát truy cập mạng (Network Security):**
    *   Toàn bộ các máy trạm nghiệp vụ nội bộ bệnh viện (HIS, LIS, PACS client) chạy trong phân vùng mạng nội bộ riêng (Intranet VLAN) được bảo vệ bằng tường lửa Firewall thế hệ mới.
    *   Các kết nối từ Internet bên ngoài (App bệnh nhân, cổng thông tin) bắt buộc đi qua Reverse Proxy và được lọc bởi hệ thống WAF (Web Application Firewall) chống tấn công DDOS, SQL Injection.
*   **Mã hóa dữ liệu (Data Cryptography):**
    *   *Dữ liệu truyền tải:* 100% kết nối sử dụng HTTPS với chứng chỉ SSL/TLS 1.3 và cấu hình thuật toán Cipher Suite mạnh.
    *   *Dữ liệu tĩnh:* Dữ liệu y án EMR và thông tin căn cước của bệnh nhân trong DB được mã hóa bằng cơ chế TDE (Transparent Data Encryption) sử dụng thuật toán AES-256. Khóa mã hóa được quản lý tập trung bằng hệ thống KMS (Key Management Service).
*   **Xác thực nâng cao (Multi-factor Authentication):**
    *   Bác sĩ bắt buộc phải xác thực 2 lớp (Mật khẩu kết hợp OTP thiết bị di động/Smart Card) khi ký số đơn thuốc độc dược hoặc bệnh án xuất viện.

---

## 12. Assumptions (Giả Định)

*   **Giả định về phần cứng thiết bị:** Các thiết bị y tế (máy xét nghiệm, máy chụp X-quang, máy CT/MRI) trong bệnh viện hỗ trợ giao thức kết nối tiêu chuẩn quốc tế HL7, ASTM và DICOM. Nếu thiết bị cũ không hỗ trợ, bệnh viện chấp nhận trang bị thêm các thiết bị chuyển đổi tín hiệu Gateway chuyên dụng.
*   **Giả định về kết nối cổng quốc gia:** Cổng giám định BHYT Quốc gia và Cổng Dược Quốc gia luôn có sẵn kết nối Internet thông suốt với thời gian phản hồi API ổn định phục vụ tra cứu thông tuyến thời gian thực.
*   **Giả định về chữ ký số:** Toàn bộ bác sĩ điều trị lâm sàng được bệnh viện cấp chứng thư số ký số CA hợp lệ còn thời hạn để ký số bệnh án EMR.

---

## 13. Constraints (Ràng Buộc)

*   **Ràng buộc Pháp lý & Tuân thủ:**
    *   Hệ thống bắt buộc phải tuân thủ Luật Khám bệnh, chữa bệnh số 15/2023/QH15 và Thông tư 46/2018/TT-BYT của Bộ Y tế quy định về việc triển khai Bệnh án điện tử.
    *   Tuân thủ nghiêm ngặt Nghị định 13/2023/NĐ-CP về bảo vệ dữ liệu cá nhân, đảm bảo không rò rỉ thông tin lịch sử bệnh án của bệnh nhân.
*   **Ràng buộc Công nghệ:**
    *   Tốc độ đường truyền mạng nội bộ bệnh viện tối thiểu phải đạt `1 Gbps` tại các phòng khám để tải phim chụp PACS dung lượng lớn mượt mà.
    *   Hệ thống máy chủ lưu trữ PACS tối thiểu phải cấu hình RAID-6 hoặc lưu trữ phân tán để đảm bảo không mất dữ liệu ngay cả khi hỏng đồng thời 2 ổ cứng vật lý.

---

## 14. Future Enhancements (Định Hướng Phát Triển Tương Lai)

Nhằm mục tiêu phát triển Smart Hospital thành một bệnh viện số hóa thông minh vượt trội, chúng tôi đề xuất các định hướng công nghệ nâng cao trong giai đoạn tiếp theo:
1.  **AI Virtual Medical Assistant (Trợ lý ảo Y tế AI):**
    *   Tích hợp mô hình ngôn ngữ lớn (LLM) chuyên ngành y khoa để tự động tổng hợp tóm tắt lịch sử bệnh án EMR khổng lồ của bệnh nhân, hỗ trợ bác sĩ nhận định bệnh nhanh trong 30 giây khi bệnh nhân mới vào phòng khám.
2.  **IoT Wearable Integration (Tích hợp thiết bị đeo thông minh):**
    *   Kết nối hệ thống HIS với các thiết bị đeo IoT đo nhịp tim, nồng độ oxy (SpO2) của bệnh nhân điều trị nội trú hoặc bệnh nhân theo dõi từ xa tại nhà để tự động phát cảnh báo cấp cứu về trung tâm trực của điều dưỡng khi chỉ số vượt ngưỡng nguy hiểm.
3.  **Hệ thống Phân tích dự báo tài chính và dịch tễ (Predictive Analytics):**
    *   Sử dụng Machine Learning để phân tích xu hướng dịch bệnh theo mùa từ dữ liệu khám ngoại trú lịch sử, giúp bệnh viện dự báo trước nhu cầu nhập kho dược phẩm và phân bổ nhân sự bác sĩ trực tối ưu trước khi dịch bùng phát.

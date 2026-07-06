# Thiết Kế Cơ Sở Dữ Liệu (Database Schema & ERD) - Smart Hospital

Tài liệu này đặc tả chi tiết kiến trúc cơ sở dữ liệu quan hệ (RDBMS) phục vụ vận hành cốt lõi của Smart Hospital được thiết kế bởi **Database Architect**.

---

## 1. Danh Sách Các Thực Thể (Entities) & Thuộc Tính (Attributes)

Dưới đây là thiết kế cấu trúc cho 11 bảng dữ liệu cốt lõi phục vụ luồng khám chữa bệnh và thanh toán viện phí:

### 1.1. Patients (Thông tin bệnh nhân)
*   **Mô tả:** Lưu trữ thông tin cá nhân và định danh của bệnh nhân.
*   **Primary Key (PK):** `patient_id` (UUID / INT AUTO_INCREMENT)
*   **Attributes:**
    *   `patient_id` (PK)
    *   `national_id` (VARCHAR - CCCD định danh gắn chip)
    *   `bhxh_code` (VARCHAR - Mã số thẻ bảo hiểm y tế)
    *   `full_name` (VARCHAR - Họ tên đầy đủ)
    *   `gender` (VARCHAR - Giới tính: Nam, Nữ, Khác)
    *   `dob` (DATE - Ngày sinh)
    *   `phone` (VARCHAR - Số điện thoại)
    *   `email` (VARCHAR - Địa chỉ thư điện tử)
    *   `address` (TEXT - Địa chỉ thường trú)
    *   `created_at` (TIMESTAMP)

### 1.2. Departments (Khoa/Phòng của bệnh viện)
*   **Mô tả:** Quản lý các khoa phòng chuyên môn của bệnh viện.
*   **Primary Key (PK):** `dept_id` (INT)
*   **Attributes:**
    *   `dept_id` (PK)
    *   `dept_name` (VARCHAR - Tên khoa: Nội, Ngoại, Sản, Nhi, Xét nghiệm,...)
    *   `location` (VARCHAR - Vị trí: Tầng, tòa nhà)
    *   `status` (VARCHAR - Trạng thái hoạt động)

### 1.3. Doctors (Danh mục Bác sĩ & Nhân viên y tế)
*   **Mô tả:** Lưu trữ thông tin chuyên môn của bác sĩ.
*   **Primary Key (PK):** `doctor_id` (UUID / INT)
*   **Foreign Key (FK):** `dept_id` (Liên kết với bảng `departments`)
*   **Attributes:**
    *   `doctor_id` (PK)
    *   `dept_id` (FK)
    *   `full_name` (VARCHAR - Họ tên bác sĩ)
    *   `specialty` (VARCHAR - Chuyên khoa chính)
    *   `title` (VARCHAR - Học hàm, học vị: ThS, TS, BS.CKI,...)
    *   `digital_sig_cert` (TEXT - Chứng chỉ chữ ký số CA)
    *   `status` (VARCHAR - Trạng thái)

### 1.4. Appointments (Lịch hẹn khám bệnh)
*   **Mô tả:** Quản lý lịch hẹn khám ngoại trú do bệnh nhân đặt trước qua App.
*   **Primary Key (PK):** `appointment_id` (UUID / INT)
*   **Foreign Keys (FK):** 
    *   `patient_id` (Liên kết bảng `patients`)
    *   `doctor_id` (Liên kết bảng `doctors`)
*   **Attributes:**
    *   `appointment_id` (PK)
    *   `patient_id` (FK)
    *   `doctor_id` (FK)
    *   `appointment_time` (DATETIME - Thời gian hẹn khám)
    *   `status` (VARCHAR - Trạng thái: Chờ khám, Đã khám, Đã hủy)
    *   `qr_code` (VARCHAR - Mã QR định danh lịch hẹn)

### 1.5. Medical_Records (Hồ sơ y án / Bệnh án điện tử EMR)
*   **Mô tả:** Hồ sơ chi tiết mỗi đợt bệnh nhân tới khám chữa bệnh thực tế.
*   **Primary Key (PK):** `record_id` (UUID)
*   **Foreign Keys (FK):**
    *   `patient_id` (Liên kết bảng `patients`)
    *   `doctor_id` (Liên kết bảng `doctors` - Bác sĩ điều trị chính)
    *   `appointment_id` (Liên kết bảng `appointments` - Có thể NULL nếu đi khám trực tiếp)
*   **Attributes:**
    *   `record_id` (PK)
    *   `patient_id` (FK)
    *   `doctor_id` (FK)
    *   `appointment_id` (FK, Nullable)
    *   `visit_date` (DATETIME - Ngày giờ vào khám)
    *   `symptoms` (TEXT - Triệu chứng lâm sàng)
    *   `vitals_bp` (VARCHAR - Huyết áp)
    *   `vitals_pulse` (INT - Nhịp tim)
    *   `vitals_temp` (DECIMAL - Nhiệt độ cơ thể)
    *   `icd_code` (VARCHAR - Mã chẩn đoán bệnh chuẩn ICD-10)
    *   `diagnosis` (TEXT - Kết luận chẩn đoán bằng chữ)
    *   `digital_signature` (TEXT - Mã ký số phê duyệt bệnh án)
    *   `status` (VARCHAR - Trạng thái: Đang khám, Chờ cận lâm sàng, Hoàn tất)

### 1.6. Lab_Orders (Chỉ định cận lâm sàng)
*   **Mô tả:** Chỉ định xét nghiệm hoặc chẩn đoán hình ảnh do bác sĩ yêu cầu.
*   **Primary Key (PK):** `lab_order_id` (UUID)
*   **Foreign Keys (FK):**
    *   `record_id` (Liên kết bảng `medical_records`)
    *   `ordered_by` (Bác sĩ chỉ định, liên kết bảng `doctors`)
*   **Attributes:**
    *   `lab_order_id` (PK)
    *   `record_id` (FK)
    *   `ordered_by` (FK)
    *   `order_type` (VARCHAR - Loại chỉ định: XET_NGHIEM, X_QUANG, MRI, SIÊU_ÂM)
    *   `order_time` (DATETIME - Thời điểm chỉ định)
    *   `payment_status` (VARCHAR - Trạng thái thanh toán: Chưa thanh toán, Đã thanh toán)
    *   `status` (VARCHAR - Trạng thái thực hiện: Chờ lấy mẫu, Đang xử lý, Hoàn tất)

### 1.7. Lab_Results (Kết quả cận lâm sàng)
*   **Mô tả:** Lưu trữ kết quả cận lâm sàng số (từ LIS/PACS).
*   **Primary Key (PK):** `result_id` (UUID)
*   **Foreign Key (FK):** `lab_order_id` (Liên kết bảng `lab_orders` dạng 1-1)
*   **Attributes:**
    *   `result_id` (PK)
    *   `lab_order_id` (FK)
    *   `result_data` (JSON - Kết quả số định dạng chi tiết xét nghiệm)
    *   `image_url` (VARCHAR - Đường dẫn lưu trữ ảnh gốc DICOM trên PACS)
    *   `doctor_conclusion` (TEXT - Kết luận của bác sĩ chuyên khoa CĐHA)
    *   `completed_time` (DATETIME - Thời gian hoàn tất cận lâm sàng)

### 1.8. Prescriptions (Đơn thuốc điện tử)
*   **Mô tả:** Đơn thuốc do bác sĩ kê trong phiên khám.
*   **Primary Key (PK):** `prescription_id` (UUID)
*   **Foreign Keys (FK):**
    *   `record_id` (Liên kết bảng `medical_records`)
    *   `doctor_id` (Liên kết bảng `doctors` - Bác sĩ kê đơn)
*   **Attributes:**
    *   `prescription_id` (PK)
    *   `record_id` (FK)
    *   `doctor_id` (FK)
    *   `created_time` (DATETIME)
    *   `national_prescription_id` (VARCHAR - Mã đơn thuốc liên thông Cổng dược)
    *   `advice` (TEXT - Lời dặn của bác sĩ)

### 1.9. Drugs (Danh mục Dược phẩm / Vật tư y tế)
*   **Mô tả:** Danh mục thuốc của nhà thuốc bệnh viện.
*   **Primary Key (PK):** `drug_id` (INT)
*   **Attributes:**
    *   `drug_id` (PK)
    *   `drug_code` (VARCHAR - Mã thuốc chuẩn hóa)
    *   `drug_name` (VARCHAR - Tên thương mại/biệt dược)
    *   `active_ingredient` (VARCHAR - Hoạt chất chính)
    *   `unit` (VARCHAR - Đơn vị tính: Viên, Chai, Ống,...)
    *   `stock_qty` (INT - Số lượng tồn kho thực tế)
    *   `unit_price` (DECIMAL - Đơn giá bán lẻ)
    *   `bhyt_price` (DECIMAL - Đơn giá được bảo hiểm chi trả)

### 1.10. Prescription_Details (Chi tiết đơn thuốc)
*   **Mô tả:** Liên kết trung gian mô tả chi tiết các loại thuốc trong đơn.
*   **Primary Key (PK):** `prescription_id` và `drug_id` (Composite Key)
*   **Foreign Keys (FK):**
    *   `prescription_id` (Liên kết bảng `prescriptions`)
    *   `drug_id` (Liên kết bảng `drugs`)
*   **Attributes:**
    *   `prescription_id` (PK, FK)
    *   `drug_id` (PK, FK)
    *   `quantity` (INT - Số lượng cấp phát)
    *   `dosage` (VARCHAR - Liều dùng chi tiết: 2 viên/ngày)
    *   `frequency` (VARCHAR - Tần suất uống: Sáng 1, Tối 1)

### 1.11. Bills (Hóa đơn tài chính / Viện phí)
*   **Mô tả:** Bản ghi tài chính quản lý việc thu viện phí và đối chiếu BHYT.
*   **Primary Key (PK):** `bill_id` (UUID)
*   **Foreign Key (FK):** `record_id` (Liên kết bảng `medical_records`)
*   **Attributes:**
    *   `bill_id` (PK)
    *   `record_id` (FK)
    *   `total_amount` (DECIMAL - Tổng chi phí thực tế phát sinh)
    *   `insurance_amount` (DECIMAL - Số tiền được BHYT chi trả)
    *   `patient_amount` (DECIMAL - Số tiền thực tế bệnh nhân đồng chi trả)
    *   `payment_method` (VARCHAR - Tiền mặt, Thẻ, QR Chuyển khoản)
    *   `invoice_no` (VARCHAR - Số hóa đơn điện tử e-Invoice)
    *   `status` (VARCHAR - Trạng thái: Chưa thanh toán, Đã thanh toán)
    *   `payment_time` (DATETIME)

---

## 2. Thiết Kế Các Mối Quan Hệ (Relationships & Cardinality)

| Bảng Gốc (Source Entity) | Bảng Liên Kết (Target Entity) | Kiểu Mối Quan Hệ | Ý Nghĩa Nghiệp Vụ & Cardinality |
| :--- | :--- | :---: | :--- |
| **Patients** | **Appointments** | `1 : N` | Một bệnh nhân có thể đặt nhiều lịch hẹn khám bệnh qua app. Mỗi lịch hẹn chỉ thuộc về duy nhất một bệnh nhân. |
| **Doctors** | **Appointments** | `1 : N` | Một bác sĩ có thể nhận nhiều lịch hẹn khám. Mỗi lịch hẹn chỉ được phân bổ cho một bác sĩ cụ thể. |
| **Departments** | **Doctors** | `1 : N` | Một khoa chuyên môn có nhiều bác sĩ trực thuộc. Mỗi bác sĩ chỉ thuộc về một khoa duy nhất. |
| **Patients** | **Medical_Records** | `1 : N` | Một bệnh nhân có thể có nhiều lượt khám bệnh trong đời. Một hồ sơ lượt khám chỉ thuộc về một bệnh nhân duy nhất. |
| **Doctors** | **Medical_Records** | `1 : N` | Một bác sĩ có thể điều trị cho nhiều lượt bệnh nhân khám bệnh khác nhau. |
| **Appointments** | **Medical_Records** | `1 : 0..1` | Một lịch hẹn khám có thể chuyển đổi thành 1 lượt khám thực tế y án (hoặc 0 nếu bệnh nhân không đến khám). |
| **Medical_Records** | **Lab_Orders** | `1 : N` | Một lượt khám có thể bao gồm nhiều chỉ định xét nghiệm hoặc chụp chiếu cận lâm sàng khác nhau. |
| **Lab_Orders** | **Lab_Results** | `1 : 1` | Một phiếu chỉ định cận lâm sàng tương ứng với duy nhất một phiếu kết quả cận lâm sàng chi tiết trả về. |
| **Medical_Records** | **Prescriptions** | `1 : N` | Một lượt khám có thể sinh ra một hoặc nhiều đơn thuốc (ví dụ đơn thuốc BHYT riêng và đơn tự mua riêng). |
| **Prescriptions** | **Prescription_Details** | `1 : N` | Một đơn thuốc có thể kê nhiều loại dược phẩm khác nhau. |
| **Drugs** | **Prescription_Details** | `1 : N` | Một loại thuốc trong danh mục có thể xuất hiện trong chi tiết của nhiều đơn thuốc khác nhau. |
| **Medical_Records** | **Bills** | `1 : N` | Một lượt khám có thể có nhiều đợt thanh toán viện phí (tạm ứng, thanh toán cận lâm sàng phát sinh, thanh toán thuốc cuối kỳ). |

---

## 3. Thực Thể Mối Quan Hệ ER Diagram (Mermaid)

Dưới đây là sơ đồ quan hệ thực thể (ERD) hiển thị cấu trúc khóa ngoại và các mối quan hệ logic giữa các bảng:

```mermaid
erDiagram
    PATIENTS ||--o{ APPOINTMENTS : "places"
    DOCTORS ||--o{ APPOINTMENTS : "receives"
    DEPARTMENTS ||--o{ DOCTORS : "belongs_to"
    PATIENTS ||--o{ MEDICAL_RECORDS : "has"
    DOCTORS ||--o{ MEDICAL_RECORDS : "treats"
    APPOINTMENTS |o--o| MEDICAL_RECORDS : "transitions_to"
    MEDICAL_RECORDS ||--o{ LAB_ORDERS : "directs"
    LAB_ORDERS ||--|| LAB_RESULTS : "has_result"
    MEDICAL_RECORDS ||--o{ PRESCRIPTIONS : "generates"
    PRESCRIPTIONS ||--o{ PRESCRIPTION_DETAILS : "contains"
    DRUGS ||--o{ PRESCRIPTION_DETAILS : "referenced_in"
    MEDICAL_RECORDS ||--o{ BILLS : "billed_under"

    PATIENTS {
        uuid patient_id PK
        varchar national_id "CCCD"
        varchar bhxh_code "Mã BHYT"
        varchar full_name
        varchar gender
        date dob
        varchar phone
        varchar email
        text address
        timestamp created_at
    }

    DEPARTMENTS {
        int dept_id PK
        varchar dept_name
        varchar location
        varchar status
    }

    DOCTORS {
        uuid doctor_id PK
        int dept_id FK
        varchar full_name
        varchar specialty
        varchar title
        text digital_sig_cert
        varchar status
    }

    APPOINTMENTS {
        uuid appointment_id PK
        uuid patient_id FK
        uuid doctor_id FK
        datetime appointment_time
        varchar status
        varchar qr_code
    }

    MEDICAL_RECORDS {
        uuid record_id PK
        uuid patient_id FK
        uuid doctor_id FK
        uuid appointment_id FK "Nullable"
        datetime visit_date
        text symptoms
        varchar vitals_bp
        int vitals_pulse
        decimal vitals_temp
        varchar icd_code
        text diagnosis
        text digital_signature
        varchar status
    }

    LAB_ORDERS {
        uuid lab_order_id PK
        uuid record_id FK
        uuid ordered_by FK
        varchar order_type
        datetime order_time
        varchar payment_status
        varchar status
    }

    LAB_RESULTS {
        uuid result_id PK
        uuid lab_order_id FK "1-to-1"
        json result_data
        varchar image_url "PACS DICOM Link"
        text doctor_conclusion
        datetime completed_time
    }

    PRESCRIPTIONS {
        uuid prescription_id PK
        uuid record_id FK
        uuid doctor_id FK
        datetime created_time
        varchar national_prescription_id
        text advice
    }

    DRUGS {
        int drug_id PK
        varchar drug_code
        varchar drug_name
        varchar active_ingredient
        varchar unit
        int stock_qty
        decimal unit_price
        decimal bhyt_price
    }

    PRESCRIPTION_DETAILS {
        uuid prescription_id PK, FK
        int drug_id PK, FK
        int quantity
        varchar dosage
        varchar frequency
    }

    BILLS {
        uuid bill_id PK
        uuid record_id FK
        decimal total_amount
        decimal insurance_amount
        decimal patient_amount
        varchar payment_method
        varchar invoice_no
        varchar status
        datetime payment_time
    }
```
*(Lưu ý: Sơ đồ ERD sử dụng đúng chuẩn Crow Foot Notation để biểu diễn chính xác Cardinality của cơ sở dữ liệu quan hệ).*

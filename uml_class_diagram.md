# Thiết Kế Mô Hình Đối Tượng - UML Class Diagram (Smart Hospital)

Tài liệu này đặc tả chi tiết thiết kế hướng đối tượng (Object-Oriented Design) cho hệ thống Smart Hospital dưới dạng **UML Class Diagram** bằng Mermaid, định nghĩa các thuộc tính (fields), phương thức (methods) và mối quan hệ giữa các lớp (Classes).

---

## 1. Sơ Đồ UML Class Diagram (Mermaid)

Dưới đây là sơ đồ lớp UML mô tả mối quan hệ cấu trúc giữa 10 lớp chính của hệ thống:

```mermaid
classDiagram
    %% Mối quan hệ giữa các lớp
    Department "1" *-- "many" Room : contains
    Department "1" o-- "many" Doctor : employs
    Patient "1" --> "many" Appointment : schedules
    Doctor "1" --> "many" Appointment : attends
    Patient "1" --> "many" MedicalRecord : has
    Doctor "1" --> "many" MedicalRecord : diagnoses
    Appointment "0..1" --> "0..1" MedicalRecord : initiates
    MedicalRecord "1" *-- "many" Prescription : prescribes
    Prescription "1" o-- "many" Medicine : includes
    MedicalRecord "1" *-- "many" Invoice : billed_under
    Invoice "1" *-- "many" Payment : settled_by
    Room "1" --> "many" Appointment : allocated_for

    %% Định nghĩa chi tiết các Class
    class Patient {
        +UUID patientId
        +String nationalId
        +String bhxhCode
        +String fullName
        +String gender
        +Date dob
        +String phone
        +String email
        +String address
        +registerAppointment()
        +getMedicalHistory() List~MedicalRecord~
        +payInvoice(invoice: Invoice)
    }

    class Doctor {
        +UUID doctorId
        +String fullName
        +String specialty
        +String title
        +String digitalSignatureCert
        +examine(patient: Patient)
        +diagnose(record: MedicalRecord)
        +prescribe(prescription: Prescription)
        +requestLabTest(testType: String)
    }

    class Department {
        +int deptId
        +String deptName
        +String location
        +getDoctors() List~Doctor~
        +getAvailableRooms() List~Room~
    }

    class Room {
        +int roomId
        +String roomNumber
        +String roomType
        +int capacity
        +int occupied
        +isAvailable() boolean
        +assignPatient()
        +releaseRoom()
    }

    class Appointment {
        +UUID appointmentId
        +DateTime appointmentTime
        +String status
        +String qrCode
        +cancel()
        +reschedule(newTime: DateTime)
    }

    class MedicalRecord {
        +UUID recordId
        +DateTime visitDate
        +String symptoms
        +String vitalsBp
        +int vitalsPulse
        +double vitalsTemp
        +String icdCode
        +String diagnosis
        +String digitalSignature
        +String status
        +addPrescription(prescription: Prescription)
        +signRecord(doctor: Doctor)
    }

    class Medicine {
        +int medicineId
        +String medicineCode
        +String name
        +String activeIngredient
        +String unit
        +int stockQty
        +double unitPrice
        +double bhytPrice
        +updateStock(qty: int)
        +isAvailable() boolean
    }

    class Prescription {
        +UUID prescriptionId
        +DateTime createdTime
        +String nationalPrescriptionId
        +String advice
        +addMedicine(medicine: Medicine, quantity: int, dosage: String)
        +validateContraindications() List~String~
    }

    class Invoice {
        +UUID invoiceId
        +double totalAmount
        +double insuranceAmount
        +double patientAmount
        +String status
        +String invoiceNo
        +calculateTotal()
        +applyInsuranceDiscount()
        +markAsPaid()
    }

    class Payment {
        +UUID paymentId
        +String paymentMethod
        +double amount
        +DateTime transactionTime
        +String transactionStatus
        +processTransaction() boolean
        +refund() boolean
    }
```

---

## 2. Diễn Giải Các Mối Quan Hệ Giữa Các Lớp (Class Relationships)

*   **Composition (Quan hệ sở hữu toàn phần - Ký hiệu `*--`):**
    *   `Department` có chứa `Room`: Một phòng khám/phòng bệnh bắt buộc phải trực thuộc một khoa cụ thể. Nếu một khoa bị xóa khỏi hệ thống, các phòng của khoa đó cũng bị xóa theo.
    *   `MedicalRecord` có chứa `Prescription` và `Invoice`: Đơn thuốc và Hóa đơn phát sinh là một phần không thể tách rời của đợt điều trị (y án). Chúng không tồn tại độc lập bên ngoài đợt khám bệnh.
    *   `Invoice` có chứa `Payment`: Các đợt thanh toán (đặt cọc, đóng thêm, hoàn trả) cấu thành nên lịch sử thanh toán của hóa đơn đó.
*   **Aggregation (Quan hệ thu nạp / sở hữu bán phần - Ký hiệu `o--`):**
    *   `Department` và `Doctor`: Khoa tuyển dụng bác sĩ. Tuy nhiên, nếu khoa giải thể, các bác sĩ vẫn tồn tại trong hệ thống nhân sự chung để điều chuyển sang khoa khác.
    *   `Prescription` và `Medicine`: Đơn thuốc bao gồm nhiều loại thuốc. Tuy nhiên, thuốc tồn tại độc lập trong danh mục kho dược của bệnh viện, không biến mất khi đơn thuốc bị hủy.
*   **Association (Quan hệ liên kết - Ký hiệu `-->`):**
    *   `Patient` liên kết với `Appointment` & `MedicalRecord`: Thể hiện mối quan hệ nghiệp vụ đặt lịch và lịch sử y khoa của khách hàng.
    *   `Doctor` liên kết với `Appointment` & `MedicalRecord`: Thể hiện vai trò bác sĩ khám chữa bệnh cho lượt bệnh nhân.
    *   `Room` liên kết với `Appointment`: Phòng khám được chỉ định làm địa điểm cho lịch hẹn khám.

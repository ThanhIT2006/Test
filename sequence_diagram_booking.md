# Sơ Đồ Tuần Tự (Sequence Diagram) - Chức Năng Đặt Lịch Khám

Tài liệu này đặc tả luồng tương tác theo thời gian giữa các tác nhân và hệ thống cho chức năng **Đặt lịch khám bệnh** tại quầy tiếp đón của Smart Hospital thông qua **Sequence Diagram** sử dụng ngôn ngữ Mermaid.

---

## 1. Sơ Đồ Sequence Diagram (Mermaid)

Dưới đây là sơ đồ tuần tự mô tả các thông điệp trao đổi giữa **Patient** (Bệnh nhân), **Receptionist** (Nhân viên tiếp đón), **Doctor** (Bác sĩ), **Hospital System** (Hệ thống phần mềm HIS) và **Database** (Cơ sở dữ liệu):

```mermaid
sequenceDiagram
    autonumber
    actor P as Patient (Bệnh nhân)
    actor R as Receptionist (Tiếp đón)
    actor D as Doctor (Bác sĩ)
    participant Sys as Hospital System (Hệ thống)
    participant DB as Database (Cơ sở dữ liệu)

    P->>R: Yêu cầu đặt lịch khám (Chọn khoa/Bác sĩ/Giờ)
    activate R
    R->>Sys: Tìm kiếm lịch trống của Bác sĩ (doctor_id, date)
    activate Sys
    Sys->>DB: Query lịch làm việc & Lịch đã hẹn (SQL Select)
    activate DB
    DB-->>Sys: Trả về danh sách khung giờ trống (Available Slots)
    deactivate DB
    Sys-->>R: Hiển thị danh sách khung giờ còn trống trên màn hình
    deactivate Sys
    
    R->>P: Tư vấn & Xác nhận khung giờ mong muốn
    P-->>R: Chọn khung giờ cụ thể và cung cấp thông tin cá nhân (CCCD/BHYT)

    R->>Sys: Nhập thông tin & Gửi yêu cầu đặt lịch (Create Appointment Request)
    activate Sys
    
    Sys->>Sys: Kiểm tra trùng lặp lịch khám của Bệnh nhân (Validation)
    
    Sys->>DB: Lưu thông tin lịch hẹn mới (SQL Insert `appointments`)
    activate DB
    DB-->>Sys: Xác nhận lưu trữ thành công (Appointment ID & Record Created)
    deactivate DB

    Sys->>Sys: Tạo mã QR định danh cuộc hẹn (Generate QR Code)
    
    Sys-->>R: Trả về trạng thái "Đặt lịch thành công" kèm mã QR
    
    Par Đồng bộ thông báo thời gian thực
        Sys-->>P: Gửi SMS/App Notification xác nhận cuộc hẹn kèm mã QR
    and Đồng bộ lịch làm việc của Bác sĩ
        Sys-->>D: Cập nhật danh sách bệnh nhân hẹn khám trên màn hình Bác sĩ
    end
    deactivate Sys

    R-->>P: Bàn giao phiếu hẹn/hướng dẫn bệnh nhân tới phòng khám
    deactivate R
```

---

## 2. Giải Thích Luồng Trao Đổi Thông Điệp (Step-by-Step Message Flow)

1.  **Thông điệp 1:** Bệnh nhân (`Patient`) đến quầy tiếp đón đưa ra yêu cầu khám bệnh, chỉ rõ nhu cầu khám chuyên khoa nào, muốn khám đích danh bác sĩ nào và vào khung giờ nào.
2.  **Thông điệp 2-3:** Nhân viên tiếp đón (`Receptionist`) nhập thông tin tra cứu lịch làm việc của bác sĩ lên phần mềm. Hệ thống gửi truy vấn (Query) xuống Cơ sở dữ liệu (`Database`) để lọc các khung giờ bác sĩ còn trống trong ngày yêu cầu.
3.  **Thông điệp 4-5:** Cơ sở dữ liệu (`Database`) trả về các bản ghi trống, hệ thống xử lý hiển thị trực quan các ô giờ có thể đặt lên giao diện cho nhân viên tiếp đón xem.
4.  **Thông điệp 6-7:** Nhân viên tiếp đón và bệnh nhân thống nhất chọn một khung giờ khả dụng. Nhân viên tiếp đón thực hiện quét CCCD/thẻ BHYT để lấy thông tin cá nhân của bệnh nhân điền vào biểu mẫu đặt lịch.
5.  **Thông điệp 8-9:** Nhân viên tiếp đón gửi lệnh tạo lịch hẹn (`Create Appointment`). Hệ thống tự động thực hiện nghiệp vụ kiểm tra chéo (Validation) nhằm đảm bảo bệnh nhân này không bị trùng lịch khám ở một chuyên khoa khác trong cùng khung giờ.
6.  **Thông điệp 10-11:** Sau khi xác thực thông tin hợp lệ, hệ thống thực hiện câu lệnh ghi nhận (SQL Insert) thông tin lịch hẹn vào bảng `appointments` của Cơ sở dữ liệu, nhận về tín hiệu phản hồi thành công từ DB.
7.  **Thông điệp 12-13:** Hệ thống tự động biên dịch thông tin lịch hẹn thành một chuỗi mã hóa và sinh mã QR định danh. Trạng thái đặt lịch thành công được phản hồi trên màn hình của nhân viên tiếp đón.
8.  **Xử lý song song (Parallel Action 14 & 15):** Hệ thống thực hiện đồng thời hai nhiệm vụ phụ trợ qua cơ chế bất đồng bộ (Asynchronous execution):
    *   **Gửi tin nhắn cho bệnh nhân:** Đẩy thông báo xác nhận (qua App hoặc tin nhắn SMS) kèm theo mã QR để bệnh nhân tự check-in tại các cửa phòng khám hoặc Kiosk.
    *   **Cập nhật lịch cho Bác sĩ:** Đẩy thông tin bệnh nhân vừa hẹn lịch vào danh sách hàng đợi (Queue) hiển thị trên màn hình làm việc của Bác sĩ (`Doctor`), giúp bác sĩ chủ động nắm được số lượng bệnh nhân đặt lịch hẹn trong ca trực của mình.
9.  **Thông điệp 16:** Nhân viên tiếp đón hướng dẫn bệnh nhân di chuyển đến khu vực phòng khám chuyên khoa để chờ gọi số khám.

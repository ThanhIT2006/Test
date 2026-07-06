# Đặc Tả Use Case (Use Case Specifications) - Hệ Thống Smart Hospital

Tài liệu này bao gồm danh sách Use Case tổng thể, đặc tả chi tiết các Use Case cốt lõi và sơ đồ Use Case Diagram vẽ bằng Mermaid thể hiện mối quan hệ giữa các Actor và Hệ thống Smart Hospital.

---

## 1. Danh Sách Use Case Tổng Thể

| Mã UC | Tên Use Case | Module Liên Quan | Actor Chính | Actor Phụ | Mức Độ Quan Trọng |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **UC-01** | Đặt lịch khám trực tuyến | Module 5: Patient Portal | Bệnh nhân | Hệ thống thanh toán | Cao (High) |
| **UC-02** | Tiếp nhận bệnh nhân & Phân buồng tự động | Module 1: HIS & EMR | Nhân viên tiếp đón | Bệnh nhân (Kiosk) | Cao (High) |
| **UC-03** | Khám bệnh & Ghi nhận bệnh án | Module 1: HIS & EMR | Bác sĩ | Điều dưỡng | Cao (High) |
| **UC-04** | Kê đơn thuốc điện tử | Module 1: HIS & EMR | Bác sĩ | Cổng Dược Quốc gia | Cao (High) |
| **UC-05** | Quản lý kết quả Xét nghiệm (LIS) | Module 2: LIS & PACS | Kỹ thuật viên | Máy xét nghiệm | Cao (High) |
| **UC-06** | Xem phim chẩn đoán hình ảnh (PACS) | Module 2: LIS & PACS | Bác sĩ điều trị | Bác sĩ CĐHA | Cao (High) |
| **UC-07** | Tính viện phí & Quyết toán BHYT | Module 3: Billing & BHYT | Nhân viên thu ngân | Bệnh nhân, BHXH | Cao (High) |
| **UC-08** | Cấp phát thuốc & Trừ kho dược | Module 4: Pharmacy | Dược sĩ lâm sàng | Bệnh nhân | Cao (High) |
| **UC-09** | Tư vấn sức khỏe từ xa (Telehealth) | Module 5: Patient Portal | Bệnh nhân | Bác sĩ | Trung bình (Medium) |
| **UC-10** | Xem báo cáo Dashboard BI | Module Dashboard BI | Ban Giám Đốc | Hệ thống BI | Trung bình (Medium) |

---

## 2. Đặc Tả Chi Tiết Các Use Case Cốt Lõi

### UC-01: Đặt Lịch Khám Trực Tuyến

*   **Tên Use Case:** Đặt lịch khám trực tuyến
*   **Mã Use Case:** UC-01
*   **Actor Chính:** Bệnh nhân
*   **Actor Phụ:** Hệ thống cổng thanh toán ngân hàng
*   **Tiền điều kiện (Preconditions):**
    *   Bệnh nhân đã tải ứng dụng Mobile App hoặc truy cập Web Portal của bệnh viện.
    *   Bệnh nhân đã đăng nhập tài khoản định danh thành công.
*   **Hậu điều kiện (Postconditions):**
    *   Phiếu khám bệnh điện tử được khởi tạo kèm mã QR định danh và số thứ tự khám.
    *   Lịch khám được đồng bộ vào danh sách chờ của bác sĩ và phòng khám tương ứng.
*   **Luồng chính (Main Flow):**
    1.  Bệnh nhân chọn chức năng "Đặt lịch khám" trên ứng dụng.
    2.  Hệ thống hiển thị danh sách các chuyên khoa và bác sĩ đang có lịch làm việc.
    3.  Bệnh nhân lựa chọn chuyên khoa, bác sĩ và khung giờ khám mong muốn còn trống.
    4.  Hệ thống hiển thị thông tin tóm tắt lịch khám và số tiền khám cần thanh toán.
    5.  Bệnh nhân xác nhận đặt lịch và lựa chọn phương thức thanh toán (Thẻ ngân hàng, Ví điện tử hoặc VietQR).
    6.  Hệ thống kết nối cổng thanh toán, hiển thị giao diện để bệnh nhân thực hiện giao dịch.
    7.  Bệnh nhân thực hiện thanh toán thành công.
    8.  Hệ thống xác nhận giao dịch, sinh mã QR định danh cuộc hẹn cùng số thứ tự phòng khám.
    9.  Hệ thống gửi thông báo xác nhận thành công cho bệnh nhân và đồng bộ lịch khám vào HIS.
*   **Luồng thay thế & Ngoại lệ (Alternative Flows):**
    *   *Alt 5.a (Không thanh toán trước):* Nếu bệnh nhân chọn "Thanh toán tại quầy", hệ thống bỏ qua bước 6, 7 và sinh phiếu hẹn tạm thời. Bệnh nhân phải đến quầy tiếp đón trước 30 phút để đóng tiền và kích hoạt số khám.
    *   *Exception 7.a (Thanh toán thất bại):* Nếu cổng thanh toán báo lỗi giao dịch hoặc quá giờ (timeout), hệ thống hủy giao dịch tạm thời, thông báo lỗi cho bệnh nhân và cho phép chọn lại phương thức thanh toán khác hoặc hủy lịch.

---

### UC-03: Khám Bệnh & Ghi Nhận Bệnh Án

*   **Tên Use Case:** Khám bệnh & Ghi nhận bệnh án
*   **Mã Use Case:** UC-03
*   **Actor Chính:** Bác sĩ
*   **Actor Phụ:** Điều dưỡng, Bệnh nhân
*   **Tiền điều kiện (Preconditions):**
    *   Bác sĩ đã đăng nhập vào phần mềm HIS tại phòng khám bằng tài khoản cá nhân.
    *   Bệnh nhân đã hoàn thành thủ tục tiếp đón/thanh toán tiền khám và đang ở trạng thái "Chờ khám".
*   **Hậu điều kiện (Postconditions):**
    *   Thông tin khám lâm sàng, kết luận chẩn đoán (ICD-10) được lưu vào Bệnh án điện tử (EMR).
    *   Trạng thái khám của bệnh nhân chuyển thành "Đã khám" hoặc "Chờ kết quả CLS" (nếu có chỉ định cận lâm sàng).
*   **Luồng chính (Main Flow):**
    1.  Bác sĩ chọn bệnh nhân tiếp theo trong danh sách chờ trên phần mềm HIS.
    2.  Bệnh nhân vào phòng khám. Bác sĩ xác thực định danh bệnh nhân.
    3.  Hệ thống hiển thị bệnh sử, tiền sử bệnh án điện tử (EMR) của bệnh nhân.
    4.  Bác sĩ khám lâm sàng, ghi nhận lý do khám, triệu chứng và đo chỉ số sinh tồn (do điều dưỡng nhập trước đó).
    5.  Bác sĩ đưa ra kết luận chẩn đoán bệnh theo danh mục mã ICD-10.
    6.  Bác sĩ lựa chọn phác đồ điều trị, ghi lời dặn và hẹn ngày tái khám (nếu có).
    7.  Bác sĩ lưu thông tin khám bệnh.
    8.  Hệ thống cập nhật thông tin đợt khám vào hồ sơ EMR của bệnh nhân.
*   **Luồng thay thế & Ngoại lệ (Alternative Flows):**
    *   *Alt 5.a (Chỉ định Cận lâm sàng):* Bác sĩ nhận thấy cần xét nghiệm hoặc chụp phim. Bác sĩ ra chỉ định cận lâm sàng trên HIS -> Trạng thái bệnh nhân chuyển thành "Chờ kết quả CLS". Bệnh nhân đi thực hiện xét nghiệm/chụp phim, sau khi có kết quả số trả về, bác sĩ gọi bệnh nhân quay lại để tiếp tục bước 5.

---

### UC-04: Kê Đơn Thuốc Điện Tử

*   **Tên Use Case:** Kê đơn thuốc điện tử
*   **Mã Use Case:** UC-04
*   **Actor Chính:** Bác sĩ
*   **Actor Phụ:** Cổng Dược Quốc gia, Dược sĩ lâm sàng
*   **Tiền điều kiện (Preconditions):**
    *   Bác sĩ đang thực hiện phiên khám bệnh lâm sàng (UC-03) cho bệnh nhân.
*   **Hậu điều kiện (Postconditions):**
    *   Đơn thuốc điện tử được lưu trữ trong bệnh án EMR của bệnh nhân.
    *   Thông tin đơn thuốc được liên thông đẩy lên Cổng Dược Quốc gia.
*   **Luồng chính (Main Flow):**
    1.  Bác sĩ chọn tính năng "Kê đơn thuốc" trên màn hình HIS.
    2.  Bác sĩ tìm kiếm thuốc theo tên biệt dược hoặc hoạt chất trong danh mục nhà thuốc bệnh viện.
    3.  Bác sĩ nhập số lượng, liều dùng (sáng/trưa/chiều/tối), cách dùng (trước/sau ăn).
    4.  Bác sĩ nhấn "Kiểm tra tương tác thuốc".
    5.  Hệ thống phân tích tiền sử dị ứng của bệnh nhân và đơn thuốc đang kê, hiển thị kết quả: "Không phát hiện tương tác có hại".
    6.  Bác sĩ hoàn tất đơn thuốc và ký số cá nhân để phê duyệt.
    7.  Hệ thống lưu trữ đơn thuốc trong EMR và tự động đồng bộ gửi đơn thuốc lên Cổng Dược Quốc gia để lấy mã đơn thuốc điện tử quốc gia (Prescription ID).
*   **Luồng thay thế & Ngoại lệ (Alternative Flows):**
    *   *Alt 5.a (Hệ thống cảnh báo tương tác thuốc có hại):* Nếu hệ thống phát hiện thuốc mới kê tương tác nguy hiểm với thuốc khác trong đơn hoặc với tiền sử dị ứng của bệnh nhân -> Hiển thị cảnh báo đỏ nổi bật trên màn hình. Bác sĩ xem chi tiết cảnh báo, quyết định thay thế bằng loại thuốc khác an toàn hơn hoặc xác nhận đè (override) kèm ghi chú lý do y khoa bắt buộc.
    *   *Exception 7.a (Lỗi kết nối Cổng Dược Quốc gia):* Hệ thống vẫn cho lưu đơn thuốc tại bệnh viện để điều trị khẩn cấp, đưa đơn thuốc vào hàng đợi (Queue) để tự động đẩy lại lên Cổng Dược Quốc gia khi kết nối thông suốt.

---

### UC-07: Tính Viện Phí & Quyết Toán BHYT

*   **Tên Use Case:** Tính viện phí & Quyết toán BHYT
*   **Mã Use Case:** UC-07
*   **Actor Chính:** Nhân viên thu ngân
*   **Actor Phụ:** Bệnh nhân, Hệ thống Bảo hiểm Xã hội (BHXH)
*   **Tiền điều kiện (Preconditions):**
    *   Bác sĩ đã hoàn tất khám bệnh và kê đơn/chỉ định cho bệnh nhân.
    *   Bệnh nhân có thẻ BHYT hợp lệ được tiếp nhận ban đầu.
*   **Hậu điều kiện (Postconditions):**
    *   Hóa đơn viện phí được thanh toán đầy đủ.
    *   Hồ sơ quyết toán BHYT được gửi thành công lên Cổng giám định BHXH Việt Nam.
    *   Hóa đơn điện tử (e-Invoice) được khởi tạo và gửi cho bệnh nhân.
*   **Luồng chính (Main Flow):**
    1.  Bệnh nhân đến quầy thu ngân và xuất trình mã QR khám bệnh.
    2.  Thu ngân quét mã QR để gọi hồ sơ chi phí của đợt khám hiện tại.
    3.  Hệ thống tự động tổng hợp toàn bộ tiền khám, tiền thuốc, tiền cận lâm sàng.
    4.  Hệ thống gọi API BHXH để kiểm tra quyền lợi chi trả và tự động tính toán: Phần BHYT chi trả và Phần bệnh nhân đồng chi trả.
    5.  Hệ thống tự động chạy bộ quy tắc kiểm tra xuất toán (Rule Engine). Kết quả trả về: "Hồ sơ hợp lệ, không có nguy cơ xuất toán".
    6.  Thu ngân thông báo số tiền đồng chi trả cho bệnh nhân.
    7.  Bệnh nhân thực hiện thanh toán (Tiền mặt hoặc chuyển khoản VietQR).
    8.  Thu ngân xác nhận thanh toán. Hệ thống gửi hồ sơ quyết toán lên cổng BHXH và phát hành hóa đơn điện tử gửi về email/App của bệnh nhân.
*   **Luồng thay thế & Ngoại lệ (Alternative Flows):**
    *   *Alt 5.a (Phát hiện lỗi xuất toán):* Hệ thống hiển thị cảnh báo đỏ (Ví dụ: thuốc kê ngoài danh mục chi trả của thẻ hoặc chỉ định cận lâm sàng không đi kèm chẩn đoán phù hợp). Thu ngân thông báo cho bác sĩ điều chỉnh lại chẩn đoán/chỉ định phù hợp, hoặc hướng dẫn bệnh nhân ký cam kết tự chi trả phần dịch vụ ngoài danh mục BHYT.

---

## 3. Sơ Đồ Use Case Diagram (Mermaid)

Dưới đây là sơ đồ Use Case tổng thể của hệ thống Smart Hospital thể hiện mối liên kết giữa các Actor chính và các Use Case cốt lõi:

```mermaid
useCaseDiagram
    %% Định nghĩa các Actor
    rect Patient_Actor
        actor Patient as "Bệnh Nhân"
    end
    rect Medical_Staff_Actors
        actor Doctor as "Bác Sĩ"
        actor Nurse as "Điều Dưỡng"
        actor Pharmacist as "Dược Sĩ Lâm Sàng"
        actor Tech as "Kỹ Thuật Viên Xét Nghiệm"
    end
    rect Admin_Staff_Actors
        actor Cashier as "Nhân Viên Thu Ngân"
        actor Admin as "Ban Giám Đốc / Admin"
    end
    rect External_Systems
        actor PaymentGateway as "Cổng Thanh Toán"
        actor BHXH as "Cổng BHXH Việt Nam"
        actor NationalDrug as "Cổng Dược Quốc Gia"
    end

    %% Định nghĩa các Use Case
    usecase UC01 as "UC-01: Đặt lịch khám trực tuyến"
    usecase UC02 as "UC-02: Tiếp nhận & Phân buồng tự động"
    usecase UC03 as "UC-03: Khám bệnh & Ghi nhận bệnh án"
    usecase UC04 as "UC-04: Kê đơn thuốc điện tử"
    usecase UC05 as "UC-05: Quản lý kết quả LIS"
    usecase UC06 as "UC-06: Xem phim PACS DICOM"
    usecase UC07 as "UC-07: Tính viện phí & Quyết toán BHYT"
    usecase UC08 as "UC-08: Cấp phát thuốc & Trừ kho dược"
    usecase UC09 as "UC-09: Tư vấn Telehealth"
    usecase UC10 as "UC-10: Xem báo cáo Dashboard BI"

    %% Các mối quan hệ (Relationships)
    Patient --> UC01
    Patient --> UC02
    Patient --> UC07
    Patient --> UC09

    UC01 ..> PaymentGateway : "<<use>>"

    Cashier --> UC02
    Cashier --> UC07
    UC07 ..> BHXH : "<<use>>"

    Doctor --> UC03
    Doctor --> UC04
    Doctor --> UC06
    Doctor --> UC09
    
    Nurse --> UC03
    
    UC04 ..> NationalDrug : "<<use>>"

    Tech --> UC05
    Pharmacist --> UC08

    Admin --> UC10
```
*(Lưu ý: Ký hiệu mối quan hệ sử dụng các đường nét liên kết tiêu chuẩn của sơ đồ Use Case UML để thể hiện rõ nét tương tác giữa Actor và các chức năng).*

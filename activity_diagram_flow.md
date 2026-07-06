# Quy Trình Khám Chữa Bệnh - Activity Diagram (Smart Hospital)

Tài liệu này cung cấp sơ đồ hoạt động (**Activity Diagram**) được xây dựng bằng công cụ Mermaid nhằm mô tả trực quan dòng chảy nghiệp vụ từ lúc bệnh nhân đến khám cho đến khi nhận thuốc và ra về. Sau sơ đồ là phần giải thích chi tiết cho từng bước thực hiện.

---

## 1. Sơ Đồ Hoạt Động (Activity Diagram) bằng Mermaid

Dưới đây là sơ đồ dòng chảy nghiệp vụ (Work Flowchart) thể hiện sự tương tác giữa các bộ phận: **Bệnh nhân (Patient)**, **Tiếp đón & Thu ngân (Front Desk & Billing)**, **Bác sĩ (Doctor)**, **Kỹ thuật viên xét nghiệm (Lab Tech)** và **Dược sĩ (Pharmacist)**.

```mermaid
flowchart TD
    %% Định nghĩa các Style
    classDef ActorStyle fill:#f9f,stroke:#333,stroke-width:2px;
    classDef ProcessStyle fill:#dff,stroke:#033,stroke-width:1px;
    classDef DecisionStyle fill:#ffc,stroke:#333,stroke-width:2px;
    classDef EndStyle fill:#fcc,stroke:#f33,stroke-width:2px;

    %% Điểm khởi đầu
    Start([Bắt đầu: Bệnh nhân đến khám]) --> Reg[Bước 1: Đăng ký khám & Định danh bệnh nhân]
    
    %% Tiếp đón / Đăng ký
    subgraph S_FrontDesk [Quầy Tiếp Đón & Thu Ngân]
        Reg --> Pay1{Bước 2: Có BHYT hay không?}
        Pay1 -- Có BHYT --> ApplyBHYT[Xác thực BHYT thông tuyến]
        Pay1 -- Không BHYT --> PayFee[Đóng phí khám ngoại trú]
        ApplyBHYT --> AssignRoom[Phân buồng khám chuyên khoa tự động]
        PayFee --> AssignRoom
    end

    %% Bác sĩ Khám Lâm Sàng
    subgraph S_DoctorOffice [Phòng Khám Lâm Sàng]
        AssignRoom --> WaitDoctor[Chờ gọi số tại phòng khám]
        WaitDoctor --> ClinicExam[Bước 3: Bác sĩ khám lâm sàng]
        ClinicExam --> DecisionCLS{Bác sĩ chỉ định cận lâm sàng / Xét nghiệm?}
    end

    %% Xét nghiệm cận lâm sàng (Nếu có)
    subgraph S_BillingLab [Thanh Toán & Phòng Xét Nghiệm]
        DecisionCLS -- Có chỉ định CLS --> PayCLS[Bước 4.1: Đóng phí xét nghiệm phát sinh]
        PayCLS --> CollectSample[Bước 4.2: KTV lấy mẫu bệnh phẩm]
        CollectSample --> LabAnalyze[Bước 4.3: Phân tích mẫu & Trả kết quả lên EMR]
        LabAnalyze --> ReturnDoctor[Bệnh nhân quay lại phòng khám ban đầu]
    end

    %% Quay lại phòng khám bác sĩ
    ReturnDoctor --> ClinicExam

    %% Kết luận & Kê đơn
    DecisionCLS -- Không chỉ định / Có kết quả CLS --> Diagnose[Bước 5: Chẩn đoán bệnh & Kê đơn thuốc điện tử]
    
    %% Thanh toán & Quyết toán thuốc
    subgraph S_BillingPharmacy [Quầy Viện Phí & Nhà Thuốc]
        Diagnose --> FinalBill[Bước 6: Quyết toán viện phí & Duyệt cổng BHYT]
        FinalBill --> PayFinal[Bệnh nhân thanh toán chênh lệch]
        PayFinal --> PharmacySubmit[Đơn thuốc tự động gửi xuống Nhà thuốc]
        PharmacySubmit --> CheckDrug[Bước 7: Dược sĩ đối khớp, cấp phát thuốc]
    end

    %% Kết thúc quy trình
    CheckDrug --> Complete([Bệnh nhân nhận thuốc & Ra về - Hoàn tất])

    %% Áp dụng style
    class Start,Complete EndStyle;
    class Reg,ApplyBHYT,PayFee,AssignRoom,WaitDoctor,ClinicExam,PayCLS,CollectSample,LabAnalyze,ReturnDoctor,Diagnose,FinalBill,PayFinal,PharmacySubmit,CheckDrug ProcessStyle;
    class Pay1,DecisionCLS DecisionStyle;
```

---

## 2. Giải Thích Chi Tiết Từng Bước Trong Quy Trình

### Bước 1: Đăng ký khám & Định danh bệnh nhân (Registration)
*   **Hành động:** Bệnh nhân tự quét mã QR trên Căn cước công dân (CCCD) gắn chip tại Kiosk tự phục vụ hoặc đưa giấy tờ cho nhân viên tiếp đón tại quầy.
*   **Mục tiêu:** Hệ thống kiểm tra thông tin hành chính, tự động tìm kiếm hồ sơ bệnh án cũ (nếu có) thông qua số định danh cá nhân để tránh trùng lặp thông tin (Silos dữ liệu).

### Bước 2: Xác thực tài chính ban đầu (BHYT / Viện phí)
*   **Hành động:** 
    *   *Trường hợp có thẻ BHYT:* Hệ thống HIS gọi API của Bảo hiểm xã hội để xác thực trạng thái thẻ, quyền lợi hưởng, và điều kiện thông tuyến.
    *   *Trường hợp không có BHYT:* Bệnh nhân đóng phí khám bệnh ban đầu thông qua các hình thức quét mã VietQR hoặc đóng tiền mặt.
*   **Kết quả:** Hệ thống cấp số thứ tự và phân bổ buồng khám chuyên khoa tự động tùy thuộc vào tải lượng phòng khám.

### Bước 3: Khám lâm sàng tại phòng khám (Clinical Examination)
*   **Hành động:** Bác sĩ gọi số thứ tự hiển thị trên bảng điện tử phòng khám. Bác sĩ tiến hành hỏi bệnh, khám lâm sàng và xem lịch sử bệnh án EMR cũ của bệnh nhân.
*   **Quyết định:** Bác sĩ đưa ra đánh giá liệu tình trạng bệnh nhân có cần làm cận lâm sàng (Xét nghiệm máu, nước tiểu, X-Quang, siêu âm) để hỗ trợ chẩn đoán hay không.

### Bước 4: Quy trình Cận lâm sàng phát sinh (CLS Flow - Nếu có)
Nếu bác sĩ yêu cầu làm xét nghiệm, quy trình sẽ rẽ nhánh sang nhóm nghiệp vụ cận lâm sàng:
*   **Bước 4.1 (Thanh toán):** Bệnh nhân quét mã thanh toán phí xét nghiệm trực tiếp trên App di động hoặc ra quầy thu ngân đóng tiền chỉ định cận lâm sàng.
*   **Bước 4.2 (Lấy mẫu):** Bệnh nhân đến phòng lấy mẫu xét nghiệm. Điều dưỡng quét barcode in từ phiếu chỉ định dán lên ống nghiệm, sau đó tiến hành lấy mẫu bệnh phẩm.
*   **Bước 4.3 (Phân tích & Trả kết quả):** Mẫu được đưa vào máy xét nghiệm tự động. Kết quả phân tích được hệ thống LIS gửi thẳng về HIS và cập nhật vào bệnh án EMR của bệnh nhân. Bệnh nhân nhận thông báo kết quả qua App di động và quay lại phòng khám.

### Bước 5: Chẩn đoán bệnh & Kê đơn thuốc điện tử (Diagnosis & Prescription)
*   **Hành động:** Bác sĩ xem kết quả xét nghiệm số hóa trên phần mềm HIS, đưa ra chẩn đoán xác định dựa trên mã phân loại bệnh ICD-10 và tiến hành kê đơn thuốc điện tử.
*   **Mục tiêu:** Hệ thống HIS tự động đối chiếu chống tương tác thuốc có hại và đồng bộ đơn thuốc lên Cổng Dược Quốc gia lấy mã Prescription ID.

### Bước 6: Quyết toán viện phí & Duyệt cổng BHYT (Billing Settlement)
*   **Hành động:** Bệnh nhân di chuyển đến quầy thu ngân để hoàn tất đợt điều trị. Hệ thống tự động tính toán tổng chi phí, trừ đi phần BHYT chi trả sau khi chạy qua bộ quy tắc kiểm tra lỗi xuất toán (Rule Engine).
*   **Thanh toán:** Bệnh nhân thanh toán phần tiền đồng chi trả còn thiếu thông qua QR Dynamic và nhận hóa đơn điện tử gửi tự động qua email.

### Bước 7: Cấp phát thuốc tại Nhà thuốc bệnh viện (Pharmacy Dispensing)
*   **Hành động:** Sau khi hóa đơn được thanh toán thành công, đơn thuốc chuyển xuống máy tính của Nhà thuốc. Dược sĩ lâm sàng chuẩn bị thuốc, dùng máy quét barcode quét trên nhãn thuốc để kiểm tra "5 đúng" (đúng bệnh nhân, đúng thuốc, đúng liều, đúng đường dùng, đúng thời gian) trước khi giao thuốc cho bệnh nhân.
*   **Kết quả:** Hệ thống tự động trừ kho dược phẩm, bệnh nhân nhận thuốc kèm lời dặn uống thuốc và ra về, kết thúc trọn vẹn quy trình khám chữa bệnh ngoại trú.

# Thiết Kế Kiến Trúc Hệ Thống (3-Tier Architecture) - Smart Hospital

Tài liệu này đặc tả chi tiết kiến trúc hệ thống Smart Hospital theo mô hình **3-Tier Architecture** chuẩn hóa, phân tách rõ ràng trách nhiệm giữa các tầng nhằm đảm bảo tính bảo mật, khả năng bảo trì và khả năng mở rộng cao của một hệ thống y tế quy mô lớn.

---

## 1. Sơ Đồ Kiến Trúc Hệ Thống (Architecture Diagram)

Dưới đây là sơ đồ kiến trúc 3 lớp (3-Tier) được mô tả trực quan bằng Mermaid:

```mermaid
graph TB
    %% Định nghĩa phong cách (Styles)
    classDef PresentationStyle fill:#d4f1f9,stroke:#333,stroke-width:2px;
    classDef BusinessStyle fill:#d1e7dd,stroke:#0f5132,stroke-width:2px;
    classDef DataStyle fill:#fff3cd,stroke:#664d03,stroke-width:2px;
    classDef BoundaryStyle fill:#f8f9fa,stroke:#ccc,stroke-width:1px,stroke-dasharray: 5 5;

    %% Presentation Layer
    subgraph Layer_Presentation [Presentation Layer - Lớp Trình Diễn]
        direction LR
        Kiosk[Kiosk App <br> Electron/Angular]
        MobileApp[Patient Mobile App <br> Flutter/React Native]
        WebPortal[Patient Web Portal <br> Next.js/React]
        DesktopHIS[HIS Desktop Client <br> WPF/.NET]
        AdminDashboard[BI Dashboard <br> Vue.js]
    end

    %% API Gateway & Security Boundary
    APIGateway[API Gateway / Reverse Proxy <br> Kong / Nginx]

    %% Business Layer
    subgraph Layer_Business [Business Layer - Lớp Nghiệp Vụ]
        direction TB
        AuthService[Auth Service <br> OAuth2/OIDC]
        HISService[HIS & EMR Service <br> Lâm sàng / Bệnh án điện tử]
        BillingService[Billing & BHYT Service <br> Viện phí / Rule Engine]
        LISService[LIS & PACS Integration <br> Xét nghiệm / Chẩn đoán hình ảnh]
        InventoryService[Pharmacy & Inventory Service <br> Chuỗi cung ứng dược]
        NotifService[Notification Engine <br> SMS / Firebase Push / Mail]
        ExternalInt[Integration Gateway <br> Cổng BHYT / Cổng Dược quốc gia]
    end

    %% Data Layer
    subgraph Layer_Data [Data Layer - Lớp Dữ Liệu]
        direction LR
        MainDB[(Main Relational DB <br> PostgreSQL / SQL Server)]
        NoSQLDB[(NoSQL Document DB <br> MongoDB - Bệnh án EMR)]
        CacheDB[(In-Memory Cache <br> Redis - Queue/Session)]
        ObjectStorage[(Object Storage <br> PACS DICOM Images)]
        MessageBroker[(Message Broker <br> Kafka / RabbitMQ)]
    end

    %% Các đường liên kết tương tác (Connections)
    Layer_Presentation -->|HTTPS / WSS| APIGateway
    APIGateway --> AuthService
    
    %% API Gateway định tuyến đến các service nghiệp vụ
    APIGateway --> HISService
    APIGateway --> BillingService
    APIGateway --> LISService
    APIGateway --> InventoryService

    %% Giao tiếp trong Business Layer
    HISService -.->|Event Pub| MessageBroker
    MessageBroker -.->|Event Sub| NotifService
    BillingService --> ExternalInt
    LISService --> ExternalInt

    %% Kết nối từ Business Layer xuống Data Layer
    HISService --> MainDB
    HISService --> NoSQLDB
    BillingService --> MainDB
    LISService --> ObjectStorage
    LISService --> NoSQLDB
    InventoryService --> MainDB
    AuthService --> CacheDB
    HISService --> CacheDB

    %% Áp dụng Class Styles
    class Kiosk,MobileApp,WebPortal,DesktopHIS,AdminDashboard PresentationStyle;
    class APIGateway,AuthService,HISService,BillingService,LISService,InventoryService,NotifService,ExternalInt BusinessStyle;
    class MainDB,NoSQLDB,CacheDB,ObjectStorage,MessageBroker DataStyle;
```

---

## 2. Đặc Tả Chi Tiết 3 Tầng Kiến Trúc (Tier Specifications)

### 2.1. Presentation Layer (Lớp Trình Diễn)
Đây là giao diện tương tác trực tiếp với người dùng cuối (Bệnh nhân, Bác sĩ, Nhân viên y tế, Lãnh đạo). Lớp này hoàn toàn không chứa logic nghiệp vụ hay truy vấn database trực tiếp.
*   **HIS Desktop Client (WPF/.NET):** Dành cho Bác sĩ, Điều dưỡng và Thu ngân để tối ưu tốc độ phản hồi bàn phím và giao tiếp trực tiếp với phần cứng ngoài (máy in hóa đơn, máy quét barcode, máy đọc thẻ BHYT).
*   **Patient App & Portal (Flutter/Next.js):** Dành cho bệnh nhân đặt lịch, thanh toán trực tuyến và xem kết quả cận lâm sàng từ xa qua thiết bị cá nhân.
*   **Kiosk App (Electron):** Đặt tại sảnh bệnh viện chạy trên màn hình cảm ứng để bệnh nhân tự check-in bằng CCCD hoặc thanh toán viện phí nhanh.
*   **BI Dashboard (Vue.js):** Giao diện đồ thị phân tích doanh thu và vận hành thời gian thực dành cho Ban Giám Đốc.

### 2.2. Business Layer (Lớp Nghiệp Vụ)
Nơi chứa toàn bộ logic xử lý nghiệp vụ của hệ thống Smart Hospital, các quy tắc tính toán, kiểm tra tương tác thuốc, điều phối buồng khám và tích hợp cổng BHYT.
*   **API Gateway (Kong/Nginx):** Điểm tiếp nhận duy nhất cho toàn bộ request từ Presentation Layer. Đảm nhận nhiệm vụ cân bằng tải (Load Balancing), giới hạn tần suất gọi (Rate Limiting), giải mã SSL và xác thực Token JWT tập trung.
*   **HIS & EMR Service:** Quản lý quy trình khám chữa bệnh lâm sàng và xây dựng bệnh án điện tử.
*   **Billing & BHYT Service:** Chạy Rule Engine để phân bổ tiền thanh toán BHYT và kiểm lỗi xuất toán trước khi gửi lên cổng bảo hiểm.
*   **LIS & PACS Integration:** Giao tiếp với các thiết bị y tế (máy xét nghiệm qua ASTM/HL7, máy chụp chiếu phim qua DICOM).
*   **External Integration Gateway:** Cầu nối API liên thông với các hệ thống quốc gia (BHXH Việt Nam, Cổng Dược Quốc gia).
*   **Notification Engine & Message Broker (Kafka):** Điều phối thông báo bất đồng bộ gửi tới bệnh nhân và các luồng đồng bộ sự kiện tức thời.

### 2.3. Data Layer (Lớp Dữ Liệu)
Lớp lưu trữ vật lý của toàn bộ thông tin hệ thống, đảm bảo tính toàn vẹn dữ liệu, hiệu năng truy vấn và an toàn thông tin.
*   **Main Relational DB (PostgreSQL/SQL Server):** Lưu dữ liệu có tính giao dịch cao (ACID) như thông tin thanh toán, quản lý kho dược, thông tin lịch hẹn, danh mục bác sĩ.
*   **NoSQL Document DB (MongoDB):** Lưu dữ liệu bệnh án điện tử EMR dưới dạng JSON. Do cấu hình bệnh án của từng chuyên khoa (Mắt, Tai Mũi Họng, Răng Hàm Mặt, Sản,...) rất khác nhau, MongoDB giúp mở rộng schema động linh hoạt mà không cần thay đổi cấu trúc bảng.
*   **Object Storage (MinIO/GCS):** Lưu trữ hình ảnh cận lâm sàng gốc chất lượng cao (phim X-Quang, MRI, CT-Scan) chuẩn DICOM dung lượng cực lớn.
*   **In-Memory Cache (Redis):** Cache thông tin cấu hình giá dịch vụ, phiên đăng nhập của người dùng, hàng đợi số thứ tự khám bệnh để đảm bảo thời gian phản hồi `< 200ms`.

---

## 3. Mô Tả Luồng Dữ Liệu Điển Hình (Data Flow Explanation)

Chúng ta hãy phân tích luồng đi của dữ liệu thông qua quy trình **"Bác sĩ kê đơn thuốc -> Hệ thống kiểm tra -> Bệnh nhân thanh toán và nhận thuốc"**:

```
[Presentation Layer]                 [Business Layer]                      [Data Layer]
  HIS Client App ───────────────────> HIS Service ────────────────────────> PostgreSQL / MongoDB
  (Bác sĩ kê đơn)                      (Nhận đơn & Kiểm tra                    (Lưu đơn thuốc & EMR)
                                        tương tác thuốc)
                                               │
                                               ▼ (Đồng bộ qua Kafka)
  Patient App <────────────────────── Billing Service <─────────────────── PostgreSQL
  (Nhận thông báo &                    (Tính tiền đồng chi trả BHYT            (Cập nhật trạng thái
   thanh toán QR)                       và tạo hóa đơn điện tử)                 hóa đơn đã đóng tiền)
                                               │
                                               ▼
  Pharmacy App <───────────────────── Inventory Service ─────────────────> PostgreSQL
  (Dược sĩ quét vạch                    (Trừ tồn kho dược                       (Giảm tồn kho vật lý)
   cấp phát thuốc)                       và in nhãn thuốc)
```

1.  **Bước 1 (Nhập chỉ định):** Bác sĩ thao tác trên *HIS Desktop Client* (Presentation) để lưu đơn thuốc y lệnh. Request dạng JSON được mã hóa HTTPS gửi tới *API Gateway* -> chuyển tiếp đến *HIS Service* (Business).
2.  **Bước 2 (Kiểm tra & Lưu trữ):** *HIS Service* gọi database *NoSQL (MongoDB)* để kiểm tra lịch sử y án, đối sánh chéo thư viện cảnh báo tương tác thuốc. Sau khi hợp lệ, đơn thuốc được lưu vào *MongoDB (EMR)* và thông tin giao dịch chờ thanh toán được lưu vào *PostgreSQL (Main DB)*.
3.  **Bước 3 (Truyền thông điệp bất đồng bộ):** *HIS Service* gửi một Event `Prescription_Created` lên *Message Broker (Kafka)*. *Billing Service* và *Notification Engine* nhận (Subscribe) event này -> tự động gửi tin nhắn Firebase Push Notification báo cho *Patient App* là có đơn thuốc mới cần thanh toán, đồng thời gửi thông tin đơn thuốc xuống cho *Pharmacy Service* chuẩn bị soạn thuốc trước.
4.  **Bước 4 (Thanh toán):** Bệnh nhân quét mã VietQR trên ứng dụng di động để trả tiền thuốc. *Billing Service* nhận webhook từ ngân hàng -> Cập nhật trạng thái hóa đơn thành "Đã thanh toán" trong *PostgreSQL*.
5.  **Bước 5 (Cấp phát & Khấu trừ tồn kho):** Dược sĩ nhận đơn thuốc "Đã thanh toán" trên màn hình *Pharmacy App*. Quét mã vạch thuốc -> *Inventory Service* thực hiện transaction cập nhật trừ số lượng tồn kho tương ứng trong bảng `drugs` của *PostgreSQL*.

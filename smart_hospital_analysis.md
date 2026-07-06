# Tài Liệu Phân Tích Hệ Thống Smart Hospital (Hệ Thống Quản Lý Bệnh Viện Đa Khoa)

Tài liệu này được biên soạn bởi **Senior IT Consultant, Business Analyst và Solution Architect** nhằm cung cấp một cái nhìn toàn diện, chuẩn hóa và khả thi cho việc xây dựng hệ thống Smart Hospital quy mô lớn.

---

## 1. Mục Tiêu Của Hệ Thống Smart Hospital

| Mục tiêu chiến lược | Mô tả chi tiết | Chỉ số đo lường hiệu quả (KPIs) dự kiến |
| :--- | :--- | :--- |
| **Operational Excellence**<br>*(Tối ưu hóa vận hành)* | - Số hóa toàn diện quy trình tiếp đón, khám bệnh, điều trị, thanh toán và xuất viện.<br>- Giảm thiểu tối đa các tác vụ thủ công và thủ tục giấy tờ hành chính.<br>- Tối ưu hóa hiệu suất sử dụng giường bệnh, phòng mổ và trang thiết bị y tế. | - Giảm 50% thời gian chờ đợi của bệnh nhân.<br>- Tăng 30% hiệu suất phục vụ tại các phòng khám.<br>- 100% hồ sơ bệnh án được số hóa. |
| **Patient-Centric Experience**<br>*(Nâng cao trải nghiệm bệnh nhân)* | - Cung cấp các công cụ tương tác số (Mobile App, Portal, Kiosk tự phục vụ).<br>- Minh bạch hóa quy trình khám, chi phí và kết quả cận lâm sàng.<br>- Cá nhân hóa hành trình chăm sóc sức khỏe từ lúc đặt lịch đến sau xuất viện. | - Điểm hài lòng của bệnh nhân (CSAT) đạt > 90%.<br>- 80% bệnh nhân đăng ký khám chủ động qua App/Web. |
| **Clinical Decision Support (CDSS)**<br>*(Hỗ trợ ra quyết định lâm sàng)* | - Cung cấp hệ thống cảnh báo tương tác thuốc, dị ứng thuốc và hỗ trợ chẩn đoán.<br>- Đồng bộ dữ liệu cận lâm sàng (xét nghiệm, hình ảnh DICOM) tức thời giúp bác sĩ đưa ra phác đồ điều trị nhanh chóng, chính xác. | - Giảm thiểu tối đa sai sót y khoa trong kê đơn và điều trị.<br>- Thời gian nhận kết quả cận lâm sàng giảm 40%. |
| **Data-Driven Governance**<br>*(Quản trị dựa trên dữ liệu)* | - Xây dựng hệ thống báo cáo thông minh (BI) thời gian thực cho Ban Giám đốc.<br>- Dự báo lưu lượng bệnh nhân, nhu cầu dược phẩm và vật tư tiêu hao.<br>- Kiểm soát chặt chẽ thất thoát tài chính và dược phẩm. | - Báo cáo tài chính, doanh thu cập nhật thời gian thực.<br>- Tỷ lệ hao hụt kho dược phẩm < 0.5%. |
| **Standard & Compliance**<br>*(Tuân thủ tiêu chuẩn & Bảo mật)* | - Đảm bảo hệ thống tuân thủ các tiêu chuẩn y tế quốc tế và quy định quốc gia (HL7, FHIR, DICOM, HIPAA, Quyết định của Bộ Y tế về Bệnh án điện tử EMR). | - 100% dữ liệu truyền tải đạt chuẩn HL7/FHIR.<br>- Đạt chứng nhận bảo mật thông tin y tế theo quy định hành pháp. |

---

## 2. Phân Tích Vấn Đề Của Phương Pháp Quản Lý Truyền Thống

| Quy trình / Nghiệp vụ | Cách quản lý truyền thống (Giấy tờ / Phần mềm rời rạc) | Hậu quả & Điểm nghẽn (Pain Points) | Giải pháp Smart Hospital khắc phục |
| :--- | :--- | :--- | :--- |
| **Tiếp đón & Đăng ký khám** | Bệnh nhân xếp hàng mua sổ khám, lấy số thủ công. Nhân viên nhập lại thông tin cá nhân từ đầu. | - Quá tải cục bộ tại sảnh tiếp đón vào khung giờ cao điểm.<br>- Sai lệch thông tin định danh bệnh nhân (nhập sai tên, ngày sinh). | - Đăng ký khám qua Mobile App/Kiosk tự động bằng QR Code định danh (Căn cước công dân/Thẻ BHYT). |
| **Lưu trữ & Truy xuất Bệnh án** | Bệnh án giấy lưu trữ tại kho hồ sơ. Chuyển phát bệnh án thủ công giữa các khoa. | - Mất nhiều thời gian tìm kiếm hồ sơ cũ (15-30 phút).<br>- Nguy cơ rách, mất, hoặc thất lạc bệnh án.<br>- Khó đọc chữ viết tay của bác sĩ. | - Bệnh án điện tử (EMR) lưu trữ tập trung trên Cloud/On-Premise, truy cập tức thì bằng 1 click chuột kèm phân quyền bảo mật. |
| **Liên thông Cận lâm sàng (LIS/PACS)** | Trả kết quả xét nghiệm và phim X-quang/MRI bằng bản giấy/phim nhựa cầm tay. | - Lãng phí chi phí in ấn phim nhựa và giấy xét nghiệm.<br>- Bác sĩ không xem được hình ảnh động hoặc phóng to chi tiết cận cảnh.<br>- Nguy cơ thất lạc kết quả giữa đường. | - Hệ thống PACS/LIS đẩy thẳng kết quả số và ảnh DICOM chất lượng cao lên màn hình làm việc của Bác sĩ ngay khi có kết quả. |
| **Quản lý Dược & Vật tư y tế** | Quản lý kho bằng Excel hoặc phần mềm offline độc lập tại nhà thuốc/kho tổng. | - Không kiểm soát được hạn dùng thực tế, gây lãng phí thuốc hết hạn.<br>- Thất thoát vật tư tiêu hao tại phòng mổ/phòng điều trị do không được trừ kho tự động. | - Trừ kho tự động theo thời gian thực (Real-time Inventory) khi bác sĩ kê đơn hoặc thực hiện thủ thuật y khoa. Cảnh báo cận date tự động. |
| **Thanh toán Viện phí & BHYT** | Bệnh nhân phải xếp hàng thanh toán nhiều lần (trước xét nghiệm, trước lấy thuốc, khi xuất viện). Quyết toán BHYT thủ công. | - Gây mệt mỏi cho bệnh nhân và thân nhân.<br>- Dễ xảy ra sai sót khi đối chiếu danh mục BHYT chi trả.<br>- Tỷ lệ xuất toán BHYT cao do sai sót hồ sơ hành chính. | - Thanh toán một điểm (One-stop Payment), tích hợp QR dynamic, ví điện tử. Tự động kiểm tra điều kiện xuất toán BHYT bằng AI/Rule Engine trước khi gửi cổng BHXH. |

---

## 3. Phạm Vi Hệ Thống (System Scope)

Hệ thống Smart Hospital được thiết kế theo kiến trúc hướng dịch vụ (SOA) và microservices, bao phủ toàn bộ các hoạt động lâm sàng và phi lâm sàng của một bệnh viện đa khoa hạng I hoặc bệnh viện quốc tế:

```
┌────────────────────────────────────────────────────────────────────────┐
│                      SMART HOSPITAL SYSTEM ARCHITECTURE                │
├────────────────────────────────────────────────────────────────────────┤
│  [ Lớp Kênh Giao Tiếp ]                                                │
│    Patient App (iOS/Android) ── Portal Web ── Kiosk ── Smart IoT Gate  │
├────────────────────────────────────────────────────────────────────────┤
│  [ Core Modules ]                                                      │
│    HIS (Outpatient/Inpatient) ── EMR (Bệnh án Điện tử) ── ERP Hospital  │
├────────────────────────────────────────────────────────────────────────┤
│  [ Chuyên Khoa & Cận Lâm Sàng ]                                        │
│    LIS (Phòng Xét Nghiệm) ── PACS (Chẩn Đoán Hình Ảnh) ── CDSS (AI)    │
├────────────────────────────────────────────────────────────────────────┤
│  [ Tích Hợp Hệ Thống ]                                                 │
│    Cổng BHYT Quốc Gia ── Ngân Hàng/Ví Điện Tử ── Hệ Thống Quốc Gia Dược│
└────────────────────────────────────────────────────────────────────────┘
```

*   **Lâm sàng (Clinical):** Quản lý khám bệnh ngoại trú, điều trị nội trú, quản lý phòng mổ, quản lý chăm sóc cấp cứu, quản lý dinh dưỡng, kiểm soát nhiễm khuẩn.
*   **Cận lâm sàng (Paraclinical):** Quản lý xét nghiệm (LIS) kết nối hai chiều với máy xét nghiệm (ASTM/HL7), quản lý lưu trữ và truyền hình ảnh y khoa (PACS/DICOM).
*   **Hành chính & Tài chính (Administrative & Financial):** Tiếp đón bệnh nhân, viện phí, tạm ứng, quyết toán BHYT, kế toán bệnh viện, quản trị nhân sự y tế (HRM).
*   **Quản lý Chuỗi cung ứng (Supply Chain):** Kho dược phẩm, kho vật tư y tế, quản lý thiết bị y tế (Asset Management).
*   **Tích hợp ngoại vi (Integration Gateway):** Cổng Giám định BHYT của Bảo hiểm Xã hội Việt Nam, Cổng Dược Quốc gia, Cổng thông tin Tiêm chủng Quốc gia, các cổng thanh toán ngân hàng (VietQR, NAPAS, MoMo).

---

## 4. Đề Xuất Các Module Chính Của Hệ Thống

Dưới đây là chi tiết của 5 module cốt lõi tạo nên sự khác biệt của giải pháp Smart Hospital:

| STT | Tên Module | Chức năng chi tiết | Ý nghĩa giải pháp & Công nghệ áp dụng |
| :--- | :--- | :--- | :--- |
| **1** | **Module Quản Lý Khám Bệnh & Bệnh Án Điện Tử (HIS & EMR)** | - Tiếp đón bệnh nhân thông minh (nhận diện khuôn mặt, quét CCCD gắn chip).<br>- Phân buồng khám tự động dựa trên chuyên khoa và tải lượng phòng khám.<br>- Bệnh án điện tử EMR tích hợp mẫu bệnh án chuyên khoa của Bộ Y tế.<br>- Kê đơn thuốc điện tử liên thông hệ thống Cổng Dược Quốc gia.<br>- Hội chẩn từ xa (Telehealth) tích hợp video call chất lượng cao. | - Công nghệ EMR lưu trữ phi cấu trúc (MongoDB/PostgreSQL JSONB) giúp lưu trữ các mẫu bệnh án linh hoạt.<br>- Chữ ký số y tế (Digital Signature - CA) tích hợp trên thiết bị di động của Bác sĩ để phê duyệt hồ sơ y án hợp pháp không cần giấy tờ. |
| **2** | **Module Quản Lý Cận Lâm Sàng Tích Hợp (LIS & PACS)** | - Kết nối trực tiếp máy xét nghiệm (LIS) tự động nhận chỉ định và trả kết quả y khoa.<br>- Quản lý lưu trữ hình ảnh (PACS) chuẩn DICOM, cho phép dựng ảnh 3D, đo đạc kích thước tổn thương trên màn hình.<br>- Kết hợp AI hỗ trợ khoanh vùng tổn thương trên ảnh X-Quang, CT, MRI.<br>- Trả kết quả số qua tin nhắn, App, hoặc quét QR Code. | - Chuẩn giao tiếp kết nối thiết bị y tế: HL7, ASTM.<br>- Công nghệ nén hình ảnh DICOM hiệu năng cao để truyền tải mượt mà qua mạng Internet thông thường.<br>- Sử dụng Cloud Object Storage (như Google Cloud Storage) để lưu trữ lượng dữ liệu hình ảnh PACS khổng lồ tối ưu chi phí. |
| **3** | **Module Thu Ngân, Quyết Toán & Giám Định BHYT** | - Tính toán viện phí tự động theo cấu hình giá dịch vụ y tế (giá thường, dịch vụ, BHYT).<br>- Tự động kiểm tra tính hợp lệ của thẻ BHYT (thông tuyến, hạn thẻ) thông qua API cổng BHXH.<br>- Engine kiểm tra luật BHYT trước khi đẩy cổng giám định nhằm hạn chế tối đa việc bị xuất toán chi phí.<br>- Tích hợp hóa đơn điện tử và các phương thức thanh toán không dùng tiền mặt (VietQR dynamic, POS, Thẻ liên kết bệnh viện). | - Công nghệ Rule Engine (như Drools hoặc Go-Rules) giúp cấu hình động hàng ngàn luật giám định BHYT phức tạp thường xuyên thay đổi.<br>- Tích hợp cổng API thanh toán thời gian thực với các ngân hàng lớn. |
| **4** | **Module Quản Lý Chuỗi Cung Ứng Dược & Vật Tư Y Tế** | - Quản lý kho đa cấp (Kho tổng -> Kho lẻ -> Tủ trực khoa phòng -> Giường bệnh).<br>- Cảnh báo ngưỡng tồn kho tối thiểu, cảnh báo thuốc cận date tự động.<br>- Quản lý thuốc kiểm soát đặc biệt (thuốc gây nghiện, hướng thần) nghiêm ngặt.<br>- Barcode/RFID tracking: Quét mã thuốc, vật tư y tế khi cấp phát cho bệnh nhân để đối khớp chỉ định lâm sàng. | - Công nghệ quét mã vạch GS1/RFID tránh cấp sai thuốc, sai liều y tế.<br>- Thuật toán dự báo nhu cầu tiêu thụ thuốc (Machine Learning) dựa trên chu kỳ bệnh dịch theo mùa để tối ưu tồn kho. |
| **5** | **Module Portal & App Chăm Sóc Khách Hàng (Patient Portal)** | - Đặt lịch hẹn khám trực tuyến chọn bác sĩ và khung giờ mong muốn.<br>- Nhận thông báo nhắc lịch khám, nhắc uống thuốc qua App hoặc SMS.<br>- Tra cứu toàn bộ lịch sử khám bệnh, đơn thuốc, kết quả xét nghiệm, kết quả chẩn đoán hình ảnh trên điện thoại.<br>- Tư vấn sức khỏe trực tuyến với bác sĩ thông qua Chat/Video Call. | - Thiết kế giao diện đa nền tảng (Flutter/React Native) tối ưu hóa trải nghiệm người dùng (UX/UI).<br>- Hệ thống bảo mật mã hóa đầu cuối (End-to-End Encryption) dữ liệu sức khỏe của bệnh nhân nhằm tuân thủ quyền riêng tư dữ liệu cá nhân. |

---

## 5. Các Actor Chính Và Chức Năng Chi Tiết Trong Hệ Thống

Hệ thống phân quyền truy cập nghiêm ngặt dựa trên vai trò (Role-Based Access Control - RBAC). Dưới đây là bảng mô tả chi tiết chức năng của 4 nhóm Actor chính:

| Actor | Vai trò & Mục tiêu chính | Danh sách chức năng trên hệ thống | Kênh tương tác |
| :--- | :--- | :--- | :--- |
| **Bệnh nhân (Patient)<br>& Thân nhân** | Người trải nghiệm dịch vụ.<br>Mục tiêu: Đăng ký khám nhanh, nắm rõ thông tin sức khỏe và thanh toán thuận tiện. | - Đăng ký tài khoản định danh qua CCCD/Số điện thoại.<br>- Đặt lịch khám bệnh theo chuyên khoa, bác sĩ, giờ khám.<br>- Xem sơ đồ bệnh viện, hướng dẫn luồng khám số.<br>- Thanh toán tạm ứng, viện phí trực tuyến qua tài khoản ngân hàng hoặc ví điện tử.<br>- Tra cứu lịch sử khám, đơn thuốc điện tử, kết quả cận lâm sàng.<br>- Đánh giá chất lượng phục vụ của bác sĩ và điều dưỡng. | - Kiosk tự phục vụ tại bệnh viện.<br>- Patient Mobile App.<br>- Patient Portal Web.<br>- Zalo/SMS Notifications. |
| **Bác sĩ (Doctor)<br>& Nhân viên Y tế** | Người trực tiếp điều trị.<br>Mục tiêu: Ra quyết định chẩn đoán nhanh, chính xác, giảm thời gian nhập liệu hành chính. | - Xem danh sách bệnh nhân chờ khám theo thứ tự ưu tiên (ưu tiên ca cấp cứu, người già, trẻ nhỏ).<br>- Xem lịch sử bệnh án điện tử (EMR) lịch sử dùng thuốc của bệnh nhân.<br>- Ra chỉ định cận lâm sàng (xét nghiệm, siêu âm, chụp phim).<br>- Xem phim chẩn đoán hình ảnh chất lượng cao trực tiếp trên hệ thống PACS tích hợp.<br>- Ra kết luận bệnh (ICD-10, ICD-11), kê đơn thuốc điện tử (có kiểm tra tương tác thuốc tự động).<br>- Chỉ định nhập viện, chuyển viện hoặc hẹn tái khám.<br>- Ký số phê duyệt bệnh án. | - Desktop Application (HIS/EMR Client).<br>- Tablet chuyên dụng đi buồng bệnh nội trú.<br>- Web Portal nội bộ. |
| **Nhân viên Tiếp đón / Thu ngân** | Người điều phối vận hành.<br>Mục tiêu: Hỗ trợ thủ tục hành chính nhanh chóng, thu tiền chính xác, tránh nhầm lẫn. | - Quét thẻ BHYT, CCCD để tiếp nhận thông tin bệnh nhân nhanh.<br>- Kiểm tra thông tuyến, tính hợp lệ của thẻ BHYT trên cổng thông tin BHXH.<br>- Thu tiền tạm ứng nội trú, thu tiền viện phí ngoại trú.<br>- Xuất hóa đơn tài chính điện tử (e-Invoice) cho khách hàng.<br>- Phân bổ bệnh nhân vào phòng khám thích hợp khi có sự cố lệch tải lượng.<br>- Hướng dẫn bệnh nhân luồng khám tiếp theo. | - Desktop Application chuyên dụng.<br>- Máy quét chuyên dụng (CCCD/BHYT/Barcode). |
| **Ban Giám Đốc / Quản trị viên** | Người giám sát và vận hành vĩ mô.<br>Mục tiêu: Theo dõi sát sao tình hình hoạt động, doanh thu và đưa ra quyết định kịp thời. | - Theo dõi Dashboard BI thời gian thực: tổng doanh thu, số lượng bệnh nhân khám, tỷ lệ sử dụng giường bệnh nội trú.<br>- Xem báo cáo xuất toán BHYT, báo cáo tài chính bệnh viện.<br>- Giám sát tồn kho dược, thiết bị y tế để phê duyệt kế hoạch mua sắm.<br>- Thiết lập danh mục giá dịch vụ y tế, cấu hình ca trực bác sĩ.<br>- Quản trị người dùng, phân quyền truy cập bảo mật và giám sát log hoạt động (Audit Trail). | - Dashboard BI trên Web.<br>- Ban Giám Đốc Mobile App.<br>- Admin Control Panel. |

---

## 6. Kiến Nghị Lộ Trình Triển Khai (Solution Architect Perspective)

Để đảm bảo dự án thành công và giảm thiểu rủi ro gián đoạn hoạt động của bệnh viện, chúng tôi đề xuất lộ trình triển khai gồm 3 giai đoạn chính:

```mermaid
gantt
    title Lộ trình triển khai Smart Hospital
    dateFormat  YYYY-MM
    section Giai đoạn 1: Core HIS & BHYT
    Phân tích & Thiết kế kiến trúc :active, des1, 2026-07, 2M
    Triển khai Core HIS & Billing   : des2, after des1, 3M
    section Giai đoạn 2: LIS/PACS & EMR
    Tích hợp LIS & PACS            : des3, after des2, 3M
    Triển khai Bệnh án điện tử EMR : des4, after des3, 2M
section Giai đoạn 3: Smart Platform
    Mobile App & Kiosk tự phục vụ   : des5, after des4, 3M
    Dashboard BI cho Ban Giám Đốc   : des6, after des5, 2M
```

1.  **Giai đoạn 1: Số hóa nền tảng (Core HIS & Billing)**
    *   *Mục tiêu:* Thay thế phần mềm cũ, xây dựng module tiếp đón, phòng khám ngoại trú, thu ngân và kết nối thông tuyến BHYT thành công.
2.  **Giai đoạn 2: Số hóa lâm sàng (LIS, PACS & EMR)**
    *   *Mục tiêu:* Liên thông toàn bộ cận lâm sàng không giấy tờ, không in phim. Đưa bệnh án điện tử EMR vào hoạt động chính thức, ký số 100%.
3.  **Giai đoạn 3: Bệnh viện thông minh (Patient Experience & BI)**
    *   *Mục tiêu:* Ra mắt ứng dụng di động cho bệnh nhân, triển khai hệ thống Kiosk tự động tại sảnh và cung cấp bộ chỉ số Dashboard phân tích nâng cao cho Ban giám đốc.

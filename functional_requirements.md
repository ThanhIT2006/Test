# Đặc Tả Yêu Cầu Chức Năng (Functional Requirements) - Hệ Thống Smart Hospital

Tài liệu này đặc tả chi tiết các yêu cầu chức năng (Functional Requirements - FR) cho hệ thống Smart Hospital (Hệ thống Quản lý Bệnh viện Đa khoa) từ góc nhìn của một **Software Analyst (SA)**.

---

## 1. Module 1: Quản Lý Khám Bệnh & Bệnh Án Điện Tử (HIS & EMR)

| Mã FR | Tên Chức Năng | Mô Tả Nghiệp Vụ Chi Tiết | Actor Sử Dụng | Mức Độ Ưu Tiên (Priority) |
| :--- | :--- | :--- | :--- | :--- |
| **FR-01** | Đăng ký khám & Phân buồng tự động | - Tiếp nhận thông tin bệnh nhân qua quét mã QR trên CCCD gắn chip hoặc thẻ BHYT.<br>- Hệ thống tự động phân buồng khám dựa trên chuyên khoa được chọn và tải lượng bệnh nhân hiện tại tại các phòng khám để tránh ùn tắc. | - Nhân viên tiếp đón<br>- Bệnh nhân (Kiosk) | **High** |
| **FR-02** | Ghi nhận bệnh án lâm sàng | - Ghi nhận lý do khám, các triệu chứng lâm sàng, chỉ số sinh tồn (huyết áp, mạch, nhiệt độ, nhịp thở).<br>- Nhập chẩn đoán sơ bộ dựa trên phân loại bệnh quốc tế ICD-10/ICD-11. | - Bác sĩ<br>- Điều dưỡng | **High** |
| **FR-03** | Kê đơn thuốc điện tử (e-Prescribing) | - Kê đơn thuốc từ danh mục thuốc bệnh viện.<br>- Tự động chạy thuật toán đối khớp phát hiện: tương tác thuốc có hại, dị ứng thuốc (dựa trên tiền sử bệnh nhân), và cảnh báo liều dùng vượt ngưỡng an toàn.<br>- Liên thông đơn thuốc lên Cổng Dược Quốc gia khi hoàn tất. | - Bác sĩ | **High** |
| **FR-04** | Chỉ định dịch vụ Cận lâm sàng (CLS) | - Tạo chỉ định xét nghiệm, chẩn đoán hình ảnh (X-Quang, siêu âm, MRI, CT-Scan) trực tiếp trên giao diện khám.<br>- Chuyển thông tin chỉ định tức thời sang phòng ban thực hiện chuyên môn. | - Bác sĩ | **High** |
| **FR-05** | Quản lý & Ký số Bệnh án điện tử (EMR) | - Tổng hợp lịch sử khám ngoại trú, bệnh án nội trú, kết quả xét nghiệm, lịch sử dùng thuốc thành một hồ sơ bệnh án số hóa duy nhất.<br>- Cho phép bác sĩ sử dụng chữ ký số cá nhân (CA) để phê duyệt hồ sơ y án hợp pháp theo quy định của Bộ Y tế. | - Bác sĩ<br>- Ban Giám Đốc | **High** |

---

## 2. Module 2: Quản Lý Cận Lâm Sàng Tích Hợp (LIS & PACS)

| Mã FR | Tên Chức Năng | Mô Tả Nghiệp Vụ Chi Tiết | Actor Sử Dụng | Mức Độ Ưu Tiên (Priority) |
| :--- | :--- | :--- | :--- | :--- |
| **FR-06** | Quản lý mẫu xét nghiệm (LIS) | - Tạo mã vạch (Barcode/QR) định danh duy nhất cho từng mẫu bệnh phẩm (máu, nước tiểu, sinh thiết).<br>- Ghi nhận trạng thái mẫu: Đã lấy mẫu, Đã nhận tại Lab, Đang phân tích, Đã có kết quả. | - Kỹ thuật viên xét nghiệm<br>- Điều dưỡng | **High** |
| **FR-07** | Nhận kết quả xét nghiệm tự động | - Hệ thống LIS kết nối trực tiếp với máy xét nghiệm thông qua giao thức ASTM/HL7.<br>- Tự động nhận kết quả phân tích từ máy xét nghiệm, đối khớp mã Barcode và cập nhật trực tiếp vào bệnh án điện tử (EMR) của bệnh nhân mà không cần nhập thủ công. | - Hệ thống tự động<br>- Kỹ thuật viên xét nghiệm | **High** |
| **FR-08** | Truyền & Xem ảnh y khoa (PACS Viewer) | - Nhận hình ảnh gốc chất lượng cao từ máy chụp (X-Ray, CT, MRI) theo định dạng tiêu chuẩn DICOM.<br>- Tích hợp trình xem ảnh DICOM chuyên dụng cho phép bác sĩ điều trị phóng to, thu nhỏ, điều chỉnh độ tương phản, đo đạc kích thước tổn thương trực tiếp trên màn hình HIS. | - Bác sĩ chẩn đoán hình ảnh<br>- Bác sĩ điều trị | **High** |
| **FR-09** | Chẩn đoán hình ảnh hỗ trợ bởi AI | - Sử dụng mô hình học máy (AI Inference) phân tích sơ bộ hình ảnh X-Quang phổi hoặc MRI não.<br>- Tự động đánh dấu, khoanh vùng các khu vực nghi ngờ có tổn thương (ví dụ: khối u, viêm phổi) để hỗ trợ bác sĩ chẩn đoán hình ảnh duyệt nhanh hơn. | - Bác sĩ chẩn đoán hình ảnh | **Medium** |

---

## 3. Module 3: Thu Ngân, Quyết Toán & Giám Định BHYT

| Mã FR | Tên Chức Năng | Mô Tả Nghiệp Vụ Chi Tiết | Actor Sử Dụng | Mức Độ Ưu Tiên (Priority) |
| :--- | :--- | :--- | :--- | :--- |
| **FR-10** | Tra cứu thẻ BHYT thời gian thực | - Tự động gọi API kết nối đến Cổng giám định BHXH Việt Nam để xác thực tình trạng thẻ BHYT (hạn sử dụng, quyền lợi chi trả, thông tuyến khám chữa bệnh). | - Nhân viên tiếp đón<br>- Thu ngân | **High** |
| **FR-11** | Tính viện phí tự động | - Tự động gom toàn bộ chi phí (khám bệnh, thuốc, cận lâm sàng, vật tư tiêu hao, giường bệnh) phát sinh trong đợt điều trị.<br>- Tự động phân tách phần chi trả của BHYT và phần đồng chi trả của bệnh nhân theo đúng luật BHYT hiện hành. | - Nhân viên thu ngân<br>- Hệ thống tự động | **High** |
| **FR-12** | Thanh toán không dùng tiền mặt | - Sinh mã VietQR Dynamic tích hợp chính xác số tiền và nội dung thanh toán hiển thị tại quầy hoặc Kiosk.<br>- Nhận thông báo xác nhận thanh toán thành công tức thời thông qua kết nối webhook ngân hàng và tự động cập nhật trạng thái hóa đơn là "Đã thanh toán". | - Nhân viên thu ngân<br>- Bệnh nhân | **High** |
| **FR-13** | Giám định cảnh báo xuất toán BHYT | - Hệ thống tự động kiểm tra đối chiếu danh mục chỉ định và thuốc kê đơn với các quy định khắt khe của BHYT (ví dụ: chẩn đoán bệnh A có được chỉ định dịch vụ B hay không).<br>- Đưa ra cảnh báo đỏ ngay trên màn hình thu ngân/bác sĩ trước khi hồ sơ được đẩy lên cổng BHXH, giảm thiểu rủi ro xuất toán chi phí. | - Nhân viên thu ngân<br>- Bác sĩ | **High** |

---

## 4. Module 4: Quản Lý Chuỗi Cung Ứng Dược & Vật Tư Y Tế

| Mã FR | Tên Chức Năng | Mô Tả Nghiệp Vụ Chi Tiết | Actor Sử Dụng | Mức Độ Ưu Tiên (Priority) |
| :--- | :--- | :--- | :--- | :--- |
| **FR-14** | Cấp phát thuốc theo đơn điện tử | - Nhà thuốc bệnh viện tiếp nhận đơn thuốc đã thanh toán trên hệ thống.<br>- Dược sĩ quét mã vạch (Barcode/QR) trên bao bì hộp thuốc để đối khớp mã thuốc, số lô, hạn dùng từ hệ thống trước khi bàn giao cho bệnh nhân, đảm bảo nguyên tắc 5 đúng. | - Dược sĩ lâm sàng | **High** |
| **FR-15** | Quản lý kho dược đa cấp | - Giám sát số lượng tồn kho theo thời gian thực tại Kho tổng (kho chẵn), Kho lẻ nhà thuốc, và Tủ trực thuốc tại từng khoa lâm sàng nội trú.<br>- Tự động thực hiện giao dịch trừ kho vật lý ngay khi bác sĩ kê đơn hoặc điều dưỡng thực hiện y lệnh. | - Thủ kho dược<br>- Dược sĩ | **High** |
| **FR-16** | Cảnh báo hạn dùng & Tồn kho tối thiểu | - Hệ thống tự động gửi cảnh báo hàng tuần cho thủ kho về các lô thuốc, vật tư y tế chuẩn bị hết hạn (dưới 6 tháng).<br>- Tự động tạo đề xuất mua sắm hàng hóa khi lượng tồn kho thực tế chạm ngưỡng an toàn tối thiểu được cấu hình trước. | - Thủ kho dược<br>- Ban Giám Đốc | **Medium** |
| **FR-17** | Quản lý & Trừ kho vật tư tiêu hao phòng mổ | - Cho phép điều dưỡng phòng mổ quét mã vạch các vật tư tiêu hao sử dụng trực tiếp trong ca phẫu thuật (chỉ khâu, găng tay, kim tiêm chuyên dụng).<br>- Tự động ghi nhận chi phí vào bệnh án bệnh nhân và trừ kho tủ trực phòng mổ tức thời. | - Điều dưỡng phòng mổ | **High** |

---

## 5. Module 5: Portal & App Chăm Sóc Bệnh Nhân (Patient Portal)

| Mã FR | Tên Chức Năng | Mô Tả Nghiệp Vụ Chi Tiết | Actor Sử Dụng | Mức Độ Ưu Tiên (Priority) |
| :--- | :--- | :--- | :--- | :--- |
| **FR-18** | Đặt lịch khám trực tuyến | - Bệnh nhân chọn chuyên khoa, bác sĩ điều trị và khung giờ khám còn trống trên Mobile App/Web Portal.<br>- Bệnh nhân thanh toán trước tiền khám để nhận phiếu khám bệnh điện tử chứa mã QR định danh và số thứ tự phòng khám. | - Bệnh nhân | **High** |
| **FR-20** | Tra cứu lịch sử & Kết quả cận lâm sàng số | - Cho phép bệnh nhân tra cứu lịch sử các đợt khám bệnh cũ, các đơn thuốc đã kê.<br>- Xem trực tiếp kết quả xét nghiệm (chỉ số bình thường/bất thường) và hình ảnh chẩn đoán hình ảnh dạng nén kèm kết luận của bác sĩ trực tiếp trên thiết bị di động. | - Bệnh nhân | **High** |
| **FR-19** | Hệ thống thông báo tự động (Notifications) | - Gửi thông báo nhắc lịch hẹn khám trước 1 ngày và trước 2 tiếng.<br>- Nhắc nhở bệnh nhân uống thuốc theo khung giờ chỉ định trong đơn thuốc ngoại trú.<br>- Gửi thông báo tự động ngay khi có kết quả xét nghiệm/chẩn đoán hình ảnh để bệnh nhân không phải xếp hàng chờ kết quả. | - Hệ thống tự động<br>- Bệnh nhân | **Medium** |
| **FR-21** | Tư vấn y tế từ xa (Telehealth) | - Bệnh nhân đặt lịch tư vấn và thực hiện cuộc gọi video trực tuyến hai chiều với bác sĩ điều trị để được tư vấn sức khỏe sau điều trị hoặc tái khám định kỳ không cần đến bệnh viện. | - Bệnh nhân<br>- Bác sĩ | **Medium** |

---

## 6. Ma Trận Đánh Giá Mức Độ Ưu Tiên (Priority Matrix Summary)

- **High Priority (Mức độ ưu tiên cao - 16 chức năng):** Đây là các chức năng lõi bắt buộc phải có để hệ thống bệnh viện có thể vận hành cơ bản (Mảng tiếp nhận, khám bệnh, EMR, thanh toán, BHYT, LIS/PACS cơ bản và cấp phát kho dược). Phải được phát triển ở Giai đoạn 1 và 2.
- **Medium Priority (Mức độ ưu tiên trung bình - 5 chức năng):** Các chức năng giúp tối ưu hóa, tự động hóa nâng cao hoặc nâng cấp trải nghiệm bệnh nhân (Chẩn đoán hình ảnh AI hỗ trợ, Cảnh báo tồn kho tối thiểu dự báo, Nhắc lịch qua App, Tư vấn Telehealth từ xa). Có thể phát triển cuốn chiếu ở Giai đoạn 3.

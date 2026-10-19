# Business Canvas

| **Problem** | **Solution** | **Value** |
|---|---|---|
| - Sinh viên phải nhập lại thông tin cá nhân mỗi buổi và chờ xác nhận kết quả (đã ghi nhận qua khảo sát F2).<br>- Ban chủ nhiệm tốn thời gian rà soát, tổng hợp dữ liệu và lưu minh chứng thủ công (giả định A1, cần kiểm chứng thêm với BCN).<br>- Nguy cơ điểm danh hộ khi chia sẻ link Google Forms/QR từ xa (giả định cần kiểm chứng mức độ phổ biến ở GĐ2). | - Điểm danh trong phạm vi gần qua tín hiệu BLE trên điện thoại cá nhân.<br>- Quét mã QR dự phòng và hỗ trợ Ban chủ nhiệm ghi nhận thủ công khi thiết bị lỗi (US04, US08).<br>- Tự động lưu lịch sử theo buổi và xuất báo cáo CSV (US06, US07). | - Giúp thành viên điểm danh nhanh, không phải nhập lại thông tin cá nhân và biết ngay trạng thái xác nhận (đã đối chiếu từ nhu cầu khảo sát F2, F6).<br>- Kỳ vọng hỗ trợ xác nhận sự hiện diện tại phòng và giảm công sức tổng hợp báo cáo cuối kỳ cho Ban chủ nhiệm (giả định A3, A4, A5). |
| **Customer / User** | **Advantage** | **Metrics** |
| - Nhóm ưu tiên chính (người quyết định công cụ): Ban chủ nhiệm / Ban tổ chức CLB sinh viên (phụ trách buổi sinh hoạt dưới 30 thành viên).<br>- Người sử dụng trực tiếp: Sinh viên tham gia sinh hoạt CLB. | - Tận dụng trực tiếp điện thoại của Ban chủ nhiệm làm thiết bị phát BLE và điện thoại thành viên để quét, không tốn chi phí mua đầu đọc thẻ từ hay beacon riêng.<br>- Tín hiệu BLE gắn với khoảng cách vật lý tại phòng, không thể sao chép gửi qua tin nhắn như đường dẫn Google Forms; vẫn hoạt động khi phòng kín hoặc mạng yếu nhờ lưu tạm cục bộ. | - Tỷ lệ thành viên điểm danh thành công qua BLE trong buổi sinh hoạt (chỉ số kiểm chứng giả định A3).<br>- Tỷ lệ CLB/thành viên tiếp tục sử dụng ứng dụng qua các buổi sinh hoạt định kỳ (chỉ số kiểm chứng giả định A2).<br>- Thời gian hoàn tất điểm danh và thời gian Ban chủ nhiệm xuất xong báo cáo minh chứng (chỉ số kiểm chứng A1, A4). |
| **Channels** | **Costs** | **Revenue** |
| - Tiếp cận trực tiếp thông qua Ban chủ nhiệm các CLB sinh viên tại trường đại học (phù hợp với phát hiện F4: thành viên dùng khi CLB yêu cầu).<br>- Triển khai thử nghiệm trực tiếp tại các buổi sinh hoạt định kỳ của CLB và giới thiệu truyền miệng giữa các CLB. | - Chi phí hạ tầng máy chủ lưu trữ, cơ sở dữ liệu đám mây (Cloud/Backend API) và đồng bộ dữ liệu.<br>- Chi phí đăng ký tài khoản phát hành ứng dụng (Google Play / App Store). | - Miễn phí (Freemium) cho các CLB sinh viên quy mô nhỏ trong giai đoạn thử nghiệm và sử dụng cơ bản.<br>- Gói trả phí (Premium - giả định định hướng mở rộng): Thu phí theo kỳ đối với các CLB/Đoàn Hội quy mô lớn cần quản lý nhiều ban, xuất báo cáo tùy chỉnh theo mẫu riêng của trường và lưu trữ dữ liệu nhiều năm. |

## Mối liên hệ giữa các thành phần trong Business Canvas

1. **Problem → Customer/User → Channels:** Vấn đề nhập lại thông tin nhiều lần, khó kiểm soát điểm danh hộ và tốn công tổng hợp minh chứng diễn ra trực tiếp trong các buổi sinh hoạt CLB sinh viên, nơi Ban chủ nhiệm là người quản lý còn thành viên là người thực hiện. Kết quả khảo sát (F4) cho thấy thành viên chủ yếu sử dụng công cụ khi được CLB yêu cầu. Vì vậy, kênh tiếp cận phù hợp nhất là làm việc trực tiếp với Ban chủ nhiệm để áp dụng trong các buổi sinh hoạt định kỳ và giới thiệu truyền miệng giữa các CLB, thay vì quảng bá đại trà tới từng sinh viên lẻ.

2. **Solution → Advantage → Costs:** Giải pháp sử dụng BLE kết hợp mã QR dự phòng và ghi nhận thủ công trực tiếp trên điện thoại cá nhân. Lợi thế của cách tiếp cận này là biến điện thoại của Ban chủ nhiệm thành thiết bị phát tín hiệu mà không cần mua đầu đọc thẻ từ hay thiết bị beacon riêng, đồng thời hạn chế việc chia sẻ liên kết điểm danh từ xa. Nhờ tận dụng thiết bị sẵn có của người dùng, chi phí của dự án chỉ tập trung vào việc duy trì hạ tầng máy chủ lưu trữ, cơ sở dữ liệu đồng bộ và tài khoản phát hành ứng dụng.

3. **Value → Metrics → Revenue:** Giá trị hướng tới của sản phẩm là giúp sinh viên xác nhận có mặt nhanh mà không phải nhập lại thông tin, đồng thời giúp Ban chủ nhiệm giảm thời gian tổng hợp báo cáo cuối kỳ. Các giá trị này được đo lường trực tiếp qua tỷ lệ điểm danh thành công trong phiên, thời gian hoàn tất thao tác và mức độ duy trì sử dụng của CLB qua các buổi sinh hoạt. Do người dùng mục tiêu là các CLB sinh viên nhạy cảm về chi phí và còn ngại chuyển đổi công cụ (giả định A2), mô hình Freemium (miễn phí các tính năng cốt lõi trong MVP) được lựa chọn để giảm rào cản tiếp cận ban đầu; nguồn thu từ gói nâng cao chỉ đặt ra khi sản phẩm đã chứng minh được giá trị và mở rộng sang nhu cầu quản lý quy mô lớn.

# MVP Scope and Prioritization

## Mục tiêu chính của người dùng (Primary User Goals)

Phạm vi của MVP được thiết kế dựa trên 2 yêu cầu cốt lõi của ứng dụng:

- **Đối với sinh viên (Thành viên CLB):** Hoàn tất xác nhận tham gia buổi sinh hoạt một cách nhanh chóng, không cần gõ thông tin thủ công, nhận được phản hồi kết quả rõ ràng ngay lập tức và luôn có phương án dự phòng khi thiết bị gặp trục trặc kỹ thuật.
- **Đối với Ban tổ chức / Ban chủ nhiệm CLB:** Dễ dàng tạo, mở và kiểm soát thời gian điểm danh theo từng buổi; theo dõi được danh sách người tham gia trực tiếp mà không phải xử lý thủ công qua nhiều kênh rời rạc.

## Luồng giá trị cốt lõi

MVP tập trung vào luồng trải nghiệm chính:

1. Tạo buổi sinh hoạt.
2. Mở phiên và kích hoạt phát BLE.
3. Sinh viên quét BLE (hoặc quét QR dự phòng).
4. Sinh viên nhận phản hồi trạng thái điểm danh.
5. Đóng phiên và lưu lịch sử.

## Ma trận Tác động – Nỗ lực (Impact–Effort Matrix)

Nhóm sử dụng Ma trận Tác động – Nỗ lực để phân loại tính năng, đảm bảo cân đối giữa giá trị mang lại cho người dùng và tính khả thi của ứng dụng.

|  | **Low effort** | **High effort** |
|---|---|---|
| **Low impact** | - Tạo buổi sinh hoạt (thông tin cơ bản)<br>- Đăng nhập tài khoản | - Chống gian lận (1 thiết bị đăng nhập nhiều tài khoản cùng lúc) |
| **High impact** | - Mở và đóng phiên điểm danh<br>- Quét QR dự phòng<br>- Phản hồi trạng thái điểm danh<br>- Lưu và xem lịch sử điểm danh<br>- Ghi nhận điểm danh thủ công cho thành viên gặp sự cố thiết bị (có đánh dấu "thủ công") | - Điểm danh phạm vi gần bằng BLE<br>- Xuất báo cáo dạng Excel/CSV |

### Giải thích cơ sở phân loại và lựa chọn tính năng vào MVP

**Nhóm tính năng cốt lõi (High Impact / Low-to-High Effort):**

Các chức năng như *Mở/Đóng phiên*, *Điểm danh bằng BLE*, *Quét QR dự phòng*, *Ghi nhận thủ công (US08)* và *Thông báo trạng thái* được đưa vào MVP vì chúng trực tiếp hình thành nên luồng giá trị chính: xác nhận sự hiện diện thực tế trong phòng và đảm bảo mọi thành viên có mặt đều hoàn thành điểm danh mà không bị gián đoạn bởi trục trặc thiết bị. Tính năng *Xuất báo cáo CSV* và *Xem lịch sử* tuy tốn nỗ lực triển khai nhưng giải quyết trực tiếp nhu cầu lưu minh chứng của Ban chủ nhiệm.

**Nhóm tính năng nền tảng (Low Impact / Low Effort):**

*Tạo buổi sinh hoạt cơ bản* và *Đăng nhập tài khoản* tuy không trực tiếp tạo ra sự khác biệt cạnh tranh (Impact mang tính nghiệp vụ ở mức cơ bản), nhưng là điều kiện kỹ thuật tiên quyết để xác định danh tính sinh viên và ràng buộc phiên điểm danh, nên bắt buộc phải có trong MVP.

**Tính năng chủ động loại khỏi MVP (High Effort / Low-to-Medium Impact):**

Cơ chế *chống gian lận nâng cao* (như khóa định danh thiết bị để chống 1 máy đăng nhập nhiều tài khoản hộ nhau) đòi hỏi công sức kỹ thuật lớn và can thiệp sâu vào phần cứng. Do quy mô mục tiêu của MVP là các buổi sinh hoạt CLB nhỏ (dưới 30 người) có sự giám sát trực tiếp của Ban chủ nhiệm trong phòng, nhóm chủ động dời tính năng này sang các phiên bản sau để tập trung hoàn thiện trải nghiệm điểm danh cốt lõi.

### Các tính năng đề xuất

- Tạo buổi điểm danh.
- Mở và đóng phiên điểm danh.
- Điểm danh bằng BLE.
- Sử dụng mã QR dự phòng khi BLE gặp sự cố.
- Nhận thông báo kết quả điểm danh.
- Xem lịch sử điểm danh.
- Xuất báo cáo điểm danh.
- Ghi nhận điểm danh thủ công (dự phòng khi thành viên không dùng được ứng dụng).

**Các tính năng loại bỏ khỏi MVP:**

- Chống gian lận.

## Rủi ro lớn và giả định cần kiểm chứng (Major Risks & Unresolved Assumptions)

- **Rủi ro kỹ thuật BLE (Technical Feasibility):** Độ ổn định của tín hiệu BLE giữa các dòng thiết bị khác nhau (Android/iOS) và hiện tượng suy hao sóng do vật cản có thể gây trễ hoặc khó nhận diện.

  *Biện pháp kiểm soát trong MVP:* Tích hợp sẵn luồng mã QR dự phòng song song với BLE.

- **Giả định về rào cản chuyển đổi (Switching Barrier):** Người dùng có thể ngại tải thêm ứng dụng mới nếu lợi ích về mặt thời gian và sự tiện lợi chưa vượt trội hoàn toàn so với Google Forms/Zalo.

  *Kế hoạch kiểm chứng:* Đo đạc trực tiếp thời gian thực hiện qua ứng dụng so với thao tác mở link Form truyền thống trong các đợt thử nghiệm thực tế với sinh viên.

# Business Canvas

| **Problem** | **Solution** | **Value** |
|---|---|---|
| - Điểm danh hộ<br>- BCN tốn thời gian rà soát, tổng hợp dữ liệu | - Check-in trong phạm vi gần qua BLE<br>- Tích hợp xuất dữ liệu và báo cáo | - Đảm bảo người điểm danh phải có mặt tại phòng<br>- Thao tác nhanh gọn, không rườm rà |
| **Customer/User** | **Advantage** | **Metrics** |
| Ban chủ nhiệm, lớp trưởng, sinh viên | - Cơ chế xác nhận bằng BLE đảm bảo tính chính xác | - Tỉ lệ check-in thành công qua ứng dụng<br>- Thời gian hoàn thành ngắn |
| **Channels** | **Costs** | **Revenue** |
| - Trực tiếp tại các buổi sinh hoạt CLB<br>- Cổng thông tin hỗ trợ của trường<br>- Truyền miệng | - Chi phí duy trì hạ tầng Cloud/Server, Backend API và Database<br>- Chi phí tài khoản Developer Store | - Freemium: trong giai đoạn kiểm thử<br>- Premium: Phí đăng ký gói quản lý nhiều CLB, xuất báo cáo tùy chỉnh, lưu dữ liệu của nhiều kỳ |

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

| Impact | Low effort | High effort |
|---|---|---|
| **Low impact** | - Tạo buổi sinh hoạt (thông tin cơ bản)<br>- Đăng nhập tài khoản | - Chống gian lận (1 thiết bị đăng nhập nhiều tài khoản cùng lúc) |
| **High impact** | - Mở và đóng phiên điểm danh<br>- Quét QR dự phòng<br>- Phản hồi trạng thái điểm danh<br>- Lưu và xem lịch sử điểm danh | - Điểm danh phạm vi gần bằng BLE<br>- Xuất báo cáo dạng Excel/CSV |

### Các tính năng đề xuất

- Tạo buổi điểm danh.
- Mở và đóng phiên điểm danh.
- Điểm danh bằng BLE.
- Sử dụng mã QR dự phòng khi BLE gặp sự cố.
- Nhận thông báo kết quả điểm danh.
- Xem lịch sử điểm danh.
- Xuất báo cáo điểm danh.

**Các tính năng loại bỏ khỏi MVP:**

- Chống gian lận.

## Rủi ro lớn và giả định cần kiểm chứng (Major Risks & Unresolved Assumptions)

- **Rủi ro kỹ thuật BLE (Technical Feasibility):** Độ ổn định của tín hiệu BLE giữa các dòng thiết bị khác nhau (Android/iOS) và hiện tượng suy hao sóng do vật cản có thể gây trễ hoặc khó nhận diện.

  *Biện pháp kiểm soát trong MVP:* Tích hợp sẵn luồng mã QR dự phòng song song với BLE.

- **Giả định về rào cản chuyển đổi (Switching Barrier):** Người dùng có thể ngại tải thêm ứng dụng mới nếu lợi ích về mặt thời gian và sự tiện lợi chưa vượt trội hoàn toàn so với Google Forms/Zalo.

  *Kế hoạch kiểm chứng:* Đo đạc trực tiếp thời gian thực hiện qua ứng dụng so với thao tác mở link Form truyền thống trong các đợt thử nghiệm thực tế với sinh viên.

# User Stories

## Cơ sở xây dựng User Stories

Các User Stories được xây dựng dựa trên vấn đề của quy trình điểm danh hiện tại và hướng giải pháp của dự án. Ban tổ chức cần giảm thời gian ghi nhận, quản lý và tổng hợp dữ liệu điểm danh; sinh viên cần hoàn thành điểm danh thuận tiện khi tham gia buổi sinh hoạt.

Nhóm xác định các nhu cầu và giả định chính như sau:

- **Nhu cầu 1:** Ban tổ chức cần tạo và quản lý phiên điểm danh cho từng buổi sinh hoạt.
- **Nhu cầu 2:** Sinh viên cần điểm danh nhanh chóng khi có mặt tại địa điểm tổ chức.
- **Nhu cầu 3:** Người dùng cần biết việc điểm danh đã thành công hay chưa.
- **Nhu cầu 4:** Sinh viên vẫn cần phương án điểm danh thay thế khi BLE gặp sự cố.
- **Nhu cầu 5:** Ban tổ chức cần theo dõi lịch sử tham gia và tổng hợp dữ liệu để phục vụ báo cáo.

**Giả định cần kiểm chứng:** Người dùng sẵn sàng sử dụng ứng dụng riêng nếu ứng dụng mang lại lợi ích rõ ràng so với Google Forms hoặc mã QR hiện tại.

## Danh sách User Stories cho MVP

**US01 – Tạo buổi điểm danh**

Là ban tổ chức câu lạc bộ, tôi muốn tạo một buổi điểm danh cho buổi sinh hoạt, để có thể quản lý danh sách tham gia theo từng sự kiện.

*Chức năng MVP:* Tạo buổi điểm danh và lưu thông tin cơ bản của buổi sinh hoạt.

**US02 – Mở và đóng phiên điểm danh**

Là ban tổ chức câu lạc bộ, tôi muốn mở và đóng phiên điểm danh, để kiểm soát thời gian sinh viên có thể thực hiện điểm danh.

*Chức năng MVP:* Cho phép ban tổ chức bắt đầu và kết thúc phiên điểm danh, đồng thời kích hoạt hoặc dừng việc phát tín hiệu BLE trong phiên.

**US03 – Điểm danh bằng BLE**

Là sinh viên tham gia câu lạc bộ, tôi muốn điểm danh bằng cách để ứng dụng phát hiện tín hiệu BLE từ thiết bị của ban tổ chức, để có thể xác nhận sự tham gia mà không cần điền biểu mẫu thủ công.

*Chức năng MVP:* Quét và phát hiện tín hiệu BLE, kiểm tra điều kiện tín hiệu được thiết lập và ghi nhận kết quả điểm danh.

**US04 – Sử dụng mã QR khi BLE gặp sự cố**

Là sinh viên tham gia câu lạc bộ, tôi muốn có thể điểm danh bằng mã QR khi BLE không hoạt động ổn định, để vẫn có phương án thay thế khi thực hiện điểm danh.

*Chức năng MVP:* Cung cấp phương thức quét mã QR dự phòng cho phiên điểm danh.

**US05 – Nhận thông báo kết quả điểm danh**

Là sinh viên tham gia câu lạc bộ, tôi muốn nhận thông báo xác nhận sau khi điểm danh, để biết liệu thông tin tham gia của mình đã được ghi nhận thành công hay chưa.

*Chức năng MVP:* Hiển thị trạng thái điểm danh thành công hoặc thông báo lỗi và hướng xử lý phù hợp.

**US06 – Xem lịch sử điểm danh**

Là ban tổ chức câu lạc bộ, tôi muốn xem danh sách và lịch sử điểm danh của các buổi sinh hoạt, để theo dõi tình hình tham gia của thành viên mà không phải tổng hợp dữ liệu thủ công từ nhiều nguồn.

*Chức năng MVP:* Hiển thị danh sách điểm danh theo từng buổi và cho phép xem lại các bản ghi đã lưu.

**US07 – Xuất báo cáo điểm danh**

Là ban tổ chức câu lạc bộ, tôi muốn xuất dữ liệu điểm danh thành báo cáo, để thuận tiện tổng hợp minh chứng và lập báo cáo hoạt động cuối kỳ.

*Chức năng MVP:* Xuất danh sách điểm danh theo buổi sinh hoạt dưới định dạng phù hợp, chẳng hạn CSV.

## Truy xuất nguồn gốc User Stories

Bảng dưới đây thể hiện mối liên hệ giữa bằng chứng hoặc giả định, nhu cầu người dùng, yêu cầu sản phẩm, User Story và chức năng MVP tương ứng.

| **Bằng chứng / giả định** | **Nhu cầu người dùng** | **Yêu cầu sản phẩm** | **User Story** | **Chức năng MVP** |
|---|---|---|---|---|
| Quy trình hiện tại sử dụng Forms/QR và cần quản lý từng buổi | Ban tổ chức cần quản lý các buổi điểm danh | Cho phép tạo và quản lý phiên điểm danh | US01, US02 | Tạo, mở và đóng phiên |
| Giả định cần kiểm chứng: người dùng muốn điểm danh thuận tiện hơn | Sinh viên muốn giảm thao tác thủ công | Hỗ trợ điểm danh bằng BLE | US03 | Quét tín hiệu và ghi nhận điểm danh |
| Hướng thiết kế của dự án xác định QR là phương án dự phòng | Sinh viên cần phương án thay thế khi BLE gặp sự cố | Hỗ trợ điểm danh bằng QR | US04 | Quét mã QR |
| Nhu cầu người dùng cần biết trạng thái điểm danh | Sinh viên cần xác nhận kết quả thao tác | Hiển thị kết quả rõ ràng | US05 | Thông báo trạng thái điểm danh |
| Quy trình hiện tại cần tổng hợp dữ liệu thủ công | Ban tổ chức cần theo dõi lịch sử tham gia | Lưu và hiển thị bản ghi điểm danh | US06 | Xem lịch sử điểm danh |
| Nhu cầu lưu minh chứng và lập báo cáo cuối kỳ | Ban tổ chức cần tổng hợp dữ liệu thuận tiện | Cho phép xuất dữ liệu điểm danh | US07 | Xuất báo cáo CSV |

## Phạm vi ưu tiên của MVP

Nhóm ưu tiên phát triển các User Stories từ US01 đến US06 để hoàn thiện luồng điểm danh cơ bản: ban tổ chức tạo và mở phiên, sinh viên điểm danh bằng BLE hoặc QR, nhận kết quả, và ban tổ chức xem lại dữ liệu.

US07 được đưa vào phạm vi MVP nếu thời gian triển khai cho phép, vì chức năng xuất báo cáo hỗ trợ trực tiếp nhu cầu tổng hợp dữ liệu của ban tổ chức.

Các User Stories trên là yêu cầu đề xuất dựa trên vấn đề và hướng giải pháp của dự án. Nhóm cần tiếp tục đối chiếu với kết quả khảo sát/phỏng vấn thực tế để xác định mức độ ưu tiên cuối cùng, đặc biệt đối với giả định người dùng sẵn sàng cài đặt ứng dụng mới. Nhóm cũng cần kiểm thử BLE trước khi kết luận rằng phương thức này đáp ứng tốt nhu cầu điểm danh tại chỗ.
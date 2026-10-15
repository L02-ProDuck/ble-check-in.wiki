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


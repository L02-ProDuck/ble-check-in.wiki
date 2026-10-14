# Các giải pháp và phương án thay thế hiện có

## Phân tích chi tiết các giải pháp hiện có

| Giải pháp hiện có | Ưu điểm | Nhược điểm | Nhu cầu đã giải quyết | Lỗ hổng còn tồn tại |
| :--- | :--- | :--- | :--- | :--- |
| **1. Google Forms** | Miễn phí, cực kỳ phổ biến, không cần cài đặt ứng dụng. | Link bị chia sẻ ra ngoài tùy tiện; dễ dàng điểm danh hộ từ xa; sinh viên cần phải điền thông tin mỗi lần điểm danh, có thể gõ sai thông tin. | Thu thập form dữ liệu đầy đủ và chi tiết. | Không có xác thực hiện diện. |
| **2. Zalo / Group chat** | Tương tác nhanh trên nhóm chat. | Bình chọn không kiểm soát được ai có mặt; trôi tin nhắn, mất tin nhắn; không có định dạng xuất báo cáo. | Thông báo và tương tác nhanh trong nội bộ. | Không có xác thực hiện diện; Không tự động hóa báo cáo. |
| **3. Điểm danh gọi tên và ký giấy truyền thống** | Xác thực chính xác người tham gia. | Tốn rất nhiều thời gian; giấy tờ dễ thất lạc; phải gõ tay lại vào máy tính; dễ nhầm lẫn khi ký sai vị trí. | Xác nhận sự hiện diện chính xác. | Không thể mở rộng quy mô; lãng phí thời gian sinh hoạt CLB. |
| **4. Điểm danh bằng thẻ từ** | Độ chính xác cao. | Tốn thời gian xác nhận từng người; Không linh hoạt, phụ thuộc vào máy quét và thẻ từ, tốn chi phí. | Xác nhận sự hiện diện chính xác. | Lãng phí thời gian sinh hoạt. |
| **5. Điểm danh định vị GPS qua các ứng dụng tin nhắn (Zalo, Messenger)** | Bắt buộc thiết bị báo vị trí khi điểm danh. | Sai số GPS trong nhà lớn. | Điểm danh sự kiện ngoài trời, không gian rộng. | Kém tin cậy trong môi trường phòng học, phòng họp kín. |

---

> **Nhận xét tổng quan:** Từ bảng phân tích 5 giải pháp trên, các hình thức điểm danh hiện nay đều có sự đánh đổi giữa **sự tiện lợi** và **sự chính xác**:
>
> * **Tiện lợi nhưng thiếu xác thực (Google Forms, Zalo/Group chat):** Rất dễ triển khai, không tốn chi phí phần cứng và người dùng không cần cài đặt ứng dụng mới. Tuy nhiên, rào cản lớn nhất là *không có cơ chế ràng buộc không gian vật lý*. Dữ liệu định danh ảo (link form, poll bình chọn) dễ dàng bị gửi ra ngoài qua mạng Internet, dẫn đến tình trạng điểm danh hộ từ xa tràn lan. Đồng thời, khâu tổng hợp dữ liệu vẫn đòi hỏi phải xử lý thủ công (lọc trùng, sửa lỗi nhập MSSV sai).
> * **Xác thực chuẩn nhưng cồng kềnh, kém linh hoạt (Ký giấy/gọi tên, Thẻ từ):** Độ tin cậy về sự hiện diện vật lý rất cao vì kiểm soát trực tiếp tại chỗ. Dù vậy, phương pháp này gây tắc nghẽn luồng di chuyển và lãng phí thời gian sinh hoạt do phải xử lý tuần tự từng người. Điểm danh giấy tốn thêm nhiều giờ gõ lại dữ liệu lên máy tính, còn điểm danh thẻ từ tốn chi phí thiết bị đầu đọc chuyên dụng, hoàn toàn không phù hợp với tính cơ động của các buổi sinh hoạt CLB.
> * **Định vị bán tự động (Chia sẻ vị trí GPS qua Zalo/Messenger):** Cố gắng ràng buộc vị trí địa lý của thiết bị, nhưng sóng GPS bị suy hao mạnh bởi trần bê tông và tường nhà dẫn đến sai số lớn, chưa kể rủi ro bị qua mặt bằng các ứng dụng giả lập vị trí (Fake GPS).

---

## Bảng so sánh các giải pháp hiện có với phương án đề xuất "BLE Check-in"

| Tiêu chí | Google Form / Zalo / Messenger | Ký giấy / Gọi tên | Thẻ từ | GPS (Zalo, Messenger) | BLE Check-in (Phương án đề xuất) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Xác thực hiện diện** | **Không thể**<br>*(Dễ bị gửi link điểm danh hộ từ xa)* | **Rất cao**<br>*(Quan sát trực tiếp tại chỗ)* | **Rất cao**<br>*(Quẹt thẻ tại đầu đọc)* | **Thấp**<br>*(Sai số GPS trong nhà lớn, dễ fake GPS)* | **Cao**<br>*(Sóng BLE suy hao theo khoảng cách vật lý, client phải ở gần host mới quét được)* |
| **Tốc độ & Trải nghiệm người dùng** | **Chậm**<br>*(Phải gõ lại thông tin/MSSV từng lần; trôi tin nhắn)* | **Rất chậm**<br>*(Mất thời gian của buổi sinh hoạt)* | **Rất chậm**<br>*(Phải xếp hàng quẹt thẻ lần lượt từng người)* | **Nhanh**<br>*(Thao tác chia sẻ vị trí rườm rà, chờ load tọa độ)* | **Nhanh**<br>*(Quét tự động trong 3–5 giây, chỉ cần mở app khi bước vào phòng)* |
| **Khả năng tự động hóa báo cáo** | **Rườm rà**<br>*(BCN phải kiểm tra thông tin file Excel thu được hoặc tự thống kê)* | **Rườm rà**<br>*(Phải nhập liệu lại thủ công 100% lên máy tính)* | **Rườm rà**<br>*(Xuất log quẹt thẻ thô, cần phần mềm quản lý đi kèm)* | **Không hỗ trợ**<br>*(Không có định dạng xuất báo cáo chuẩn)* | **Nhanh**<br>*(Tự động tổng hợp và xuất file Excel chuẩn mẫu minh chứng điểm rèn luyện)* |
| **Chi phí & Thiết bị yêu cầu** | **Miễn phí**<br>*(Dùng máy cá nhân)* | **Thấp**<br>*(Chỉ cần giấy bút)* | **Rất cao**<br>*(Tốn chi phí đầu đọc và phôi thẻ từ)* | **Thấp**<br>*(Dùng smartphone có GPS)* | **Tối ưu**<br>*(Tận dụng 100% smartphone sẵn có, không mua thêm phần cứng chuyên dụng)* |
| **Khả năng hoạt động phòng kín / Offline** | Cần kết nối Internet liên tục | Không phụ thuộc mạng | Thường kết nối dây cục bộ | Mất sóng vệ tinh khi ở phòng kín | **Rất tốt**<br>*(Sóng BLE phát xuyên môi trường kín, hỗ trợ cache offline rồi sync sau)* |

---

## Giá trị cốt lõi rút ra cho bài toán của BLE Check-in

1. **Giải quyết đúng lỗ hổng cốt lõi (Core Gap):** BLE Check-in không cố gắng cạnh tranh về tính *"tiện không cần cài đặt"* của Google Form, mà định vị rõ ràng vào **rào cản xác thực vật lý**. Tín hiệu Bluetooth broadcast từ thiết bị host trong phòng không thể bị copy gửi qua tin nhắn như link web hay mã QR chụp lại màn hình.
2. **Loại bỏ chi phí phần cứng phụ trợ:** Thay vì phải đầu tư máy quẹt thẻ từ hay thiết bị beacon đắt tiền, giải pháp biến chính chiếc điện thoại của Ban chủ nhiệm (BCN) thành **BLE Host** và điện thoại của thành viên thành **Scanner**.
3. **Giá trị chuyển đổi kép (Dual-sided Value):**
   * **Với thành viên:** Trải nghiệm check-in nhanh gọn, không phải gõ lại họ tên / MSSV.
   * **Với Ban chủ nhiệm:** Giải phóng hoàn toàn công sức đối soát và xuất báo cáo.

> **Điểm khác biệt thực tế của sản phẩm:** 
> Sản phẩm sử dụng **Rào cản vật lý BLE**: Muốn check-in, điện thoại của bạn bắt buộc phải nhận được gói tin BLE phát ra từ máy host trong phòng với độ suy hao sóng nằm trong ngưỡng cho phép. Không thể chuyển tiếp sóng BLE qua chat như link hay ảnh QR. 
> 
> Đi kèm với đó là chức năng **Tự động lưu vết và xuất báo cáo** giúp giải quyết triệt để khâu tổng hợp minh chứng cho Ban chủ nhiệm.
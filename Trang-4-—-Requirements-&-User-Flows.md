# Critical User Flows

## Lựa chọn luồng

Nhóm mô tả ba luồng. Ba luồng này đi theo đúng luồng giá trị cốt lõi ở mục 2.9.2: tạo buổi, mở phiên và phát BLE, điểm danh, nhận phản hồi, đóng phiên và lưu lịch sử. Chúng cũng bao phủ toàn bộ User Stories trong mục 2.10:

| Luồng | Người dùng | User Stories | Bước trong 2.9.2 |
|---|---|---|---|
| Luồng 1 – Tạo và điều hành phiên điểm danh | Ban tổ chức | US01, US02 | 1, 2, 5 |
| Luồng 2 – Sinh viên điểm danh bằng BLE / QR dự phòng | Sinh viên | US03, US04, US05 | 3, 4 |
| Luồng 3 – Xem lịch sử và xuất báo cáo | Ban tổ chức | US06, US07 | Sau buổi sinh hoạt |

Luồng 1 và Luồng 2 diễn ra đồng thời trong buổi sinh hoạt. Sinh viên chỉ điểm danh được khi phiên ở Luồng 1 đang mở. Các sơ đồ chỉ mô tả logic sản phẩm và tương tác, chưa phải thiết kế giao diện.

**Điều kiện chung:** Người dùng đăng nhập tài khoản một lần, ở lần sử dụng đầu tiên. Nhờ đó ứng dụng biết danh tính người điểm danh và sinh viên không phải nhập lại họ tên/MSSV mỗi buổi (mục 2.6, 2.9.1).

## Luồng 1 – Ban tổ chức tạo và điều hành phiên điểm danh

**Người dùng chính:** Ban tổ chức câu lạc bộ

*Hình 2.11.1. Luồng tạo và điều hành phiên điểm danh*

**Giải thích luồng:**

- **Điểm bắt đầu:** Ban tổ chức mở ứng dụng trước giờ sinh hoạt.
- **Hành động chính:** Tạo buổi sinh hoạt, mở phiên, theo dõi danh sách điểm danh trực tiếp, đóng phiên.
- **Điểm quyết định 1:** Thông tin buổi sinh hoạt có hợp lệ không.
- **Điểm quyết định 2:** Thiết bị chủ có phát được BLE không. Nếu không phát được, phiên vẫn mở nhưng chỉ dùng mã QR, nên buổi sinh hoạt không bị gián đoạn.
- **Điểm quyết định 3:** Phiên kết thúc khi hết thời gian đã đặt hoặc khi ban tổ chức chủ động đóng.
- **Kết quả mong đợi:** Phiên được đóng. Từ đó tín hiệu BLE và mã QR không còn dùng được để điểm danh. Dữ liệu được lưu tự động, ban tổ chức không cần tổng hợp thủ công.
- **Ghi chú thiết kế:** Mã QR chỉ hiển thị trên màn hình thiết bị của ban tổ chức trong phòng và tự làm mới sau một khoảng thời gian ngắn. Cách này hạn chế việc chụp màn hình gửi cho người vắng mặt, đúng với lập luận ở mục 2.6. Trong lúc phát BLE, ứng dụng của ban tổ chức cần được giữ mở.

## Luồng 2 – Sinh viên điểm danh bằng BLE (QR dự phòng)

**Người dùng chính:** Sinh viên tham gia câu lạc bộ

*Hình 2.11.2. Luồng sinh viên điểm danh bằng BLE và QR dự phòng*

**Giải thích luồng:**

- **Điểm bắt đầu:** Sinh viên có mặt tại phòng sinh hoạt và mở ứng dụng trong lúc phiên đang mở (Luồng 1).
- **Hành động chính:** Cho phép Bluetooth, để ứng dụng tự quét BLE. Chỉ khi cần thì mới quét mã QR.
- **Điểm quyết định 1:** Bluetooth và quyền truy cập đã sẵn sàng chưa. Nếu sinh viên từ chối bật Bluetooth, ứng dụng chuyển thẳng sang QR.
- **Điểm quyết định 2:** Ứng dụng có phát hiện tín hiệu của phiên đang mở với cường độ (RSSI) đạt ngưỡng không. Đây là “rào cản vật lý” thể hiện giá trị cốt lõi của sản phẩm (mục 2.6).
- **Điểm quyết định 3:** Nếu BLE thất bại, sinh viên chọn lại gần rồi quét lại, chuyển sang QR dự phòng, hoặc hủy.
- **Điểm quyết định 4:** Mã QR có thuộc đúng phiên và còn hiệu lực không, để tránh ghi nhận ngoài phiên.
- **Điểm quyết định 5:** Hệ thống xác nhận bản ghi: phiên còn mở tại thời điểm quét và sinh viên chưa điểm danh trước đó.
- **Kết quả mong đợi:** Sinh viên nhận xác nhận rõ ràng gồm tên buổi, thời gian và phương thức (US05). Nếu thất bại, ứng dụng nêu nguyên nhân và hướng xử lý.
- **Nhánh thay thế / lỗi:** Bluetooth tắt, không có tín hiệu, ở quá xa, QR hết hạn, phiên đã đóng, điểm danh trùng, mất mạng. Khi mất mạng, bản ghi được lưu tạm và đồng bộ sau (mục 2.2, 2.6). Bản ghi này vẫn được kiểm tra theo thời điểm quét.

## Luồng 3 – Xem lịch sử và xuất báo cáo điểm danh

**Người dùng chính:** Ban tổ chức câu lạc bộ

*Hình 2.11.3. Luồng xem lịch sử và xuất báo cáo điểm danh*

**Giải thích luồng:**

- **Điểm bắt đầu:** Sau buổi sinh hoạt hoặc vào cuối kỳ, ban tổ chức truy cập lịch sử điểm danh.
- **Hành động chính:** Chọn buổi, xem danh sách, xuất tệp CSV.
- **Điểm quyết định 1:** Buổi được chọn đã có dữ liệu điểm danh chưa.
- **Điểm quyết định 2:** Ban tổ chức chỉ cần xem hay cần xuất báo cáo.
- **Điểm quyết định 3:** Tạo tệp có thành công không. Nếu lỗi, ban tổ chức có thể thử lại.
- **Kết quả mong đợi:** Ban tổ chức xem được danh sách tham gia theo từng buổi (US06) và có tệp CSV làm minh chứng (US07), không phải tổng hợp thủ công bằng Excel hay ảnh chụp.
- **Phạm vi MVP:** Chưa gồm chỉnh sửa bản ghi hay thống kê nâng cao. Nhánh xuất CSV (US07) được triển khai nếu thời gian cho phép (mục 2.10.4).

## Tổng kết các luồng

| Tiêu chí | Luồng 1: Điều hành phiên | Luồng 2: Điểm danh | Luồng 3: Quản lý dữ liệu |
|---|---|---|---|
| Người dùng chính | Ban tổ chức | Sinh viên | Ban tổ chức |
| Điểm bắt đầu | Mở ứng dụng trước buổi sinh hoạt | Có mặt tại phòng, mở ứng dụng | Mở mục Lịch sử điểm danh |
| Giá trị cốt lõi | Kiểm soát thời gian điểm danh, phát BLE thay vì gửi link | Xác nhận hiện diện gần qua BLE, không nhập tay | Giảm công tổng hợp và lưu minh chứng thủ công |
| Nhánh thay thế / lỗi | Không phát được BLE → phiên chỉ dùng QR | Bluetooth tắt, không có tín hiệu, RSSI yếu, QR hết hạn, trùng, mất mạng | Chưa có dữ liệu, xuất tệp thất bại |
| Kết quả cuối | Phiên đóng, dữ liệu được lưu | Điểm danh được xác nhận hoặc thông báo nguyên nhân thất bại | Xem được lịch sử, có tệp CSV |
| User Stories | US01, US02 | US03, US04, US05 | US06, US07 |
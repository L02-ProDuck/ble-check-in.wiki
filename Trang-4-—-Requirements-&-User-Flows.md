# User Stories

## Cơ sở xây dựng User Stories

Các User Stories được xây dựng dựa trên vấn đề của quy trình điểm danh hiện tại và hướng giải pháp của dự án. Ban tổ chức cần giảm thời gian ghi nhận, quản lý và tổng hợp dữ liệu điểm danh; sinh viên cần hoàn thành điểm danh thuận tiện khi tham gia buổi sinh hoạt.

Nhóm xác định các nhu cầu và giả định chính như sau:

- **Nhu cầu 1:** Ban tổ chức cần tạo và quản lý phiên điểm danh cho từng buổi sinh hoạt.
- **Nhu cầu 2:** Sinh viên cần điểm danh nhanh chóng khi có mặt tại địa điểm tổ chức.
- **Nhu cầu 3:** Người dùng cần biết việc điểm danh đã thành công hay chưa.
- **Nhu cầu 4:** Sinh viên vẫn cần phương án điểm danh thay thế khi BLE gặp sự cố.
- **Nhu cầu 5:** Ban tổ chức cần theo dõi lịch sử tham gia và tổng hợp dữ liệu để phục vụ báo cáo.
- **Nhu cầu 6:** Ban tổ chức cần cách ghi nhận trực tiếp cho thành viên có mặt tại buổi sinh hoạt nhưng không thể sử dụng ứng dụng hoặc thiết bị gặp sự cố (căn cứ từ phát hiện F5 ở mục 2.5 và quyết định Revise ở mục 2.7.1).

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

**US08 – Ghi nhận điểm danh thủ công**

Là ban tổ chức câu lạc bộ, tôi muốn thêm thủ công một thành viên vào phiên điểm danh đang mở khi thiết bị của họ không sử dụng được ứng dụng, để đảm bảo mọi thành viên có mặt thực tế đều được ghi nhận đầy đủ mà vẫn phân biệt rõ với các lượt điểm danh tự động.

*Chức năng MVP:* Cho phép ban tổ chức nhập/chọn thông tin thành viên để ghi nhận trực tiếp vào phiên đang mở và tự động gắn nhãn *"thủ công"* cho bản ghi này trong danh sách lịch sử cũng như báo cáo xuất ra.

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
| 1/3 người khảo sát gặp hạn chế thiết bị không dùng được ứng dụng (F5, mục 2.7.1) | Ban tổ chức cần ghi nhận cho thành viên có mặt nhưng lỗi thiết bị | Cho phép ghi nhận thủ công và phân biệt với lượt tự động | US08 | Ghi nhận điểm danh thủ công (gắn nhãn "thủ công") |

## Phạm vi ưu tiên của MVP

Nhóm ưu tiên phát triển các User Stories từ US01 đến US06 để hoàn thiện luồng điểm danh cơ bản: ban tổ chức tạo và mở phiên, sinh viên điểm danh bằng BLE hoặc QR, nhận kết quả, và ban tổ chức xem lại dữ liệu.

US07 được đưa vào phạm vi MVP nếu thời gian triển khai cho phép, vì chức năng xuất báo cáo hỗ trợ trực tiếp nhu cầu tổng hợp dữ liệu của ban tổ chức.

Các User Stories trên là yêu cầu đề xuất dựa trên vấn đề và hướng giải pháp của dự án. Nhóm cần tiếp tục đối chiếu với kết quả khảo sát/phỏng vấn thực tế để xác định mức độ ưu tiên cuối cùng, đặc biệt đối với giả định người dùng sẵn sàng cài đặt ứng dụng mới. Nhóm cũng cần kiểm thử BLE trước khi kết luận rằng phương thức này đáp ứng tốt nhu cầu điểm danh tại chỗ.

# Critical User Flows

## Lựa chọn luồng

Nhóm mô tả ba luồng. Ba luồng này đi theo đúng luồng giá trị cốt lõi ở mục 2.9.2: tạo buổi, mở phiên và phát BLE, điểm danh, nhận phản hồi, đóng phiên và lưu lịch sử. Chúng cũng bao phủ toàn bộ User Stories trong mục 2.10:

| **Luồng** | **Người dùng** | **User Stories** | **Bước trong 2.9.2** |
|---|---|---|---|
| Luồng 1 – Tạo và điều hành phiên điểm danh | Ban tổ chức | US01, US02, US08 | 1, 2, 5 |
| Luồng 2 – Sinh viên điểm danh bằng BLE / QR dự phòng | Sinh viên | US03, US04, US05 | 3, 4 |
| Luồng 3 – Xem lịch sử và xuất báo cáo | Ban tổ chức | US06, US07 | Sau buổi sinh hoạt |

Luồng 1 và Luồng 2 diễn ra đồng thời trong buổi sinh hoạt. Sinh viên chỉ điểm danh được khi phiên ở Luồng 1 đang mở. Các sơ đồ chỉ mô tả logic sản phẩm và tương tác, chưa phải thiết kế giao diện.

**Điều kiện chung:** Người dùng đăng nhập tài khoản một lần, ở lần sử dụng đầu tiên. Nhờ đó ứng dụng biết danh tính người điểm danh và sinh viên không phải nhập lại họ tên/MSSV mỗi buổi (mục 2.6, 2.9.1).

## Luồng 1 – Ban tổ chức tạo và điều hành phiên điểm danh

**Người dùng chính:** Ban tổ chức câu lạc bộ

*Hình 2.11.1. Luồng tạo và điều hành phiên điểm danh*

**Giải thích luồng:**

- **Điểm bắt đầu:** Ban tổ chức mở ứng dụng trước giờ sinh hoạt.
- **Hành động chính:** Tạo buổi sinh hoạt, mở phiên, theo dõi danh sách điểm danh trực tiếp, hỗ trợ ghi nhận thủ công cho thành viên gặp sự cố thiết bị và đóng phiên.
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
- **Điểm quyết định 3:** Nếu BLE thất bại, sinh viên chọn lại gần rồi quét lại, chuyển sang QR dự phòng hoặc hủy.
- **Điểm quyết định 4:** Mã QR có thuộc đúng phiên và còn hiệu lực không, để tránh ghi nhận ngoài phiên.
- **Điểm quyết định 5:** Hệ thống xác nhận bản ghi: phiên còn mở tại thời điểm quét và sinh viên chưa điểm danh trước đó.
- **Kết quả mong đợi:** Sinh viên nhận xác nhận rõ ràng gồm tên buổi, thời gian và phương thức (US05). Nếu thất bại, ứng dụng nêu nguyên nhân và hướng xử lý.
- **Nhánh thay thế / lỗi:** Bluetooth tắt, không có tín hiệu, ở quá xa, QR hết hạn, phiên đã đóng, điểm danh trùng hoặc mất mạng. Trường hợp thành viên hoàn toàn không thể sử dụng ứng dụng do thiết bị không tương thích, thành viên báo trực tiếp với ban tổ chức tại phòng để được ghi nhận thủ công vào phiên thay vì bị bỏ sót.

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

| **Tiêu chí** | **Luồng 1: Điều hành phiên** | **Luồng 2: Điểm danh** | **Luồng 3: Quản lý dữ liệu** |
|---|---|---|---|
| **Người dùng chính** | Ban tổ chức | Sinh viên | Ban tổ chức |
| **Điểm bắt đầu** | Mở ứng dụng trước buổi sinh hoạt | Có mặt tại phòng, mở ứng dụng | Mở mục Lịch sử điểm danh |
| **Giá trị cốt lõi** | Kiểm soát thời gian điểm danh, phát BLE thay vì gửi link | Xác nhận hiện diện gần qua BLE, không nhập tay | Giảm công tổng hợp và lưu minh chứng thủ công |
| **Nhánh thay thế / lỗi** | Không phát được BLE → phiên chỉ dùng QR | Bluetooth tắt, không có tín hiệu, RSSI yếu, QR hết hạn, trùng, mất mạng | Chưa có dữ liệu, xuất tệp thất bại |
| **Kết quả cuối** | Phiên đóng, dữ liệu được lưu | Điểm danh được xác nhận hoặc thông báo nguyên nhân thất bại | Xem được lịch sử, có tệp CSV |
| **User Stories** | US01, US02, US08 | US03, US04, US05 | US06, US07 |
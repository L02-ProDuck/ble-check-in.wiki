# Định hướng dự án (Project Direction)
## Vấn đề cần giải quyết
Hiện nay, các câu lạc bộ sinh viên tại trường đại học thường sử dụng Google Forms, mã QR hoặc đường dẫn để điểm danh thành viên trong các buổi sinh hoạt. Tuy nhiên, những phương pháp này chưa xác minh hiệu quả việc thành viên có thực sự hiện diện tại địa điểm tổ chức hay không, dẫn đến nguy cơ điểm danh hộ. Ngoài ra, ban tổ chức phải tổng hợp dữ liệu điểm danh và lưu lại hình ảnh minh chứng thủ công bằng Excel hoặc ảnh chụp để phục vụ báo cáo cuối kỳ, gây mất thời gian và khó theo dõi lịch sử tham gia.
---
## Người dùng mục tiêu
Dự án hướng đến hai nhóm người dùng chính:
* **Ban tổ chức câu lạc bộ**: Tạo và quản lý buổi điểm danh, theo dõi danh sách thành viên tham gia và tổng hợp lịch sử điểm danh.
* **Sinh viên tham gia câu lạc bộ**: Thực hiện điểm danh nhanh chóng khi có mặt tại buổi sinh hoạt.
Trong đó, ban tổ chức là nhóm người dùng được ưu tiên vì thường chịu trách nhiệm quản lý và tổng hợp dữ liệu điểm danh.
---
## Bối cảnh xảy ra vấn đề
Vấn đề xuất hiện trong các buổi sinh hoạt định kỳ hằng tuần của câu lạc bộ sinh viên tại trường đại học, với quy mô dưới 30 thành viên mỗi buổi. Ban tổ chức cần ghi nhận sự tham gia của thành viên và lưu trữ dữ liệu để phục vụ công tác quản lý cũng như báo cáo hoạt động.
Cách người dùng giải quyết vấn đề hiện tại
Các câu lạc bộ thường sử dụng Google Forms, mã QR hoặc đường dẫn để thu thập thông tin điểm danh. Sau buổi sinh hoạt, ban tổ chức có thể phải kiểm tra, tổng hợp dữ liệu vào Excel và lưu ảnh chụp làm minh chứng. Những cách này tương đối dễ triển khai nhưng chưa đảm bảo thành viên thực sự có mặt tại địa điểm điểm danh và vẫn tạo thêm công việc quản lý thủ công.
---
## Hướng giải pháp đề xuất
Nhóm đề xuất xây dựng ứng dụng di động điểm danh dựa trên công nghệ Bluetooth Low Energy (BLE). Khi ban tổ chức mở phiên điểm danh, thiết bị chủ sẽ phát tín hiệu BLE để ứng dụng trên điện thoại sinh viên phát hiện và ghi nhận điểm danh khi đáp ứng điều kiện khoảng cách tín hiệu được thiết lập. Mã QR được sử dụng làm phương án dự phòng khi BLE không hoạt động ổn định.
Ứng dụng cũng hỗ trợ lưu trữ lịch sử điểm danh để ban tổ chức dễ dàng theo dõi và tổng hợp dữ liệu. Dự án tập trung vào việc cải thiện khả năng ghi nhận sự hiện diện và giảm công việc quản lý thủ công; hiệu quả thực tế của BLE trong việc hạn chế điểm danh hộ sẽ cần được kiểm chứng.

# Lý do lựa chọn nền tảng di động (Mobile Product Rationale)
---
## Nhiệm vụ và bối cảnh sử dụng
Ứng dụng được thiết kế để hỗ trợ sinh viên điểm danh và ban tổ chức quản lý việc tham gia các buổi sinh hoạt câu lạc bộ. Hoạt động điểm danh diễn ra trực tiếp tại địa điểm tổ chức, nơi sinh viên sử dụng điện thoại cá nhân để xác nhận sự hiện diện. Vì vậy, nền tảng di động phù hợp với bối cảnh sử dụng thực tế, cho phép người dùng thực hiện điểm danh ngay tại buổi sinh hoạt mà không cần sử dụng máy tính hoặc thiết bị riêng do câu lạc bộ cung cấp.
---
## Lợi ích của nền tảng di động
Việc phát triển ứng dụng di động mang lại một số lợi ích phù hợp với nghiệp vụ điểm danh:
* Tận dụng Bluetooth: Điện thoại có thể sử dụng Bluetooth Low Energy (BLE) để phát hiện tín hiệu từ thiết bị của ban tổ chức. Đây là khả năng quan trọng nhất giúp ứng dụng hỗ trợ điểm danh dựa trên sự hiện diện gần về mặt vật lý.
* Sử dụng thiết bị cá nhân: Sinh viên có thể điểm danh bằng điện thoại đang sử dụng hằng ngày, giảm nhu cầu chuẩn bị thiết bị bổ sung.
* Tương tác nhanh tại địa điểm: Quy trình mở ứng dụng, phát hiện tín hiệu BLE và xác nhận điểm danh có thể được thực hiện trong thời gian ngắn, phù hợp với hoạt động sinh hoạt định kỳ.
* Hỗ trợ camera: Nếu BLE gặp sự cố hoặc không hoạt động ổn định, ứng dụng có thể sử dụng camera để quét mã QR làm phương án dự phòng.
* Lưu trữ và đồng bộ dữ liệu: Ứng dụng có thể lưu thông tin điểm danh và đồng bộ với hệ thống khi có kết nối mạng, giúp ban tổ chức theo dõi lịch sử tham gia và tổng hợp báo cáo.
---
## Hạn chế của nền tảng di động
Giải pháp cũng có một số hạn chế cần được xem xét. Khả năng phát hiện BLE và chất lượng tín hiệu có thể khác nhau giữa các thiết bị, đồng thời bị ảnh hưởng bởi vật cản, môi trường và khoảng cách. Vì vậy, cường độ tín hiệu BLE không thể xác định chính xác tuyệt đối vị trí của người dùng hoặc đảm bảo loại bỏ hoàn toàn hành vi điểm danh hộ.
Ngoài ra, ứng dụng cần quyền truy cập Bluetooth và camera khi sử dụng chức năng tương ứng. Các phiên bản hệ điều hành và chính sách cấp quyền khác nhau có thể ảnh hưởng đến trải nghiệm sử dụng. Khả năng điểm danh khi không có kết nối mạng cũng phụ thuộc vào thiết kế lưu trữ cục bộ và cơ chế đồng bộ dữ liệu của ứng dụng.
---
## So sánh với các nền tảng khác
Một trang web có thể đáp ứng các chức năng tạo phiên điểm danh, quản lý danh sách và xuất báo cáo. Tuy nhiên, việc sử dụng BLE để phát hiện thiết bị ở gần có thể phức tạp hơn trên web do sự khác biệt về hỗ trợ trình duyệt, hệ điều hành và quyền truy cập phần cứng. Một ứng dụng di động chuyên dụng phù hợp hơn với chức năng điểm danh trực tiếp bằng BLE và quét QR trên điện thoại.
Dù vậy, web vẫn có thể là lựa chọn phù hợp cho các chức năng quản trị cần xem dữ liệu trên màn hình lớn. Trong phạm vi dự án, ứng dụng di động được ưu tiên cho quy trình điểm danh tại chỗ, còn việc xây dựng giao diện web quản trị riêng chưa phải là yêu cầu bắt buộc của phiên bản MVP.
---
## Kết luận
Nền tảng di động được lựa chọn vì phù hợp trực tiếp với bối cảnh điểm danh tại địa điểm tổ chức và cho phép tận dụng Bluetooth cùng camera trên điện thoại cá nhân. Giá trị chính của ứng dụng không chỉ nằm ở việc chuyển quy trình điểm danh lên điện thoại, mà ở khả năng sử dụng BLE để hỗ trợ xác nhận sự hiện diện gần và giảm thao tác quản lý thủ công. Tuy nhiên, độ tin cậy của BLE và tính thuận tiện của quy trình cần được kiểm thử trong môi trường sinh hoạt câu lạc bộ thực tế.

# Các giả định quan trọng (Critical Assumptions)

## Các giả định quan trọng của dự án

Dự án BLE Check-in hướng đến việc hỗ trợ các câu lạc bộ sinh viên điểm danh trực tiếp thông qua Bluetooth Low Energy (BLE), kết hợp mã QR làm phương án dự phòng. Ý tưởng này dựa trên một số giả định về nhu cầu người dùng, mức độ chấp nhận ứng dụng và tính khả thi của công nghệ. Nếu các giả định này không đúng, nhóm có thể cần điều chỉnh chức năng hoặc hướng phát triển sản phẩm.

Các giả định quan trọng bao gồm:

| Mã | Giả định | Tầm quan trọng |
| :--- | :--- | :--- |
| **A1** | Ban tổ chức câu lạc bộ gặp khó khăn khi tổng hợp dữ liệu điểm danh và lưu minh chứng bằng các công cụ hiện tại như Google Forms, mã QR và Excel. | Nếu quy trình hiện tại không gây nhiều khó khăn, giá trị mà ứng dụng mang lại có thể không đủ lớn để thuyết phục người dùng chuyển đổi. |
| **A2** | Sinh viên và ban tổ chức sẵn sàng cài đặt, sử dụng một ứng dụng mới thay vì tiếp tục sử dụng Google Forms hoặc mã QR. | Nếu người dùng không muốn cài ứng dụng, khả năng tiếp cận và mức độ sử dụng sản phẩm sẽ bị hạn chế, ngay cả khi công nghệ hoạt động tốt. |
| **A3** | BLE có thể phát hiện thiết bị ở gần đủ ổn định trong môi trường sinh hoạt câu lạc bộ để hỗ trợ quy trình điểm danh. | Nếu tín hiệu không ổn định, người dùng có thể bị ghi nhận sai hoặc không thể điểm danh, làm giảm độ tin cậy của ứng dụng. |
| **A4** | Sử dụng BLE kết hợp với mã QR dự phòng có thể giúp quy trình điểm danh thuận tiện hơn so với cách làm hiện tại. | Nếu quy trình mới không tiết kiệm thời gian hoặc tạo thêm thao tác, người dùng có thể không thấy lý do để thay đổi. |
| **A5** | Lịch sử điểm danh được lưu trữ và tổng hợp tập trung sẽ giúp ban tổ chức quản lý thành viên và lập báo cáo thuận tiện hơn. | Nếu quy trình mới không tiết kiệm thời gian hoặc tạo thêm thao tác, người dùng có thể không thấy lý do để thay đổi. |

> **Lưu ý:** Những nội dung trên là các giả định cần kiểm chứng, không phải kết luận đã được xác nhận. Nhóm đã thực hiện khảo sát/phỏng vấn và có kết quả, nhưng cần sử dụng dữ liệu thực tế thu được để xác định giả định nào đã có bằng chứng hỗ trợ, giả định nào vẫn còn chưa chắc chắn. Do chưa trình bày số liệu khảo sát cụ thể trong mục này, nhóm chưa đưa ra kết luận định lượng về mức độ đồng ý hoặc nhu cầu của người dùng.

---

## Giả định ưu tiên kiểm chứng

Nhóm lựa chọn giả định **A2** làm giả định ưu tiên kiểm chứng:

> *"Ban tổ chức và sinh viên tại các câu lạc bộ đại học sẵn sàng cài đặt và sử dụng một ứng dụng điểm danh riêng nếu ứng dụng hỗ trợ điểm danh bằng BLE và giúp giảm công việc quản lý so với quy trình Google Forms hoặc mã QR hiện tại."*

Đây là giả định quan trọng vì mức độ chấp nhận của người dùng ảnh hưởng trực tiếp đến khả năng sử dụng thực tế của sản phẩm. Mặc dù ứng dụng có thể cung cấp chức năng điểm danh bằng BLE, người dùng vẫn có thể không muốn cài đặt thêm ứng dụng nếu phương pháp hiện tại đã đủ thuận tiện. Trong trường hợp đó, việc tiếp tục phát triển một ứng dụng riêng có thể không mang lại giá trị tương xứng với chi phí phát triển và yêu cầu người dùng thay đổi thói quen.

Giả định này cũng chưa thể được xác nhận chỉ bằng việc hỏi người dùng liệu họ có thích ý tưởng hay không. Nhóm cần tìm hiểu mức độ sẵn sàng sử dụng trong bối cảnh thực tế, đặc biệt là việc cài đặt ứng dụng, thực hiện điểm danh và so sánh trải nghiệm với phương pháp hiện tại.

---

## Kế hoạch kiểm chứng giả định

Nhóm dự kiến kết hợp hai phương pháp kiểm chứng:

1. **Khảo sát và phỏng vấn người dùng**
   - Tìm hiểu mức độ hài lòng của sinh viên và ban tổ chức đối với quy trình điểm danh hiện tại.
   - Xác định những bất tiện thường gặp khi sử dụng Google Forms, mã QR và Excel.
   - Hỏi người tham gia về mức độ sẵn sàng cài đặt ứng dụng mới và những điều kiện cần thiết để họ chấp nhận sử dụng.
   - *Ưu tiên tìm hiểu ý kiến của ban tổ chức vì đây là nhóm chịu trách nhiệm quản lý dữ liệu và tổng hợp báo cáo.*

2. **Thử nghiệm nguyên mẫu BLE**
   - Tạo một phiên điểm danh thử nghiệm tại phòng sinh hoạt câu lạc bộ.
   - Yêu cầu người tham gia thực hiện điểm danh bằng BLE và sử dụng mã QR khi cần.
   - Ghi nhận tỷ lệ điểm danh thành công, các trường hợp không phát hiện được tín hiệu, thời gian hoàn thành và những khó khăn trong quá trình sử dụng.
   - Thu thập phản hồi sau thử nghiệm để so sánh trải nghiệm với quy trình điểm danh hiện tại.

---

## Tiêu chí đánh giá và ảnh hưởng đến quyết định sản phẩm

Nhóm sẽ đánh giá kết quả dựa trên mức độ sẵn sàng sử dụng ứng dụng, các trở ngại khi cài đặt và thao tác, phản hồi của ban tổ chức, cùng kết quả thử nghiệm BLE.

* **Trường hợp thuận lợi:** Nếu người dùng sẵn sàng sử dụng ứng dụng và thử nghiệm cho thấy quy trình điểm danh thuận tiện, nhóm có thể tiếp tục phát triển BLE làm phương thức chính và QR làm phương án dự phòng.
* **Trường hợp từ chối ứng dụng:** Nếu phần lớn người dùng không muốn cài đặt ứng dụng riêng dù nhận thấy lợi ích của việc quản lý điểm danh, nhóm cần xem xét lại hướng tiếp cận, chẳng hạn ưu tiên một giải pháp web hoặc tích hợp quy trình điểm danh vào công cụ hiện có.
* **Trường hợp kỹ thuật chưa ổn định:** Nếu người dùng chấp nhận ứng dụng nhưng BLE hoạt động thiếu ổn định, nhóm cần điều chỉnh cách xác nhận điểm danh hoặc tăng vai trò của mã QR.

Như vậy, việc kiểm chứng giả định A2 giúp nhóm đánh giá liệu ứng dụng di động riêng có thực sự phù hợp với nhu cầu của người dùng trước khi đầu tư sâu hơn vào phát triển sản phẩm.
```eof

# Trang 5 — Product Refinement & Design System

Tài liệu này tổng hợp những phần nhóm điều chỉnh so với Assignment 1, cách ánh xạ MVP sang bản thiết kế Figma, các trạng thái tương tác và Design System dùng cho Assignment 2.

---

## 1. Rà soát sản phẩm và các thay đổi từ Assignment 1

### 1.1 Bài toán, người dùng và giá trị cốt lõi
- **Vấn đề:** Trong các buổi sinh hoạt CLB dưới 30 thành viên, điểm danh bằng Google Forms, link hoặc giấy khiến sinh viên phải nhập lại thông tin cá nhân nhiều lần và không rõ đã ghi nhận chưa, còn ban tổ chức mất thời gian kiểm tra và ghép danh sách làm minh chứng cuối kỳ.
- **Người dùng mục tiêu:**
  1. **Ban tổ chức / Chủ nhiệm CLB (ưu tiên chính):** tạo buổi, mở/đóng phiên, phát BLE, ghi nhận thủ công cho người gặp lỗi thiết bị, theo dõi danh sách và xuất CSV.
  2. **Sinh viên tham gia CLB:** điểm danh tại chỗ bằng BLE (hoặc QR dự phòng) mà không phải nhập tay, thấy kết quả rõ ràng và xem lại các buổi mình đã đi.
- **Tuyên bố giá trị (UVP):** *"Bluetooth trước, QR khi cần — không nhập lại thông tin cá nhân, xác nhận rõ kết quả tại chỗ và xuất nhanh danh sách CSV cho ban tổ chức."*

### 1.2 Những thay đổi từ Assignment 1 sang Assignment 2 (Change Log)

| Hạng mục | Ở Assignment 1 | Cập nhật ở Assignment 2 | Lý do thay đổi |
| --- | --- | --- | --- |
| **Lịch sử điểm danh của sinh viên (`S10`, `S10E`, `S10B`, `S10Q`)** | Mục 7.1 để ở backlog chờ kiểm chứng vì mới có 1 ý kiến khảo sát nêu ra. | Đưa vào luồng chính trên Figma (`S10`) và trong bản thử nghiệm app (`HistoryScreen`). | Khảo sát GĐ1 (F2) cho thấy sinh viên thường không biết mình đã điểm danh thành công chưa. Dữ liệu điểm danh vốn đã lưu theo buổi, nên hiển thị lại cho sinh viên tự kiểm tra không làm tăng nhiều công sức triển khai. |
| **Ghi nhận thủ công có nhãn (`US08`)** | Đề xuất bổ sung ở mục 7.1 báo cáo AS1, nhưng trên GitHub Issues mới tạo `#14–#42` cho `US01–US07`. | Thiết kế đủ 6 màn hình (`O08`, `O08C`, `O08D`, `O08N`, `O08DH`, `O08M`) và đưa vào kịch bản test `T3`. | Khảo sát F5 có `1/3` người gặp hạn chế thiết bị. Cần cho ban tổ chức nhập thay ngay trong phiên đang mở và gắn nhãn *"Thủ công"* để tách với lượt tự động. |
| **Trạng thái mất mạng (`S07N`)** | Mới nêu ở nhánh lỗi Luồng 2 (mục 11.2) và bảng so sánh mục 6. | Tách thành màn hình riêng `S07N · Không có kết nối mạng` trong luồng `P4` và viết hàng đợi lưu tạm (`offlineQueue`) trong bản thử nghiệm app. | Phòng học hoặc hội trường kín hay yếu sóng Wi-Fi/4G, cần báo rõ cho người dùng biết dữ liệu được giữ lại thay vì báo lỗi chung chung. |
| **Tạo / tham gia CLB bằng mã (`CreateJoinClub`)** | Chưa nằm trong `US01–US08` ở AS1. | Có trong bản code thử nghiệm (`mobile/`) và được nhắc trên Landing Page để phục vụ chạy thật ở AS3; **chưa đưa vào prototype Figma AS2**. | Để giữ prototype Figma tập trung vào vòng lặp điểm danh cốt lõi (tạo phiên -> điểm danh -> đóng phiên -> xuất CSV) đúng tinh thần tinh gọn scope của AS2. |
| **Thanh điều hướng của Ban tổ chức** | Chưa thiết kế giao diện ở AS1. | Figma tách 4 tab cho ban tổ chức (`Tổng quan`, `Phiên`, `Lịch sử`, `Cá nhân`), còn bản code thử nghiệm Expo hiện đang gộp 3 tab chung và đặt phần quản lý trong màn `Chi tiết CLB`. | Trên Figma nhóm ưu tiên tách 4 tab để ban tổ chức thao tác nhanh lúc đứng lớp; đến Assignment 3 nhóm sẽ chốt thống nhất một kiểu điều hướng duy nhất khi hoàn thiện app. |
| **Tên, slogan và tuyên bố tốc độ** | AS1 mục 7.2 bỏ con số *"3–5 giây"* chưa đo được; bìa Figma ban đầu thử dòng *"Có mặt. Kết nối. Điểm danh."* | Thống nhất một slogan trên Figma, Behance và Landing Page: *"Một lần chạm. Một lần có mặt."* Trên Landing Page chỉnh mục lợi ích *"Nhanh hơn"* thành *"Ít thao tác hơn"*. | Giữ cùng một nhận diện giữa các sản phẩm nộp và tránh đưa ra cam kết thời gian cụ thể khi chưa đo trên máy thật. |
| **Kế hoạch kiểm chứng GĐ2 & GĐ3 từ AS1** | Còn ở trạng thái *"Chưa thực hiện"* trong báo cáo AS1. | **Cả GĐ2 (phỏng vấn ban tổ chức CLB) và GĐ3 (đo BLE trên 2 máy thật) đến nay vẫn chưa thực hiện.** Nhóm giữ QR dự phòng (`O07`) và ghi nhận thủ công (`O08`) trong thiết kế, đồng thời dời GĐ2 và GĐ3 sang đầu Assignment 3. | Ở Assignment 2 nhóm tập trung hoàn thiện và kiểm thử luồng tương tác trên Figma prototype trước khi cài bản build thật lên 2 điện thoại để đo RSSI. |

---

## 2. Ánh xạ MVP sang màn hình Figma và Prototype

Bản thiết kế trên Figma gồm **84 màn hình** (`33` màn hình Sinh viên `S01–S11Q` và `51` màn hình Ban tổ chức `O00–O13` cùng các biến thể `Q`/`B`), nối thành **4 starting points** trong chế độ Prototype:

| Luồng trên Figma (`/proto/`) | Node bắt đầu | User Stories | Các màn hình chính trong luồng |
| --- | --- | --- | --- |
| `BLE · 01 Organizer — Create & operate` (`P1`) | `9638:5690` | `US01`, `US02`, `US08` | `O01` -> `O02/O02F` -> `O03` -> `O04/O04P` -> `O05` -> (`O06` nếu BLE lỗi, `O07/O07R` hiện QR, `O08/O08C/O08M` thủ công) -> `O09/O09P/O09C` |
| `BLE · 02 Student — BLE / QR` (`P2`) | `9638:5710` | `US03`, `US04`, `US05`, `US06` | `S01` -> `S02` -> `S03` -> `S04` -> `S05` -> `S06` -> `S03D` / `S10`; nhánh QR: `S07B` -> `S08P` -> `S08` -> `S08V` -> `S09` -> `S03Q` / `S10Q` |
| `BLE · 03 History & CSV` (`P3`) | `9638:5730` | `US06`, `US07` | `O10` -> `O11` -> `O12` -> `O12S` (hoặc `O12E` nếu phiên chưa có người điểm danh) |
| `BLE · 04 Error & Recovery States` (`P4`) | `9638:5750` | `US03–US08` | Màn điều hướng nhanh tới 12 trạng thái lỗi và khôi phục (`S07B`, `S07P`, `S07W`, `S07N`, `S08I`, `S08E`, `S08C`, `S08D`, `S08N`, `S10E`, `O08N`, `P2`) |

Khi rà soát toàn bộ 88 frame màn hình và hub prototype qua Plugin API, không còn màn hình cụt (0 dead-ends) hay liên kết trỏ sai đích (0 broken targets).

---

## 3. Các trạng thái tương tác và xử lý lỗi

| Nhóm trạng thái | Màn hình trên Figma | Cách xử lý trên giao diện |
| --- | --- | --- |
| **Mặc định & đang mở** | `S03`, `S04`, `O01`, `O05`, `O05Q` | Phân biệt rõ buổi chưa mở, đang phát BLE + QR hay chỉ dùng QR; hiện thời gian còn lại và số người đã có mặt. |
| **Đang tải / xử lý** | `S05`, `S05P`, `S08V`, `O04P`, `O05L`, `O09P` | Hiển thị rõ app đang tìm tín hiệu BLE, đang kiểm tra mã QR, đang mở/đóng phiên hay đang tải danh sách. |
| **Trống dữ liệu** | `S03N`, `S10E`, `O00`, `O05E`, `O08N`, `O12E` | Giải thích lý do chưa có dữ liệu (chưa có phiên mở, chưa ai điểm danh, tìm không thấy tên) kèm nút hành động tiếp theo. |
| **Thành công & xác nhận** | `S06`, `S09`, `S03D`, `S03Q`, `O08M`, `O09C`, `O12S` | Hiển thị tên buổi, giờ ghi nhận và phương thức (`Bluetooth (BLE)` hoặc `Mã QR`); các thao tác mở phiên, thêm thủ công, đóng phiên có hộp thoại xác nhận (`O04`, `O08C`, `O09`). |
| **Lỗi & hướng khắc phục** | `S07`, `S07W`, `S07B`, `S08E`, `S08I`, `S08C`, `S08D`, `S08N`, `O06`, `O08D`, `O08DH` | Khi BLE tắt/yếu/không thấy sóng đều có nút thử lại hoặc chuyển ngay sang QR; khi QR lỗi/hết hạn có nút quét lại hoặc hướng dẫn báo ban tổ chức ghi nhận thủ công; máy BTC không phát được BLE tự chuyển sang chế độ chỉ dùng QR. |
| **Kiểm tra nhập liệu** | `S02E`, `O02E`, `O08D`, `O08DH` | Báo lỗi ngay tại trường thiếu thông tin và chặn thêm trùng thành viên đã có mặt trong phiên. |
| **Mất mạng (Offline)** | `S07N` | Thông báo rõ tình trạng không có mạng để sinh viên không nhầm là mất lượt điểm danh. |
| **Xin quyền thiết bị** | `S04P`, `S07P`, `S08P` | Giải thích lý do xin quyền Bluetooth/Vị trí gần hoặc Camera trước khi dùng, kèm nút chuyển sang cài đặt hoặc dùng phương án thay thế. |

---

## 4. Thiết kế cho di động và khả năng tiếp cận

- **Khung màn hình & khoảng cách:** thiết kế trên kích thước `390 x 844 px`, dùng bước lưới `4 px` và lề ngang `16 px`.
- **Vùng chạm:** các nút chính và phụ có chiều cao tối thiểu `44–48 px` (`48 px` cho các nút CTA chính), đủ khoảng cách để bấm bằng một tay khi đang ngồi trong lớp hoặc hội trường.
- **Giảm nhập liệu:** sinh viên chỉ đăng nhập một lần ở lần đầu, các buổi sau mở app lên để quét mà không phải gõ lại tên hay MSSV; ban tổ chức có ô tìm kiếm theo tên/MSSV khi ghi nhận thủ công (`O08`).
- **Đọc hiểu & tương phản:** mọi trạng thái đều đi kèm nhãn chữ và icon thay vì chỉ dùng màu sắc (ví dụ xanh dương cho hành động, xanh ngọc nhạt cho trạng thái BLE, vàng cho cảnh báo/thủ công, đỏ cho lỗi). Toàn bộ màn hình dùng dữ liệu tiếng Việt thực tế, không dùng chữ giữ chỗ (*Lorem ipsum*).

---

## 5. Design System (`BLE · Design System`)

Design System được dựng trong cùng file Figma (kèm bộ `BLE · Semantic tokens` gồm 45 variables) và dùng cùng bộ mã màu với `mobile/src/theme/index.ts` và `landing/style.css`:

| Token | Mã HEX | Mục đích sử dụng |
| --- | --- | --- |
| `Primary` | `#1E3A8A` | Nút hành động chính (CTA), tiêu đề nhấn, tab đang chọn |
| `PrimaryVariant` | `#1D4ED8` | Trạng thái nhấn của nút chính |
| `Accent` | `#0369A1` | Nhãn trạng thái BLE và liên kết phụ |
| `AccentLight` | `#F0F9FF` | Nền thẻ thông tin BLE |
| `Background` | `#FAFAFA` | Màu nền màn hình |
| `Surface` | `#FFFFFF` | Nền thẻ nội dung, thanh điều hướng, hộp thoại |
| `Text` | `#171717` | Chữ chính |
| `Muted` | `#525252` | Chữ phụ (giờ, phòng, MSSV) |
| `Border` | `#E5E5E5` | Viền thẻ và ô nhập liệu |
| `Success` / `SuccessLight` | `#15803D` / `#F0FDF4` | Điểm danh thành công, trạng thái phiên đang mở |
| `Warning` / `WarningLight` | `#854D0E` / `#FEFCE8` | Cảnh báo BLE không khả dụng, nhãn *"Thủ công"* |
| `Error` / `ErrorLight` | `#B91C1C` / `#FEF2F2` | Thông báo lỗi, thiếu quyền, QR không hợp lệ |
| `Disabled` | `#D4D4D4` | Nút hoặc trạng thái chưa kích hoạt |

- **Typography:** Figma dùng bộ `Inter` (`Display 28/34`, `Title 22/28`, `Section 16/22`, `Body 15/22`, `Small 13/18`, `Caption 11/14`, `Button 15/20`); slide trình bày trên Behance dùng `Be Vietnam Pro` đồng bộ tỷ lệ chữ tiếng Việt.
- **Spacing & Bo góc:** `4 · 8 · 12 · 16 · 24 · 32 px`; bo góc `8 px`, `12 px`, `16 px`, `24 px` (hộp thoại) và `999 px` (badge).
- **Components dùng chung:** `BLE/Top app bar`, `BLE/Bottom navigation/Student`, `BLE/Bottom navigation/Organizer`, `BLE/Session card`, `BLE/Member list item`, `BLE/BLE status indicator`, `BLE/Empty state`, `BLE/Error state`, `BLE/Snackbar`, `BLE/Session status card`, `BLE/Bottom sheet`, `BLE/Confirmation dialog`, cùng các biến thể Button, Input và Badge trạng thái.
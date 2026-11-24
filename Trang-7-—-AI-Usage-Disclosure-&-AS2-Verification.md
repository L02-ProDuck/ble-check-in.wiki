# Trang 7 — AI Usage Disclosure & AS2 Verification

---

## 1. Công khai sử dụng AI tạo sinh (Mục 6 đề bài Assignment 2)

Trong quá trình thực hiện Assignment 2, nhóm `L02-ProDuck` có sử dụng các công cụ AI hỗ trợ ở những phần việc sau:

| Công cụ AI đã dùng | Phạm vi hỗ trợ | Phần nhóm trực tiếp thực hiện và kiểm tra |
| --- | --- | --- |
| **Claude / Claude Code** | Hỗ trợ viết code cho bản thử nghiệm app di động (Expo / React Native trong `mobile/`), trang tĩnh **Product Landing Page** (`landing/`) và viết script hỗ trợ thao tác trên Figma. | Nhóm xác định cấu trúc tính năng, tự kết nối và kiểm thử với Firebase, rà soát lại nội dung tiếng Việt, màu sắc Design System và đẩy mã nguồn qua git. |
| **Figma Make / AI trên Figma & Behance** | Hỗ trợ gợi ý bố cục và sinh một số thành phần minh họa giao diện ban đầu trong quá trình lên bản thiết kế Figma và dàn slide Behance. | Nhóm tự chốt bố cục 84 màn hình, sửa lại toàn bộ chữ tiếng Việt theo ngữ cảnh CLB sinh viên thực tế (`Workshop UI/UX thực chiến`, phòng `B.302`), tự nối luồng prototype và biên tập case study Behance. |
| **Antigravity + Figma MCP** | Hỗ trợ áp dụng trực tiếp 3 bản sửa `U1`, `U2`, `U3`, điền kết quả kiểm thử, gắn mã HEX lên swatch và dọn các trang template thừa trên Figma; chuẩn hóa 3 phiếu kiểm thử và rà soát đối chiếu tài liệu Wiki. | Nhóm trực tiếp tuyển và điều phối **3 người dùng thật ngoài nhóm (`P1–P3`)** (không dùng AI giả lập người test), cung cấp toàn bộ dữ liệu thực tế từ 3 phiếu, tự kiểm tra lại ảnh chụp từng màn hình Figma sau khi sửa và quyết định phạm vi đưa vào bài nộp. |

Tất cả thành viên trong nhóm đã rà soát lại các nội dung do AI hỗ trợ và nắm rõ lý do đằng sau thiết kế để có thể trình bày, giải thích trực tiếp.

---

## 2. Kiểm tra đồng bộ giữa các sản phẩm bàn giao Assignment 2

| Hạng mục | Figma | Behance | Landing Page | GitHub Wiki |
| --- | --- | --- | --- | --- |
| **Tên & Slogan** | `BLE Check-in` · *"Một lần chạm. Một lần có mặt."* | `BLE Check-in` · *"Một lần chạm. Một lần có mặt."* | `BLE Check-in` · *"Một lần chạm. Một lần có mặt."* | `BLE Check-in` · *"Một lần chạm. Một lần có mặt."* |
| **Bảng màu** | `BLE · Design System` (16 swatch có HEX) | Slide 05 (Design System) | `landing/style.css` + mục Giao diện | Bảng 16 token ở `Trang 5` |
| **Phạm vi MVP** | `US01–US08`, `84` màn hình, `4` Flows `P1–P4` | `US01–US08`, `84` màn hình, `4` Flows | Giới thiệu các tính năng MVP + ghi nhận thủ công | Bảng ánh xạ & Change Log ở `Trang 5` |
| **Usability Testing** | Kết quả `P01–P03` + Before/After `U3 & U2` | Mục `07` & `08` | Đánh dấu mục Usability testing là `Xong` | Chi tiết toàn bộ quy trình & kết quả ở `Trang 6` |

---

## 3. Các Issue bổ sung trên GitHub (`L02-ProDuck/ble-check-in/issues`)

Bên cạnh 29 Issue hiện có (`#14–#42` cho `US01–US07`), nhóm bổ sung theo dõi các đầu việc sau cho `US08` và Assignment 2:

1. `US08 — Ghi nhận điểm danh thủ công (gắn nhãn "Thủ công")`
2. `AS2-T1`: Cập nhật tài liệu Wiki (`Home`, `Project Plan`, `Trang 5`, `Trang 6`, `Trang 7`) và giải trình Change Log AS1 -> AS2.
3. `AS2-T2`: Hoàn thiện Design System và 84 màn hình High-Fidelity trên Figma.
4. `AS2-T3`: Hoàn thiện Interactive Prototype 4 Flows (`P1–P4`), kiểm tra không còn màn hình cụt.
5. `AS2-T4`: Thực hiện Usability Testing với 3 người ngoài nhóm (`P1–P3`) và sửa `U1`, `U2`, `U3` trên Figma.
6. `AS2-T5`: Xuất bản công khai Behance Product Design Case Study.
7. `AS2-T6`: Đưa `landing/` vào `L02-ProDuck/ble-check-in`, gắn link Behance/Figma và bật GitHub Pages tại `https://l02-produck.github.io/ble-check-in/`.
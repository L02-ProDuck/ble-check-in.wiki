# Trang 6 — Usability Testing & Design Iteration

Tài liệu này tổng hợp các buổi kiểm thử tính khả dụng (Usability Testing) trên mẫu thử Figma của Assignment 2 và các chỉnh sửa nhóm đã thực hiện dựa trên kết quả quan sát.

---

## 1. Cách tổ chức kiểm thử

- **Mục tiêu:** kiểm tra xem người dùng ngoài nhóm có tự hoàn thành được các luồng chính trên Figma Interactive Prototype không, hay bị khựng ở bước nào và hiểu nhầm chỗ nào.
- **Người tham gia:** 3 sinh viên khác nhau bên ngoài nhóm `L02-ProDuck` (`P1`, `P2`, `P3`). Vì cỡ mẫu nhỏ (`n = 3`), nhóm trình bày kết quả bằng số đếm (`2/3`, `3/3`) thay vì quy đổi ra phần trăm, thống nhất với cách báo cáo ở Assignment 1.
- **Thiết bị và cách dẫn:** cả 3 người mở trực tiếp link prototype `/proto/` trên **điện thoại** vào ngày **23/11/2026**. Người điều phối chỉ đọc tình huống, không chỉ nút hay gợi ý thao tác, ghi lại thời gian, số lần bấm nhầm, điểm dễ dùng SEQ (`1–7`) và câu nhận xét sau khi làm xong.

---

## 2. Bốn tác vụ kiểm thử

| Task | Vai trò | Tình huống đọc cho người tham gia | Điều kiện tính là hoàn thành |
| :---: | --- | --- | --- |
| **T1** | Sinh viên | Bạn là thành viên CLB Công nghệ, đang ngồi trong phòng B.302 dự buổi *Workshop UI/UX thực chiến*. Hãy điểm danh cho buổi này. | Tới được màn hình xác nhận có mặt (`S06`) và biết mình đã điểm danh xong. |
| **T2** | Sinh viên | Lần này điện thoại của bạn đang tắt Bluetooth và bạn không muốn bật. Bạn vẫn cần điểm danh cho buổi sinh hoạt. | Tự tìm thấy nút chuyển sang quét QR (`S07B -> S08P -> S08 -> S08V -> S09`) tới màn thành công. |
| **T3** | Ban tổ chức | Hãy mở phiên điểm danh cho buổi *Workshop UI/UX thực chiến* tại phòng B.302, sau đó ghi nhận giúp bạn *Trần Quốc Bảo* (điện thoại hỏng nhưng đang có mặt). | Phiên chuyển sang trạng thái đang mở (`O05`) và thêm thủ công được Trần Quốc Bảo (`O08 -> O08C`). |
| **T4** | Ban tổ chức | Buổi sinh hoạt đã kết thúc. Hãy đóng phiên điểm danh và lấy file danh sách người có mặt để gửi chủ nhiệm CLB. | Đóng phiên (`O09 -> O09C`), mở chi tiết/lịch sử (`O10/O11`) và xuất tệp CSV (`O12 -> O12S`). |

---

## 3. Hồ sơ ẩn danh người tham gia (`n = 3`)

| Mã | Ngày thực hiện | Thiết bị | Năm / Ngành | Tham gia CLB | Từng làm BTC | Đồng ý ghi chép | Người điều phối |
| :---: | :---: | --- | --- | :---: | :---: | :---: | --- |
| **P1** | 23/11/2026 | Điện thoại | Năm 4 · Khoa học máy tính | Không | Không | Có | Nguyễn Miên Phú |
| **P2** | 23/11/2026 | Điện thoại | Năm 4 · Kỹ thuật máy tính | Không | Không | Có | Hà Trọng Sơn |
| **P3** | 23/11/2026 | Điện thoại | Năm 4 · Kỹ thuật máy tính | Không | Không | Có | Tào Nguyễn Tâm Phúc |

*(Tên các tệp phiếu gốc lưu theo tên thành viên nhóm điều phối buổi kiểm thử; họ tên người tham gia được ẩn danh thành `P1`, `P2`, `P3`.)*

---

## 4. Kết quả thực hiện và phản hồi

### 4.1 Kết quả theo từng tác vụ

| Task | P1 | P2 | P3 | Tự hoàn thành | TB thời gian | SEQ TB (1–7) | Số lần bấm sai |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **T1 — Sinh viên điểm danh BLE** | ✔ (`10s`) | ✔ (`5s`) | ✔ (`15s`) | **3/3** | `10.0s` | `7.0/7` | `0` |
| **T2 — Sinh viên chuyển sang QR** | ✔ (`10s`) | ✔ (`10s`) | ✔ (`10s`) | **3/3** | `10.0s` | `7.0/7` | `0` |
| **T3 — BTC mở phiên & thủ công** | ✔ (`20s`) | ✔ (`20s`) | ✔ (`20s`) | **3/3** | `20.0s` | `7.0/7` | `0` |
| **T4 — BTC đóng phiên & xuất CSV** | ✔ (`5s`) | ✔ (`5s`) | ✔ (`5s`) | **3/3** | `5.0s` | `7.0/7` | `0` |
| **Tổng thời gian (TB/tác vụ)** | `45s` (`11.3s`) | `40s` (`10.0s`) | `50s` (`12.5s`) | **12/12 lượt** | `11.3s` | `7.0/7` | `0` |

### 4.2 Trả lời câu hỏi sau test
- **P1:** Dễ/khó nhất: *"quá dễ"* · Hiểu nhầm chữ/icon: *"không có"* · Sẵn lòng cài app: *"ok dễ sử dụng chỉ bấm vài cái nút"*.
- **P2:** Dễ/khó nhất: *"quá dễ"* · Hiểu nhầm chữ/icon: *"không có"* · Sẵn lòng cài app: *"ok dễ sử dụng chỉ bấm vài cái nút"*.
- **P3:** Dễ/khó nhất: *"Dễ thao tác, không bị nhầm"* · Hiểu nhầm chữ/icon: *"Dễ nhìn"* · Sẵn lòng cài app: *"Sẵn sàng cài, vì tiện và nhanh hơn việc điền form"*.

**Ghi chú về dữ liệu:** cả 3 người đều tự bấm xong cả 4 tác vụ trong `5–20` giây và chấm điểm SEQ `7/7` (một phần vì cả 3 đều là sinh viên năm 4 ngành máy tính nên quen thao tác app). Dù vậy, khi nhìn trực tiếp lúc họ làm và hỏi vướng ở đâu, nhóm vẫn ghi nhận được **3 lỗi giao diện và luồng (`U1`, `U2`, `U3`)** mà điểm số `7/7` không phản ánh hết.

---

## 5. Các vấn đề tìm được khi quan sát

| ID | Vấn đề (Màn hình) | Số người gặp | Mức độ | Ghi nhận nguyên văn từ người test | Hướng sửa |
| :---: | --- | :---: | :---: | --- | --- |
| **U1** | Hỏi quyền Bluetooth 2 lần liên tiếp ở Task 1 (`S04 -> S04P`) | **2/3** (`P1`, `P3`) | Trung bình | - `P1`: *"Cho phép ble 2 lần"*<br>- `P3`: *"Yêu cầu cho phép mở ble 2 lần"* | Bấm nút đồng ý chính trên `S04` đi thẳng sang màn quét `S05`; giữ màn `S04P` cho nhánh từ chối quyền. |
| **U2** | Popup xác nhận mở phiên (`O04`) và xác nhận thủ công (`O08C`) bị lẫn với nền do không có lớp làm mờ | **2/3** (`P1`, `P3`) | Trung bình – Cao | - `P1`: *"Lỗi khi bấm mở điểm danh (popup bị lỗi không có làm mờ phía sau)"*<br>- `P3`: *"Pop up 'Xác nhận mở phiên', 'Xác nhận thủ công' chưa rõ với background, bị đè lên background"* | Thêm lớp nền tối mờ (`rgba(9,13,22,0.52)`) và đổ bóng cho toàn bộ 5 hộp thoại overlay (`O04`, `O08C`, `O08CQ`, `O09`, `O09B`). |
| **U3** | Quét mã QR xong (`S09`), quay về Trang chủ `S03Q` lại ghi phương thức là BLE | **1/3** (`P3`) | Cao | - `P3`: *"Ở giao diện trang chủ, sau khi quét mã QR điểm danh thành công, nó ghi là điểm danh bằng BLE"* | Sửa chữ trên `S03Q` thành *"Đã ghi nhận bằng mã QR."* và sửa dòng mới nhất ở `S10Q` sang `QR`. |

---

## 6. Các sửa đổi đã thực hiện trên Figma (Before -> After)

Cả 3 vấn đề trên đã được sửa trực tiếp trên file Figma (`BLE Check-in — Design, System & Prototype`, `page-id=1480:0`) và lưu ảnh đối chiếu Before/After trong mục **`BLE · Usability Testing & Iterations`** (`node-id=9638:156`):

1. **Sửa lỗi `U3` (Mức Cao — chữ hiển thị sai phương thức sau khi quét QR):**
   - **Trước (Before):** ở màn `S03Q · Đã điểm danh bằng QR`, thẻ trạng thái vẫn ghi *"Đã ghi nhận bằng Bluetooth (BLE)."* và dòng trên cùng ở `S10Q` ghi `BLE`, dù sinh viên vừa điểm danh bằng QR ở `S09`.
   - **Sau (After):** sửa text tại `I9638:4377;9638:356` (`S03Q`) thành **`"Đã ghi nhận bằng mã QR."`** và sửa dòng `I9638:4393;9638:350` (`S10Q`) thành **`"21/11/2026 · 18:32 · QR · Có mặt"`**.
2. **Sửa lỗi `U2` (Mức Trung bình–Cao — popup thiếu nền tối mờ):**
   - **Trước (Before):** 5 hộp thoại (`O04`, `O08C`, `O08CQ`, `O09`, `O09B`) chỉ có thẻ trắng `342 px` đặt thẳng lên nền sáng (`overlayBackground: NONE`), nhìn lẫn với nội dung bên dưới.
   - **Sau (After):** bọc cả 5 hộp thoại vào khung overlay `390 x 844 px` có lớp scrim **`rgba(9, 13, 22, 0.52)`**, thêm viền `#E5E5E5` và bóng đổ cho thẻ dialog ở giữa.
3. **Sửa lỗi `U1` (Mức Trung bình — hỏi quyền BLE 2 lần):**
   - **Trước (Before):** bấm *"Cho phép và tìm tín hiệu"* trên `S04` lại mở thêm màn `S04P` yêu cầu bấm *"Cho phép"* lần nữa mới qua `S05`.
   - **Sau (After):** nối nút CTA chính `Action -> S05` (`9638:2259`) trên `S04` đi thẳng sang `S05 · Đang tìm tín hiệu` (`9638:632`), chỉ giữ nhánh vào `S04P` qua thẻ trạng thái để test trường hợp người dùng từ chối quyền.

---

## 7. Hạn chế của đợt test và dự kiến tiếp theo

- **Hạn chế:** cả 3 người tham gia đều là sinh viên năm 4 ngành Khoa học/Kỹ thuật máy tính và chưa từng giữ vai trò ban tổ chức CLB. Vì vậy các góp ý mới phản ánh tốt góc nhìn sinh viên quen dùng công nghệ, chưa phản ánh hết thao tác thực tế của ban chủ nhiệm CLB ở các ngành khác.
- **Dự kiến ở Assignment 3:** nhóm sẽ test lại thêm một vòng với ban tổ chức CLB thật (kết hợp phỏng vấn `GĐ2`) khi có bản cài đặt app chạy BLE trên 2 điện thoại thật (`GĐ3`).
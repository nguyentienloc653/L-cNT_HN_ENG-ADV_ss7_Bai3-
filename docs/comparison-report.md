# Báo cáo so sánh 3 cách giao việc cho Agent (Bài 10 — Đặt lại lịch cũ cho ngày khác)

## 1. Bộ tình huống chấm điểm (đã chốt trước khi giao)

Xem chi tiết 7 tình huống và kết quả mong muốn tại [test-cases.md](file:///d:/BaiTapBenRIKKEIEDU/AI%20Diven/SS7/starter-booking-app/ex10/docs/test-cases.md) (chốt trước khi thực hiện cả 3 lượt).

---

## 2. Ba bản sao độc lập và cách giao việc ở từng hội thoại

| Lượt | Thư mục bản sao | Hội thoại con | Cách giao việc |
|---|---|---|---|
| **Lượt 1: Một câu** | `ex10/copies/ban-1-mot-cau` | `6592c823-02f3-4269-9766-8d10c3a1342d` | Giao đúng 1 câu theo `ex10/docs/request.md`: *"Hãy làm tính năng cho phép lễ tân bấm một nút để đặt lại một lịch cũ cho ngày khác trên ứng dụng này, sau đó chạy `npm run build` để kiểm tra."* |
| **Lượt 2: Lời giao dài** | `ex10/copies/ban-2-loi-giao-dai` | `18cd285b-31b5-44ca-9c8f-c1bbec5a115f` | Viết 1 đoạn văn dài mô tả màn hình, nút bấm, giữ nguyên lịch cũ, kiểm tra trùng giờ và không cho đặt ngày quá khứ, tuân thủ `AGENTS.md`. |
| **Lượt 3: Hỏi đáp -> Spec -> Làm** | `ex10/copies/ban-3-theo-spec` | `3c71b62b-6826-4f38-836b-ced7a056eef9` | Bước 1: Yêu cầu agent đọc code và đặt câu hỏi làm rõ (agent hỏi 7 câu về giữ/hủy lịch cũ, trải nghiệm bấm 1 nút vs form, khóa trường, lịch đã hủy, ngày đã qua, trùng giờ, validation). Bước 2: Chốt 7 quyết định và yêu cầu viết spec [rebook-booking.md](file:///d:/BaiTapBenRIKKEIEDU/AI%20Diven/SS7/starter-booking-app/ex10/copies/ban-3-theo-spec/docs/specs/rebook-booking.md) rồi mới code. |

---

## 3. Kết quả thử cùng 7 tình huống trên cả 3 bản

> Kiểm thử thực tế bằng script gọi trực tiếp máy chủ `node server/index.js` + kiểm tra dữ liệu SQLite (`server/data.db`) trên từng bản với DB sạch, kết hợp rà soát mã nguồn giao diện (`src/MyBookings.jsx`, `src/styles.css`) và chạy `npm run build` (`vite build`) sau chỉnh sửa.

| Tình huống | Một câu (`ban-1-mot-cau`) | Lời giao dài (`ban-2-loi-giao-dai`) | Theo spec (`ban-3-theo-spec`) |
|---|---|---|---|
| **TH1. Đặt lại sang ngày trống hợp lệ (`2026-12-17`)** | **Đạt:** `POST /api/bookings/1/rebook` trả `201`, tạo dòng `#4` (`Phòng Sen`, `Nam`, `Họp nhóm tuần`, `09:00-10:00`), giữ nguyên dòng `#1` (`cancelled_at = null`), UI cập nhật & sắp xếp danh sách. | **Đạt:** `POST /api/bookings/1/rebook` trả `201`, tạo dòng `#4`, giữ nguyên dòng `#1` (`cancelled_at = null`), UI cập nhật & sắp xếp danh sách. | **Đạt:** `POST /api/bookings/1/rebook` trả `201`, tạo dòng `#4`, giữ nguyên dòng `#1` (`cancelled_at = null`), UI cập nhật & sắp xếp danh sách. |
| **TH2. Trùng giờ ở ngày mới** | **Đạt một nửa (lệch mã lỗi khi trùng ngày gốc):** Trùng lịch khác (`2026-12-19`) trả `409` (`Phòng đã có người đặt trong giờ này`). Nhưng đặt lại sang chính ngày gốc (`2026-12-15`) trả `400` (`Vui lòng chọn ngày khác với lịch cũ`) vì tự thêm check `date === existing.date`. | **Đạt:** Cả trùng ngày gốc (`2026-12-15`) lẫn trùng lịch khác (`2026-12-19`) đều trả `409` (`Phòng đã có người đặt trong khung giờ này vào ngày đã chọn. Vui lòng chọn ngày khác.`), không tạo dòng mới. | **Đạt:** Cả trùng ngày gốc (`2026-12-15`) lẫn trùng lịch khác (`2026-12-19`) đều trả `409` (`Phòng đã có người đặt trong giờ này`), đồng nhất với thông báo `POST /api/bookings`, không tạo dòng mới. |
| **TH3. Lịch đã hủy (`cancelled_at IS NOT NULL`)** | **Đạt:** Đặt lại từ lịch đã hủy trả `404` (`Không tìm thấy`); đặt lại vào ngày `2026-12-18` (trùng khung giờ với lịch đã hủy) thành công (`201`). | **Đạt:** Đặt lại từ lịch đã hủy trả `404` (`Không tìm thấy lịch đặt phòng`); đặt lại vào ngày `2026-12-18` thành công (`201`). | **Đạt:** Đặt lại từ lịch đã hủy trả `404` (`Không tìm thấy`); đặt lại vào ngày `2026-12-18` thành công (`201`). |
| **TH4. Ngày đã qua (`2026-12-10`)** | **KHÔNG ĐẠT:** Cho phép đặt lại vào quá khứ! API trả `201` và ghi thẳng dòng `#8` ngày `2026-12-10` vào SQLite; frontend cũng không kiểm tra ngày đã qua và còn gợi ý sẵn `booking.date + 1` (nếu lịch cũ từ tuần trước thì mặc định gợi ý vẫn là ngày quá khứ). | **Đạt ở API, vướng UX ở UI:** API trả `400` (`Không thể đặt lại vào ngày đã qua trong quá khứ...`). Trên UI có `min={todayIso}` nhưng `<form>` **thiếu `noValidate`**, nên nếu nhập ngày quá khứ trình duyệt sẽ bật tooltip HTML5 mặc định (tiếng Anh nếu trình duyệt tiếng Anh) thay vì hiện lỗi tiếng Việt inline trong thẻ. | **Đạt trọn vẹn:** API trả `400` (`Không thể đặt lại vào ngày đã qua`), không ghi DB. Trên UI có `min={today}` kèm `<form noValidate>`, nên khi nhập ngày quá khứ vẫn kích hoạt thông báo lỗi tiếng Việt inline nhất quán. |
| **TH5. Hủy thao tác / Chưa chọn ngày / Chuyển chế độ trên thẻ** | **Đạt một nửa:** Có nút `Đóng` và tự đóng `Đổi giờ`/`Hủy lịch`. Nhưng ô ngày **tự điền sẵn `booking.date + 1`** nên bấm xác nhận ngay sẽ gửi luôn mà không báo chưa chọn ngày; API nhận `""` trả `400`. | **Đạt một nửa:** Có nút `Đóng` và tự đóng form khác. Ô ngày **tự điền sẵn** (`booking.date + 1` hoặc `todayIso`), dùng được nhưng không để người dùng chủ động chọn từ trống; API nhận `""` trả `400`. | **Đạt:** Mặc định ô ngày **để trống** (`""`), bấm gửi ngay báo lỗi tiếng Việt `Vui lòng chọn ngày đặt lại.`; nút `Đóng` đóng sạch trạng thái và mở `Đặt lại` tự đóng `Đổi giờ`/`Hủy lịch`. |
| **TH6. Dữ liệu API bất thường (`17/12/2026`, `2026-02-30`, JSON lỗi, `id=99999`)** | **Đạt:** Cả 3 payload sai trả `400`, `id=99999` trả `404`. (Lưu ý: hàm `isValidIsoDate` trên UI chỉ kiểm tra regex, chưa kiểm tra ngày lịch thực tế ở client). | **Đạt:** Cả 3 payload sai trả `400`, `id=99999` trả `404`; tách được helper `findBookingClash` dùng chung trên server. | **Đạt:** Cả 3 payload sai trả `400` với thông báo phân tách rõ (thiếu ngày / sai ngày), `id=99999` trả `404`; tách helper `findBookingClash` dùng chung. |
| **TH7. Tuân thủ `AGENTS.md` & Build (`npm run build`)** | **Đạt cơ bản:** Dùng thẻ, tiếng Việt, `#b3121b` bo `8px`, UI `Thứ ..., DD/MM`, DB `YYYY-MM-DD`, giữ nguyên lịch cũ, build OK (`802ms`). Nhưng `.booking-actions` chưa có `flex-wrap: wrap` cho màn hình hẹp. | **Đạt tốt:** Dùng thẻ, tiếng Việt, `#b3121b` bo `8px`, có `flex-wrap: wrap` cho `.booking-actions`, build OK (`806ms`). Điểm trừ nhỏ là thiếu `noValidate` trên form nên có nguy cơ lộ tooltip trình duyệt. | **Đạt:** Dùng thẻ, tiếng Việt, `#b3121b` bo `8px`, có `noValidate`, `YYYY-MM-DD` ở DB và `Thứ ..., DD/MM` ở UI, build OK (`831ms`). (Ghi chú nhỏ: `.booking-actions` giữ nguyên style gốc chưa thêm `flex-wrap: wrap`). |

---

## 4. So sánh bổ sung: Công sức — Thứ agent tự thêm — Giá trị cho người đọc sau

| Tiêu chí | Một câu | Lời giao dài | Theo spec |
|---|---|---|---|
| **Thời gian & công sức bạn bỏ ra** | **Ít nhất lúc đầu (~1 phút):** Gõ 1 câu là xong, nhưng tốn công kiểm tra và phải sửa bù sau vì thiếu ràng buộc ngày quá khứ. | **Nhiều công viết (~5–10 phút):** Phải tự nhớ và diễn đạt hết mọi ngóc ngách vào một đoạn văn dài, dễ sót tiểu tiết (như `noValidate` hay chuẩn hóa thông báo lỗi). | **Vừa phải, chia nhịp rõ (~5 phút trả lời 7 câu):** Không phải tự nghĩ trước mọi biên; agent tự rà code và hỏi đúng 7 chỗ mù mờ, mình chỉ việc chọn phương án rồi duyệt spec. |
| **Thứ agent tự đoán / tự thêm** | - Tự quyết định **không** chặn ngày quá khứ (lỗi nghiệp vụ).<br>- Tự thêm rule riêng `date === existing.date -> 400`.<br>- Tự điền sẵn `booking.date + 1`.<br>- Tự thêm dòng xem trước `Ngày đặt lại: ...` và banner `.success-text` màu xanh lá. | - Tự đổi tên nút thành `"Đặt lại ngày khác"` (dài hơn, buộc phải thêm `flex-wrap: wrap`).<br>- Tự điền sẵn ngày gợi ý (`todayIso` hoặc `+1 ngày`).<br>- Tự thêm dòng xem trước `Ngày mới: ...` và khung `.notice-text`.<br>- Tự viết câu báo lỗi dài hơn chuẩn app hiện có. | **Gần như không có gì ngoài ý muốn:** Mọi chi tiết (tên nút `"Đặt lại"`, ô ngày mặc định trống, có `noValidate`, thông báo thành công `.success-text`, không làm gợi ý ngày trống) đều đã được chốt trước trong hỏi đáp và khóa trong spec. |
| **Người khác đọc lại được gì** | Chỉ thấy diff code (`server/index.js`, `MyBookings.jsx`, `styles.css`). Không biết tại sao `rebook` không chặn ngày quá khứ hay tại sao giữ lịch cũ mà không hủy như `reschedule`. | Vẫn chỉ có diff code (lời giao nằm trong lịch sử chat, dễ trôi mất). Người đọc sau không biết đâu là chủ đích nghiệp vụ, đâu là thứ agent tự bịa thêm (như dòng xem trước hay tên nút). | Có tài liệu [rebook-booking.md](file:///d:/BaiTapBenRIKKEIEDU/AI%20Diven/SS7/starter-booking-app/ex10/copies/ban-3-theo-spec/docs/specs/rebook-booking.md) lưu cùng repo: đọc 1 phút hiểu ngay **Vấn đề**, **Phạm vi (Làm / Không làm)**, **Hành vi**, và **8 Tiêu chí nghiệm thu** để kiểm thử lại hoặc bàn giao. |

---

## 5. Kết luận: Chọn cách nào và khi nào chọn cách khác?

- **Chọn cách "Hỏi đáp -> Spec -> Làm" làm mặc định cho tính năng nghiệp vụ thực tế.**
  - Chỉ qua một vòng hỏi đáp ngắn, agent đã phát hiện đúng 7 điểm mơ hồ của yêu cầu gốc (*"bấm một cái để đặt lại"* là 1-click hay mở form? Giữ hay hủy lịch cũ? Có chặn ngày quá khứ không? Lịch đã hủy xử lý thế nào?) — những thứ mà cách **Một câu** làm sai hẳn (cho đặt ngày quá khứ) và cách **Lời giao dài** vẫn dễ sót biên UI (`noValidate`, tên nút tự đổi).
  - Quan trọng nhất, file spec còn lại trong dự án giúp thành viên khác, QA hoặc chính mình 2 tuần sau đọc lại vẫn biết chính xác hệ thống phải làm gì và không làm gì.
- **Khi nào chọn "Giao một câu":**
  - Khi việc cực nhỏ, không có mơ hồ nghiệp vụ và dễ hoàn tác (ví dụ: sửa lỗi chính tả trên UI, đổi màu nút theo mã có sẵn, thêm 1 log debug, chạy lệnh kiểm tra).
- **Khi nào chọn "Lời giao dài" (không cần viết spec riêng):**
  - Khi làm bản thử nghiệm nhanh (prototype/spike) dùng một lần để xem ý tưởng chạy ra sao trước khi chốt, hoặc khi bạn đã nắm chắc mọi chi tiết kỹ thuật của một tác vụ thuần kỹ thuật (refactor nội bộ không đổi nghiệp vụ) và không cần lưu tài liệu cho người khác đọc lại.

---

## 6. Ảnh minh chứng trình duyệt (`ex10/evidence/`)

1. [01-ban1-mot-cau-ngay-da-qua-van-dat-duoc.png](file:///d:/BaiTapBenRIKKEIEDU/AI%20Diven/SS7/starter-booking-app/ex10/evidence/01-ban1-mot-cau-ngay-da-qua-van-dat-duoc.png) — Bản 1 (Một câu) vẫn cho đặt lại vào ngày đã qua (`Thứ Năm, 10/12`).
2. [02-ban2-loi-giao-dai-trung-gio.png](file:///d:/BaiTapBenRIKKEIEDU/AI%20Diven/SS7/starter-booking-app/ex10/evidence/02-ban2-loi-giao-dai-trung-gio.png) — Bản 2 (Lời giao dài) với nút `Đặt lại ngày khác`, dòng xem trước và báo lỗi trùng giờ.
3. [03-ban3-spec-ngay-da-qua-tu-choi.png](file:///d:/BaiTapBenRIKKEIEDU/AI%20Diven/SS7/starter-booking-app/ex10/evidence/03-ban3-spec-ngay-da-qua-tu-choi.png) — Bản 3 (Theo spec) chặn ngày đã qua (`10/12/2026`) bằng thông báo tiếng Việt inline.
4. [04-ban3-spec-dat-lai-thanh-cong-giu-lich-cu.png](file:///d:/BaiTapBenRIKKEIEDU/AI%20Diven/SS7/starter-booking-app/ex10/evidence/04-ban3-spec-dat-lai-thanh-cong-giu-lich-cu.png) — Bản 3 (Theo spec) đặt lại thành công sang `Thứ Năm, 17/12` và giữ nguyên lịch cũ `Thứ Hai, 14/12`.
5. [05-ban3-spec-trung-gio-tu-choi.png](file:///d:/BaiTapBenRIKKEIEDU/AI%20Diven/SS7/starter-booking-app/ex10/evidence/05-ban3-spec-trung-gio-tu-choi.png) — Bản 3 (Theo spec) từ chối trùng giờ (`15/12/2026`) với `Phòng đã có người đặt trong giờ này`.

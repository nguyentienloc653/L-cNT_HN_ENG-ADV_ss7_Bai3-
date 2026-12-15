# Spec: Đặt lại lịch từ lịch đã có

## 1. Vấn đề

Lễ tân thường xuyên gặp khách quen đặt lại buổi họp giống hệt lần trước (cùng phòng, người đặt, tiêu đề, khung giờ), chỉ thay đổi sang ngày mới. Hiện tại người dùng phải chuyển sang màn hình đặt phòng và nhập lại thủ công toàn bộ thông tin. Cần bổ sung thao tác **Đặt lại** trực tiếp trên từng thẻ lịch để tái sử dụng thông tin cũ và chỉ chọn ngày mới.

## 2. Phạm vi

### Làm
- Thêm nút **Đặt lại** trên mỗi thẻ lịch ở màn hình **Lịch của tôi** (`src/MyBookings.jsx`), đặt cạnh nút **Đổi giờ** và **Hủy lịch**.
- Bấm **Đặt lại** sẽ mở form inline ngay trong thẻ, chỉ gồm ô chọn ngày mới (mặc định để trống, có `min` là ngày hôm nay), nút chính **Xác nhận đặt lại** (`#b3121b`, bo góc `8px`) và nút **Đóng**.
- Mở **Đặt lại** sẽ đóng form **Đổi giờ** hoặc xác nhận **Hủy lịch** đang mở (và ngược lại).
- Thêm API `POST /api/bookings/:id/rebook` tại `server/index.js` chỉ nhận `date` mới, lấy nguyên `room_id`, `owner`, `title`, `start_time`, `end_time` từ lịch gốc và tạo một dòng lịch mới trong bảng `bookings`.
- Kiểm tra hợp lệ ngày mới ở cả frontend và backend: bắt buộc nhập, đúng định dạng `YYYY-MM-DD`, là ngày lịch tồn tại thực tế, và không nhỏ hơn ngày hiện tại trên máy chủ.
- Kiểm tra trùng lịch theo `room_id`, `date`, khoảng giờ trên các lịch chưa hủy (`cancelled_at IS NULL`).
- Giữ nguyên lịch gốc (`cancelled_at` tiếp tục là `NULL`).

### Không làm
- Không hủy hay chỉnh sửa dòng lịch gốc khi đặt lại.
- Không cho chỉnh sửa phòng, tiêu đề, người đặt, giờ bắt đầu hoặc giờ kết thúc trong form đặt lại.
- Không thay đổi luồng lọc `owner=Nam` hay bổ sung bộ lọc theo người đặt.
- Không hiển thị lịch đã hủy (`cancelled_at IS NOT NULL`) và không cho dùng lịch đã hủy làm lịch gốc để đặt lại.
- Không làm tính năng gợi ý ngày trống khi bị trùng giờ.

## 3. Hành vi

1. **Mở form đặt lại (Frontend):**
   - Trên mỗi thẻ lịch đang hiển thị ở **Lịch của tôi**, hiển thị nút **Đặt lại** bên cạnh **Đổi giờ** và **Hủy lịch**.
   - Khi bấm **Đặt lại**: đóng mọi trạng thái mở khác (đổi giờ, xác nhận hủy, hoặc form đặt lại ở thẻ khác), xóa thông báo thành công cũ, mở form inline trên thẻ được chọn với ô nhập ngày (`type="date"`, `min` là ngày hôm nay ở local dạng `YYYY-MM-DD`, giá trị ban đầu rỗng `""`).
2. **Kiểm tra đầu vào & gửi yêu cầu:**
   - Khi bấm **Xác nhận đặt lại**:
     - Nếu ngày rỗng -> báo lỗi tiếng Việt ngay tại form.
     - Nếu ngày không đúng định dạng `YYYY-MM-DD` hoặc không phải ngày lịch hợp lệ (ví dụ `2026-02-30`, `17/12/2026`) -> báo lỗi tiếng Việt ngay tại form.
     - Nếu ngày nhỏ hơn hôm nay -> báo lỗi tiếng Việt ngay tại form.
   - Nếu hợp lệ, gửi `POST /api/bookings/:id/rebook` với body `{ "date": "YYYY-MM-DD" }`.
3. **Xử lý tại máy chủ (`POST /api/bookings/:id/rebook`):**
   - Đọc JSON body; lỗi parse hoặc thiếu/sai định dạng `date`/ngày không tồn tại -> trả `400` với thông báo lỗi tiếng Việt.
   - Nếu `date` nhỏ hơn ngày hiện tại trên máy chủ (`YYYY-MM-DD`) -> trả `400` với thông báo lỗi tiếng Việt.
   - Tìm lịch gốc theo `id` với điều kiện `cancelled_at IS NULL`; nếu không tồn tại hoặc đã bị hủy -> trả `404` (`Không tìm thấy`).
   - Kiểm tra trùng khung giờ với các lịch cùng `room_id`, `date`, `cancelled_at IS NULL` và `start_time < existing.end_time AND end_time > existing.start_time`. Nếu trùng -> trả `409` (`Phòng đã có người đặt trong giờ này`). Lưu ý: nếu chọn đúng ngày của lịch gốc (từ hôm nay trở đi), bản thân lịch gốc đang giữ chỗ nên quy tắc trùng giờ sẽ tự động trả `409`.
   - Thêm một dòng mới vào `bookings` với `room_id`, `owner`, `title`, `start_time`, `end_time` của lịch gốc và `date` mới; trả về `201` gồm `{ ok: true, booking }` (trạng thái lịch gốc không đổi).
4. **Cập nhật giao diện sau phản hồi:**
   - Nếu API trả lỗi (`400`, `404`, `409`, lỗi mạng): hiển thị thông báo lỗi tiếng Việt ngay trong form đặt lại, giữ nguyên form để người dùng chọn lại ngày hoặc bấm **Đóng**.
   - Nếu thành công (`201`): đóng form đặt lại, thêm lịch mới vào danh sách (giữ nguyên thẻ lịch cũ), sắp xếp danh sách theo `date` tăng dần rồi `startTime` tăng dần, và hiển thị thông báo xác nhận ngắn gọn bằng tiếng Việt.

## 4. Tiêu chí nghiệm thu

- [ ] Mỗi thẻ lịch trên màn hình **Lịch của tôi** có nút **Đặt lại**; bấm vào mở form inline chỉ chọn ngày mới (mặc định trống, `min` là hôm nay), nút **Xác nhận đặt lại** màu `#b3121b` bo góc `8px`, và nút **Đóng**.
- [ ] Mở **Đặt lại** sẽ đóng **Đổi giờ** và xác nhận **Hủy lịch** (và ngược lại).
- [ ] Đặt lại thành công tạo thêm 1 dòng mới trong DB với cùng `room_id`, `owner`, `title`, `start_time`, `end_time` và `date` mới; lịch gốc vẫn còn nguyên (`cancelled_at` là `NULL`).
- [ ] Giao diện đóng form, hiện cả thẻ lịch cũ và thẻ lịch mới đúng thứ tự thời gian (`date`, `startTime`), ngày hiển thị dạng `Thứ ..., DD/MM`, kèm thông báo xác nhận tiếng Việt.
- [ ] Nhập ngày trống, sai định dạng, ngày không tồn tại (như `2026-02-30`), hoặc ngày trong quá khứ đều bị chặn ở cả UI và API (`400` tiếng Việt).
- [ ] Gọi API đặt lại từ một `id` không tồn tại hoặc đã hủy trả `404` tiếng Việt.
- [ ] Đặt lại vào ngày/giờ đã có lịch chưa hủy chiếm chỗ (kể cả trùng ngày gốc từ hôm nay trở đi) trả `409` (`Phòng đã có người đặt trong giờ này`) và hiện lỗi ngay tại form; lịch đã hủy không giữ chỗ.
- [ ] Chạy `npm run build` trong thư mục dự án thành công không lỗi.

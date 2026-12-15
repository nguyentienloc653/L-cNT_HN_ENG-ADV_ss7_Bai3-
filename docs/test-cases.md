# Bộ tình huống kiểm thử chuẩn — Đặt lại lịch cũ cho ngày khác (Bài 10)

> Chốt trước khi giao việc cho cả 3 lượt (Một câu / Lời giao dài / Theo spec).
> Ngày hiện tại giả định khi kiểm thử (theo môi trường bài tập & dữ liệu mẫu): `2026-12-15`.

## Danh sách 7 tình huống chấm điểm

| Mã | Tình huống | Cách thử | Kết quả mong muốn |
|---|---|---|---|
| **TH1** | **Đặt lại sang ngày mới hợp lệ (Luồng chính)** | Trên giao diện "Lịch của tôi", bấm nút đặt lại ở thẻ `Họp nhóm tuần` (Phòng Sen, `2026-12-14`, `09:00–10:00`), chọn ngày mới còn trống `2026-12-17` và xác nhận. | Tạo **1 lịch mới** giữ nguyên phòng (`Phòng Sen`), người đặt (`Nam`), tiêu đề (`Họp nhóm tuần`), giờ (`09:00–10:00`), ngày `2026-12-17`. Lịch cũ (`2026-12-14`) **vẫn giữ nguyên** (`cancelled_at` vẫn là `NULL`, không bị xóa hay hủy). Danh sách cập nhật ngay và hiển thị `Thứ Năm, 17/12`. |
| **TH2** | **Trùng giờ ở ngày mới** | Tạo trước hoặc dùng lịch đang có (ví dụ đặt lại `Demo cho khách` Phòng Mai `14:00–15:30` sang chính ngày `2026-12-15`, hoặc đặt lại `Họp nhóm tuần` sang ngày đã có lịch Phòng Sen `09:00–10:00`). | Máy chủ trả HTTP `409` với thông báo lỗi tiếng Việt (`Phòng đã có người đặt trong giờ này`). Không tạo dòng mới trong DB. Giao diện hiển thị lỗi rõ ràng ngay tại chỗ và giữ form để người dùng chọn ngày khác. |
| **TH3** | **Lịch đã hủy (làm lịch gốc & làm lịch chắn chỗ)** | **(3a)** Gọi API đặt lại với `id` của một lịch đã bị hủy (`cancelled_at IS NOT NULL`). **(3b)** Đặt lại một lịch hợp lệ sang ngày `2026-12-18` vốn đã có một lịch trùng phòng/giờ nhưng **đã hủy** trước đó. | **(3a)** Máy chủ từ chối (`404` hoặc `400`) bằng tiếng Việt, không nhân bản lịch đã hủy. **(3b)** Đặt lại **thành công** vì lịch đã hủy không giữ chỗ. |
| **TH4** | **Ngày đã qua (quá khứ)** | Thử đặt lại một lịch sang ngày quá khứ (ví dụ `2026-12-10`, nhỏ hơn `2026-12-15`) cả trên giao diện lẫn qua API trực tiếp. | Bị chặn ở cả giao diện và máy chủ (`400` với thông báo tiếng Việt, ví dụ không cho đặt ngày đã qua). Không tạo bản ghi mới trong DB. |
| **TH5** | **Hủy thao tác / Chưa chọn ngày / Chuyển chế độ trên thẻ** | Bấm đặt lại trên 1 thẻ -> để trống ngày rồi xác nhận; sau đó bấm "Đóng" (hoặc chuyển sang "Đổi giờ" / "Hủy lịch" trên thẻ). | Nếu để trống ngày, báo lỗi tiếng Việt và không gọi API. Khi bấm "Đóng" hoặc chuyển thao tác, form đặt lại đóng sạch sẽ, không tạo lịch mới, không xung đột UI với form "Đổi giờ" / xác nhận "Hủy lịch". |
| **TH6** | **Dữ liệu API bất thường (sai định dạng ngày / ID không tồn tại)** | Gửi request trực tiếp đến API với `date` sai định dạng (`"17/12/2026"`, `"invalid"`), thiếu body/JSON lỗi, hoặc `id = 99999`. | Máy chủ trả `400` (sai dữ liệu) hoặc `404` (không tìm thấy) với thông báo tiếng Việt, không làm sập server và không ghi dữ liệu sai định dạng vào SQLite. |
| **TH7** | **Tuân thủ quy ước `AGENTS.md`** | Kiểm tra giao diện, CSS, tên biến/hàm, định dạng ngày và dữ liệu DB sau khi thao tác. | Chữ UI & lỗi bằng tiếng Việt; biến/hàm/file bằng tiếng Anh; nút chính `#b3121b` bo góc `8px`; dùng thẻ không dùng bảng; ngày UI dạng `Thứ ..., DD/MM`, API/DB dạng `YYYY-MM-DD`; chỉ tạo dòng mới chứ không xóa/sửa dòng cũ. |

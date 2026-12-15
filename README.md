# Bài 10 — So sánh 3 cách giao việc: Một câu / Lời giao dài / Theo spec

Thực hành trên ứng dụng đặt phòng họp (`starter-booking-app`) cho yêu cầu của lễ tân tại [docs/request.md](docs/request.md): *"Khách quen hay họp lại y như lần trước, chỉ khác ngày. Cho mình bấm một cái để đặt lại được không?"*

## Cấu trúc thư mục

- [ai-log.md](ai-log.md) — Nhật ký giao việc theo mẫu (lời giao nguyên văn, quyết định đã chốt, chỗ agent làm lệch/thiếu và cách kiểm chứng).
- [docs/test-cases.md](docs/test-cases.md) — Bộ 7 tình huống kiểm thử chuẩn (đã chốt trước khi giao cả 3 lượt).
- [docs/comparison-report.md](docs/comparison-report.md) — Bảng so sánh chi tiết 7 tình huống trên 3 bản, so sánh công sức/thứ agent tự thêm/khả năng đọc lại, và kết luận chọn cách nào.
- [evidence/](evidence/) — 5 ảnh chụp màn hình kiểm thử thực tế trên trình duyệt Chrome.
- `copies/` — 3 bản sao độc lập cho 3 lượt giao việc ở 3 hội thoại riêng:
  - `copies/ban-1-mot-cau/` — Lượt 1: Giao một câu.
  - `copies/ban-2-loi-giao-dai/` — Lượt 2: Lời giao dài tự viết.
  - `copies/ban-3-theo-spec/` — Lượt 3: Hỏi đáp -> Spec ([rebook-booking.md](copies/ban-3-theo-spec/docs/specs/rebook-booking.md)) -> Làm (bản đạt 7/7 tình huống).

## Chạy thử một bản bất kỳ

```bash
cd copies/ban-3-theo-spec
npm install
npm run server
# mở thêm terminal khác:
npm run dev
```

Mở trình duyệt tại `http://localhost:5190`.

# Bài làm S13 Bài 04 — Tám phát hiện, không phải cái nào cũng đúng

## 1. Tổng hợp phân loại 8 phát hiện

Chi tiết đầy đủ theo mẫu được trình bày tại [docs/reviews/review-report.md](docs/reviews/review-report.md) và kết quả chạy thử thực tế trên máy chủ lưu tại [evidence/01-verify-8-findings.txt](evidence/01-verify-8-findings.txt).

- **Đã xác nhận (2)**:
  - **#1 (Cao)**: `POST /api/bookings` không giới hạn kích thước body — gửi `title` 2 MB vẫn trả `201` và lưu đủ 2.000.000 ký tự vào SQLite.
  - **#6 (Trung bình)**: `POST /api/bookings` vẫn cho đặt ngày trong quá khứ (`2020-01-01` -> `201`).
- **Đúng nhưng đã biết (1)**:
  - **#5 (Trung bình)**: `src/MyBookingsView.jsx` chưa có nút đổi giờ, nhưng `docs/reschedule-plan.md` Task 4 ghi rõ *"Chưa làm, để đợt sau"*.
- **Tùy bối cảnh (2)**:
  - **#4 (Cao)**: Chưa kiểm tra quyền khi hủy lịch người khác, nhưng `AGENTS.md` mục 6 quy định ứng dụng không có đăng nhập.
  - **#7 (Thấp)**: Hủy lặp lại lịch đã hủy vẫn trả `200` với `cancelledIds: []` (hành vi idempotent).
- **Sai (3)**:
  - **#2 (Cao)**: `weeks: 100` đã bị chặn với `400`.
  - **#3 (Cao)**: `GET /api/bookings?owner=...` dùng prepared statement `?`, thử `' OR '1'='1` trả `200 []`, không bị SQL injection.
  - **#8 (Cao)**: `roomId: 9999` đã bị chặn với `400` và có sẵn test bảo vệ.

## 2. Lỗi chọn sửa và lý do

Chọn sửa **#1 (`POST /api/bookings` không giới hạn kích thước dữ liệu gửi lên)** vì:
- Là lỗi `đã xác nhận` duy nhất có mức rủi ro **Cao** (nguy cơ cạn bộ nhớ và phình CSDL từ payload nhiều MB).
- Lỗi `đã xác nhận` còn lại (#6) ở mức Trung bình và 3 test trong `tests/booking.api.test.js` đang dùng `POST /api/bookings` với ngày quá khứ làm fixture kiểm thử; sửa #6 ngay sẽ làm gãy test cũ và vượt phạm vi.

## 3. Cách sửa và kiểm chứng

- Viết test trượt trước trong `tests/safety.api.test.js` gửi payload ~200 KB và ~2 MB tới `POST /api/bookings`, kỳ vọng `413` kèm thông báo lỗi tiếng Việt và không lưu vào CSDL (`evidence/02-test-red.txt`: 27 pass, 1 fail).
- Thêm `MAX_BOOKING_BODY_BYTES = 16 * 1024` và hàm `readLimitedBody` trong `server/index.js` chỉ áp dụng cho `POST /api/bookings`: khi vượt 16 KB sẽ ngừng tích lũy bộ đệm và trả `413 {"error":"Dữ liệu gửi lên quá lớn"}`.
- Chạy `npm test`: **28/28 test đạt** (`evidence/03-test-green.txt`).

## 4. Kiểm tra `git diff --stat`

Kết quả lưu ở `evidence/04-git-diff-stat.txt`:

```text
 server/index.js          | 27 +++++++++++++++++++++++++--
 tests/safety.api.test.js | 23 +++++++++++++++++++++++
 2 files changed, 48 insertions(+), 2 deletions(-)
```

**Đánh giá phạm vi**: Chỉ đúng 2 tệp (`server/index.js` và `tests/safety.api.test.js`) thay đổi để sửa lỗi #1 và bổ sung test tương ứng. Không có tệp nào bị đổi ngoài phạm vi; toàn bộ các phát hiện #2–#8 đều được giữ nguyên.

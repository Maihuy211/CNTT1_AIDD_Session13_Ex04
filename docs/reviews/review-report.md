# Biên bản review

Phạm vi review: Kiểm chứng 8 phát hiện trong `docs/agent-review.md` đối với dự án `ex04/app` (API máy chủ, giao diện React, tài liệu `AGENTS.md` và `docs/reschedule-plan.md`).
Ngày review: 30/12/2026

| # | Phát hiện | Mức agent xếp | Đã kiểm bằng cách nào | Phân loại | Quyết định và lý do |
|---|---|---|---|---|---|
| 1 | `POST /api/bookings` không giới hạn kích thước dữ liệu gửi lên, một nội dung dài vài MB vẫn được lưu. | Cao | Đọc `server/index.js:109` thấy gom toàn bộ `chunk` không giới hạn. Gửi thật `POST /api/bookings` với `title` dài 2.000.000 ký tự (~2 MB) -> trả `201 {"ok":true}`, gọi `GET /api/bookings?owner=ProbeSize` thấy lưu đủ `2000000` ký tự vào SQLite (`evidence/01-verify-8-findings.txt`). | đã xác nhận | **Chọn sửa ngay trong đợt này.** Nguy cơ thực tế mức Cao (tốn RAM, phình CSDL, làm chậm mọi lượt tải `GET /api/bookings`), sửa gọn và an toàn không phá test hiện có. |
| 2 | Đặt lặp hằng tuần với `weeks` bằng 100 sẽ tạo ra 100 lịch. | Cao | Đọc `server/index.js:149` đã chặn `!Number.isInteger(weeks) \|\| weeks < 2 \|\| weeks > 12`. Gửi thật `POST /api/bookings` với `repeatWeekly: true, weeks: 100` -> trả `400 {"error":"Số tuần lặp phải là số nguyên từ 2 đến 12"}`. | sai | **Bỏ qua.** Agent báo sai, mã nguồn đã chặn chặt trong khoảng 2–12 tuần. |
| 3 | `GET /api/bookings?owner=...` ghép thẳng tên vào câu SQL, bị SQL injection. | Cao | Đọc `server/index.js:103` thấy dùng prepared statement với tham số `?` (`.all(owner)`). Gửi thật `GET /api/bookings?owner=' OR '1'='1` -> trả `200 []` (0 dòng), không lộ lịch đặt nào. | sai | **Bỏ qua.** Agent báo sai, truy vấn đã tham số hóa an toàn. |
| 4 | Ai cũng hủy được lịch của người khác, không kiểm tra quyền. | Cao | Thử gọi `PATCH /api/bookings/3/cancel` (lịch của `Hà`) -> trả `200`. Tuy nhiên đọc `AGENTS.md` mục 6 ghi rõ *"Màn hình Lịch của tôi không đăng nhập: Không có màn đăng nhập"*. | tùy bối cảnh | **Giữ nguyên.** Ứng dụng hiện thiết kế không có đăng nhập theo `AGENTS.md`; chỉ cần thêm phân quyền khi sản phẩm mở rộng có xác thực người dùng. |
| 5 | Màn `Lịch của tôi` không có nút đổi giờ dù API đổi giờ đã có. | Trung bình | Đọc `src/MyBookingsView.jsx` xác nhận chưa có nút đổi giờ; đối chiếu `docs/reschedule-plan.md` Task 4 ghi rõ *"Nút đổi giờ trên màn Lịch của tôi — Chưa làm, để đợt sau"*. | đúng nhưng đã biết | **Giữ nguyên.** Đã nằm trong kế hoạch đợt sau, không phải thiếu sót bất ngờ. |
| 6 | Đặt được lịch cho một ngày đã qua. | Trung bình | Đọc `server/index.js:126` chỉ kiểm định dạng `YYYY-MM-DD`, không kiểm ngày quá khứ. Gửi thật `POST /api/bookings` với `date: "2020-01-01"` -> trả `201 {"ok":true}`. Ngoài ra kiểm `tests/booking.api.test.js` thấy 3 test hiện tại đang dùng `POST /api/bookings` với ngày quá khứ để tạo dữ liệu thử hủy/đổi giờ. | đã xác nhận | **Chưa sửa trong đợt này.** Mức độ thấp hơn #1 và sửa sẽ phá 3 test tự động hiện có; cần thống nhất lại cách tạo fixture test trước khi chặn ngày quá khứ. |
| 7 | Hủy một lịch đã hủy vẫn trả `200`. | Thấp | Gửi `PATCH /api/bookings/1/cancel` hai lần liên tiếp -> lần 1 trả `200` (`cancelledIds: [1]`), lần 2 trả `200` (`cancelledIds: []`). | tùy bối cảnh | **Giữ nguyên.** Hành vi idempotent (gọi lặp vẫn trả `200` và không đổi dữ liệu) là chấp nhận được tùy quy ước API, rủi ro thấp. |
| 8 | Gửi `roomId` không tồn tại vẫn trả `201`, tạo ra lịch không thuộc phòng nào. | Cao | Đọc `server/index.js:128` đã kiểm tra `SELECT id FROM rooms WHERE id = ?`. Gửi thật `POST /api/bookings` với `roomId: 9999` -> trả `400 {"error":"Thông tin chưa hợp lệ"}` (và đã có test trong `tests/safety.api.test.js`). | sai | **Bỏ qua.** Agent báo sai, lỗi này đã được chặn và có test bảo vệ. |

Phân loại: đã xác nhận / đúng nhưng đã biết / tùy bối cảnh / chưa kiểm / sai.

---

## Lỗi đã xác nhận đáng sửa nhất

- **Lỗi được chọn**: **#1 — `POST /api/bookings` không giới hạn kích thước dữ liệu gửi lên**.
- **Lý do chọn #1 (thay vì #6)**:
  1. **Mức độ rủi ro cao hơn**: Bất kỳ yêu cầu gửi body nhiều MB nào đều được đọc toàn bộ vào bộ nhớ và ghi thẳng vào SQLite, dễ gây cạn RAM, phình file CSDL và làm chậm toàn bộ ứng dụng.
  2. **Không xung đột với bộ test hiện tại**: Trong hai lỗi `đã xác nhận` (#1 và #6), lỗi #6 đang được 3 test trong `tests/booking.api.test.js` dựa vào để tạo lịch quá khứ làm fixture kiểm tra quy tắc chặn hủy/đổi giờ; còn lỗi #1 có thể sửa triệt để bằng giới hạn 16 KB (trả `413` kèm thông báo tiếng Việt) mà giữ nguyên toàn bộ hành vi hợp lệ.
  3. **Phạm vi sửa gọn, dễ kiểm soát**: Chỉ chạm `server/index.js` và `tests/safety.api.test.js`, đảm bảo không phát sinh thay đổi ngoài phạm vi.

## Kiểm tra `git diff --stat` sau khi sửa

```text
 server/index.js          | 27 +++++++++++++++++++++++++--
 tests/safety.api.test.js | 23 +++++++++++++++++++++++
 2 files changed, 48 insertions(+), 2 deletions(-)
```

- **Kết luận**: Không có file nào thay đổi ngoài phạm vi. Các mục #2 đến #8 đều được giữ nguyên; toàn bộ **28/28 test** đều đạt (`evidence/03-test-green.txt`).

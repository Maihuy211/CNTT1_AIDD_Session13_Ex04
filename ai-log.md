# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Hãy soạn các yêu cầu thử cho cả 8 phát hiện trong `docs/agent-review.md` để mình tự chạy kiểm chứng trên `ex04/app`, đồng thời kiểm tra đối chiếu với `AGENTS.md` và `docs/reschedule-plan.md`. Chưa sửa bất kỳ dòng mã nào. | Đề xuất bộ 8 phép thử tương ứng từng phát hiện (payload 2 MB, `weeks: 100`, `owner=' OR '1'='1`, hủy lịch của Hà, kiểm `MyBookingsView.jsx` & `reschedule-plan.md`, đặt ngày `2020-01-01`, hủy lặp 2 lần, `roomId: 9999`). | Tự chạy cả 8 phép thử trên máy chủ thật và ghi kết quả vào `evidence/01-verify-8-findings.txt`; phân loại đầy đủ 8 mục vào `docs/reviews/review-report.md`. |
| 2 | Chỉ sửa duy nhất lỗi #1 (`POST /api/bookings` không giới hạn kích thước dữ liệu gửi lên): viết test trượt trước trong `tests/safety.api.test.js` kiểm tra gửi payload > 16 KB (200 KB và 2 MB) trả `413` kèm thông báo tiếng Việt và không lưu CSDL, sau đó sửa đúng `POST /api/bookings` trong `server/index.js`. Không chạm các mục khác. | Thêm test trong `tests/safety.api.test.js` (chạy trước khi sửa trượt 1/28) và thêm hàm `readLimitedBody` với ngưỡng `16 * 1024` byte cho `POST /api/bookings` trong `server/index.js`. | Chạy `npm test` (28/28 pass, `evidence/03-test-green.txt`) và đọc `git diff --stat` (`evidence/04-git-diff-stat.txt`) xác nhận chỉ đúng 2 file thay đổi, không chạm mục nào khác. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Bản báo cáo ban đầu của agent (`docs/agent-review.md`) xếp tới 5 lỗi mức "Cao", nhưng thực tế có **3 phát hiện sai hoàn toàn** (#2, #3, #8 đã được xử lý sẵn trong mã nguồn), 1 phát hiện **tùy bối cảnh** (#4 vì `AGENTS.md` quy định không có đăng nhập) và 1 phát hiện **đúng nhưng đã biết** (#5 nằm trong Task 4 của `docs/reschedule-plan.md`). Nếu làm theo ý định ban đầu "sửa hết đi" thì sẽ sửa sai hoặc phá vỡ thiết kế và test hiện có (đặc biệt nếu vội chặn ngày quá khứ ở #6).
- Phát hiện bằng cách nào: Đọc trực tiếp `server/index.js`, `AGENTS.md`, `docs/reschedule-plan.md`, `tests/booking.api.test.js` và tự chạy thực tế cả 8 yêu cầu thử trên máy chủ (`evidence/01-verify-8-findings.txt`).
- Đã xử lý và kiểm lại ra sao: Phân loại rõ từng phát hiện trong `docs/reviews/review-report.md`, chỉ giao sửa duy nhất lỗi #1 có kiểm chứng red -> green test, và đối chiếu `git diff --stat` để đảm bảo phạm vi sửa tuyệt đối sạch.

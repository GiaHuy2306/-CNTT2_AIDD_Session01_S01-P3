# Nhật ký phản biện báo cáo tuần

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
| --- | --- | --- | --- |
| `todo-app/src/report.js` dòng 6, 13 | Giữ | Báo cáo đếm số việc và việc đã xong trên toàn bộ danh sách, rồi hiển thị đủ các chỉ số được yêu cầu. | `node thu_bao_cao.js` cho `Tổng 4 · Xong 1`; `git diff` không thay đổi phần đếm này. |
| `todo-app/src/report.js` dòng 5; `todo-app/src/filters.js` dòng 1-5 | Giữ | Ngày hiện tại được lấy theo giờ địa phương bằng `todayLocal`, đúng quy ước bài. | `node thu_bao_cao.js` chạy với `new Date(2026, 11, 7, 9, 0)`; `git diff` giữ nguyên `todayLocal`. |
| `todo-app/src/report.js` dòng 9-11 | Sửa | Cách sort danh sách gốc của agent làm thay đổi thứ tự lịch sử; lọc việc chưa xong có hạn từ hôm nay rồi sort danh sách tạm để lấy hạn sớm nhất. | Trước sửa `node thu_bao_cao.js` dừng ở lỗi `Cannot read properties of null`; sau sửa in `Trước: T1,T2,T3,T4` và `Sau: T1,T2,T3,T4`. `git diff` cho thấy chỉ sort kết quả `filter`. |
| `todo-app/src/report.js` dòng 10 | Sửa | Việc chưa có hạn (`due: null`) không thể so sánh ngày hay gọi `localeCompare`; loại chúng khỏi ứng viên việc kế tiếp. | Trước sửa `node thu_bao_cao.js` báo lỗi tại `report.js:9`; sau sửa chạy hết và hiện `Gần nhất: Họp nhóm`. |
| `todo-app/src/filters.js` dòng 7-9 | Sửa | Quá hạn nghĩa là ngày hạn trước hôm nay; việc đến hạn hôm nay chưa phải quá hạn. Điều kiện cũ `<= today` đếm sai. | Trước sửa `npm test`: 2/4 đạt, hai test ngày 07/12 sai vì có cả T2; sau sửa `npm test`: 4/4 đạt. Báo cáo ngày 07/12 in `Quá hạn 1`. |
| Đề xuất agent dùng `tasks.sort(...)` trực tiếp trong `todo-app/src/report.js` dòng 9 | Loại bỏ | Không nhận sort tại chỗ vì danh sách này cũng là dữ liệu lịch sử và phải giữ nguyên thứ tự. | `node thu_bao_cao.js` trước sửa dừng trước dòng `Sau`; sau sửa hai dòng đều in `T1,T2,T3,T4`. |

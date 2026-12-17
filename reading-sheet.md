# Bài tập 1: Đọc hiện trạng của GET /tasks và lời người yêu cầu

Họ tên: Đinh Trọng An
Lớp: PTIT_CNTT1

Mức AI: AI-0 (không dùng agent hay công cụ AI). Điền vào chỗ `...`, giữ nguyên các bảng và nhãn.

## Phần A. GET /tasks hôm nay làm gì

Mở terminal trong thư mục `todo-api` của bài này (Git Bash hoặc terminal trong Antigravity), chạy từng lệnh. Cột 2 ghi mã HTTP. Cột 3 ghi các việc trả về theo dạng `#1, #2, #3` (đủ số, theo thứ tự in ra), hoặc mã lỗi (ví dụ `INVALID_JSON`) nếu HTTP là 4xx.

| Lệnh | Mã HTTP | Các việc trả về hoặc mã lỗi |
|---|---|---|
| `node scripts/try-request.js GET /tasks` | 200 | #1, #2, #3, #4, #5, #6 |
| `node scripts/try-request.js GET "/tasks?done=false"` | 200 | #2, #3, #4, #5, #6 |
| `node scripts/try-request.js GET "/tasks?done=maybe"` | 400 | INVALID_QUERY |
| `node scripts/try-request.js GET "/tasks?q=dang nhap"` | 200 | #1, #2, #3, #4, #5, #6 |
| `node scripts/try-request.js GET "/tasks?assignee=3"` | 200 | #1, #2, #3, #4, #5, #6 |

- A6. Hai lệnh cuối cho thấy server hôm nay làm gì với tham số nó không biết (một câu): Server hiện tại bỏ qua các tham số truy vấn chưa hỗ trợ (`q`, `assignee`) và vẫn trả về HTTP 200 cùng toàn bộ danh sách công việc thay vì lọc hay báo lỗi.

## Phần B. Dữ liệu thật

Mở `todo-api/data/tasks.json`. Ghi số việc theo dạng `#1, #2`.

- B1. Việc có tên chứa "đăng nhập": #1, #5
- B2. Việc chưa có hạn (`due_date` là `null`): #4
- B3. Việc của người phụ trách số 3 (`assignee_id` là 3): #1, #5

## Phần C. Lời người yêu cầu thuộc phần nào

Đọc `requester-notes.md`. Mỗi dòng dưới là một lời đã rút gọn. Cột "Thuộc phần" ghi đúng **một** trong bảy chữ: Ô tìm, Bộ lọc, Lỗi, Dạng phản hồi, Ngoài phạm vi, Cách làm, Không liên quan. Cột cuối viết một câu: lời này sẽ thành gì trong spec (một tiêu chí kiểm điều gì, một dòng Ngoài phạm vi, hay bỏ qua vì sao).

| Số | Lời (rút gọn) | Ai nói | Thuộc phần | Thành gì trong spec |
|---|---|---|---|---|
| 1 | Gõ một phần tên việc là phải ra | Hà | Ô tìm | Thành tiêu chí ở phần Ô tìm quy định tìm kiếm khớp theo chuỗi con chứa trong tên việc. |
| 2 | Hay gõ không dấu, có lúc để Caps Lock, có lúc thừa dấu cách | Hà | Ô tìm | Thành tiêu chí chuẩn hóa từ khóa tìm kiếm: bỏ dấu tiếng Việt (kể cả đ/Đ), không phân biệt hoa/thường và rút gọn khoảng trắng thừa ở đầu, cuối và giữa các từ. |
| 3 | Ô tìm chỉ tìm trong tên việc; tìm theo tên người phụ trách thì để lần sau | Chị Linh | Ô tìm | Thành tiêu chí giới hạn ô tìm chỉ so khớp trên trường `title` của việc, đồng thời đưa việc tìm theo tên người phụ trách vào mục Ngoài phạm vi. |
| 4 | Lọc theo người phụ trách, xong hay chưa, hạn từ ngày đến ngày; bật nhiều nút thì phải thỏa hết | Hà | Bộ lọc | Thành đặc tả các bộ lọc theo `assignee_id`, `done`, khoảng `due_date` (từ ngày đến ngày) và quy tắc kết hợp AND khi dùng nhiều điều kiện cùng lúc. |
| 5 | Việc chưa đặt hạn thì không tính là việc có hạn trong tuần | Chị Linh | Bộ lọc | Thành tiêu chí biên trong phần Bộ lọc theo hạn: các việc có `due_date` là `null` phải bị loại khỏi kết quả khi lọc theo khoảng ngày. |
| 6 | Xóa hết chữ trong ô tìm, app vẫn gửi tham số rỗng: hiện cả danh sách | Hà | Ô tìm | Thành tiêu chí xử lý giá trị rỗng ở tham số tìm: khi tham số tìm rỗng thì coi như không áp dụng điều kiện tìm kiếm và trả về toàn bộ danh sách (theo các bộ lọc khác nếu có). |
| 7 | Không tìm thấy gì thì trả mảng rỗng | Hà | Dạng phản hồi | Thành tiêu chí cho trường hợp không có kết quả khớp: endpoint vẫn trả về HTTP 200 với mảng JSON rỗng `[]`. |
| 8 | Gửi tham số mà server không hiểu thì báo lỗi | Hà | Lỗi | Thành quy tắc kiểm tra query params: nếu có tham số không nằm trong danh sách được hỗ trợ thì trả về lỗi HTTP 400 với mã `INVALID_QUERY`. |
| 9 | Phản hồi giữ nguyên dạng như `GET /tasks` hiện nay | Hà | Dạng phản hồi | Thành ràng buộc giữ nguyên cấu trúc JSON đầu ra là mảng các đối tượng việc với đầy đủ các trường như `GET /tasks` hiện tại. |
| 10 | Lần này chưa cần sắp xếp hay chia trang | Chị Linh | Ngoài phạm vi | Thành các gạch đầu dòng trong mục Ngoài phạm vi của spec: chưa hỗ trợ sắp xếp (sort) và chia trang (pagination), giữ nguyên thứ tự mặc định hiện nay. |
| 11 | Chiều nay ai đi lấy bánh sinh nhật cho Bình | An | Không liên quan | Bỏ qua khi viết spec vì đây là trao đổi sinh hoạt cá nhân trong nhóm chat, không liên quan đến yêu cầu phần mềm. |

## Phần D. Điều chưa ai nói

Ghi ít nhất 3 điều mà `requester-notes.md` **không** nói nhưng spec phải chốt (agent sẽ hỏi bạn, hoặc bạn tự quyết). Mỗi điều một gạch đầu dòng, viết thành câu hỏi.

- Tên chính xác của các tham số truy vấn mới trên `GET /tasks` (ví dụ `q`, `assignee_id` hay `assignee`, `due_from`/`due_to` hay `from`/`to`) sẽ được đặt là gì để cập nhật vào `docs/api.md`?
- Khi lọc theo hạn "từ ngày ... đến ngày ...", hệ thống có cho phép chỉ truyền một mốc ngày (chỉ `từ ngày` hoặc chỉ `đến ngày`), hai mốc ngày có tính biên đóng (bao gồm cả hai ngày đầu cuối) hay không, và nếu ngày bắt đầu lớn hơn ngày kết thúc thì trả lỗi 400 `INVALID_QUERY` hay mảng rỗng `[]`?
- Nếu người dùng gửi các tham số bộ lọc với giá trị rỗng (ví dụ `?assignee=` hoặc `?due_from=`), truyền trùng cùng một tham số nhiều lần, hoặc gửi ô tìm chỉ toàn dấu cách (ví dụ `?q=%20%20`), server sẽ bỏ qua tham số rỗng như ô tìm hay báo lỗi 400 `INVALID_QUERY`?
- Khi giá trị bộ lọc sai kiểu/định dạng (ví dụ `assignee` không phải số nguyên dương, ngày không đúng định dạng `YYYY-MM-DD` hoặc ngày không có thật như `2026-02-30`) hoặc `assignee_id` là số hợp lệ nhưng không tồn tại trong `data/members.json`, server phải trả về lỗi 400 `INVALID_QUERY` hay trả về mảng rỗng `[]`?

## Phần E. Preset quyền (không bắt buộc, chỉ khi đã cài Antigravity)

Mở Settings > General > Global Permissions > Permission preset, ghi preset đang chọn (Request Review, Auto hoặc Turbo): (mục không bắt buộc — chưa kiểm tra trực tiếp trên giao diện Settings)

## Tự kiểm trước khi nộp

- [x] Chạy `node check-sheet.js` (đứng ở thư mục bài, nơi có tệp này): mọi dòng phải là `Đạt`.
- [x] Phần A khớp đúng điều bạn thấy khi tự chạy lệnh (công cụ cũng chạy lại các lệnh đó để so).
- [x] Phần C mỗi dòng chỉ một chữ trong bảy chữ đã cho.
- [x] Phần D là câu hỏi mà `requester-notes.md` thật sự không trả lời.

# Giả định và ràng buộc (Câu hỏi [[01-Clarifying-Questions]])
###### Xác thực, phân quyền
1. ==🟡Dùng cơ chế **Admin tạo tài khoản hoặc gửi link mời qua Email (Invite-only)**.==
2. 
3. ==🟡3 vai trò được tách riêng==
4. ==🟡**Admin/Sếp** (toàn quyền hệ thống + xem báo cáo mọi dự án), **Manager** (tạo dự án, thêm thành viên, quản lý toàn bộ task trong dự án mình phụ trách), và **Member** (xem dự án được tham gia, cập nhật trạng thái task của mình, bình luận)==
5. ==🟡**Project-scoped** — Nhân viên chỉ thấy các dự án mà mình là thành viên. Riêng Sếp/Admin thấy toàn bộ dự án để theo dõi tổng thể.==
###### Cấu trúc, Công việc
1. ==🟡Giới hạn **tối đa 1 cấp** (`Project → Task → Subtask`)==
2. ==🟡Mỗi task hoặc subtask chỉ có **1 người chịu trách nhiệm chính (Single Assignee)**==
3. ==🟡Subtask được phép giao cho người khác với người làm task cha.==
4. ==🟡**Chặn đóng task cha** nếu vẫn còn subtask chưa hoàn thành. Tuy nhiên, khi tất cả subtask đã xong, hệ thống **không tự động đóng task cha** mà chỉ hiện gợi ý/thông báo để người phụ trách task cha vào kiểm tra lần cuối rồi tự bấm hoàn thành.==
###### Trang thái, Sự phụ thuộc
1. ==🟡Cố định 4 trạng thái  toàn hệ thống (`To Do` → `In Progress` → `In Review` → `Done`)==
2. ==🟡Cho phép kéo thả linh hoạt trên bảng Kanban==
3. Với quy tắc _"phải làm xong việc trước mới làm được việc sau"_:
	- ==🟡Chặn cứng (Hard block) và kèm thông báo rõ _"Đang bị chặn bởi Task #[Tên task]"==
	- ==🟡Hệ thống tự động kiểm tra đồ thị phụ thuộc (Cycle Detection) trước khi lưu; nếu phát hiện vòng lặp (A → B → A) sẽ báo lỗi ngay lập tức.==
	- ==🟡Cho phép 1 task phụ thuộc vào **nhiều** task trước cùng lúc==
###### Hệ thống thông báo
1. ==🟡Chỉ gửi thông báo ở **4 sự kiện thực sự cần hành động** để tránh spam: (1) Được giao việc mới, (2) Thay đổi deadline, (3) Task tiền đề vừa hoàn thành (để người làm task sau biết mà bắt đầu), và (4) Được `@tag` tên trong bình luận==
2. ==🟡Gồm Người được giao việc (Assignee) và Người tạo/Quản lý task đó==
3. ==🟡Bản MVP làm **In-app Notification (hình quả chuông real-time trên web)** kết hợp **gửi Email cho các cảnh báo quan trọng** (như mới được giao việc hoặc sắp quá hạn 24h)==
4. Đã có câu trả lời
###### Tìm kiếm, Lọc, Báo cáo
1. ==🟡Tìm kiếm theo **Tên task, Mã task**; Bộ lọc kết hợp theo **Dự án, Trạng thái, Người thực hiện, Khoảng thời gian Deadline**==
2. ==🟡Chỉ cần thiết kế **Database Indexing** chuẩn (trên PostgreSQL/MySQL) kết hợp phân trang (Pagination) là tìm kiếm dưới 100ms, chưa cần tốn tiền thuê server chạy Elasticsearch==
3. ==🟡Xây dựng 1 màn hình **Executive Dashboard** gồm 3 khối thông tin cốt lõi:==
	- ==🟡Thanh tiến độ `% hoàn thành` của từng dự án==
	- ==🟡Danh sách **Top công việc đang quá hạn (Overdue)** để sếp xử lý điểm nghẽn ngay==
	- ==🟡Biểu đồ **Phân bổ khối lượng việc (Workload)** xem nhân viên nào đang quá tải, ai đang rảnh==
4. ==🟡Cập nhật dữ liệu real-time ngay trên web và có sẵn 1 nút **Export Excel (CSV)** để sếp tải về kẹp vào slide họp giao ban==




# TÀI LIỆU ĐẶC TẢ YÊU CẦU PHẦN MỀM (SRS) – DỰ ÁN TASKHUB
**Phiên bản:** 0.1 (Draft – MVP) | **Quy mô sử dụng:** Nội bộ 20–50 nhân sự
## 1. Mục tiêu sản phẩm (Product Objectives)
Xây dựng ứng dụng web quản lý công việc nội bộ **TaskHub** giúp doanh nghiệp quy mô 20–50 người:
- Tập trung hóa việc giao việc, theo dõi tiến độ và quản lý phụ thuộc giữa các công việc trên một nền tảng duy nhất.
- Loại bỏ tình trạng trễ hạn do thiếu thông tin cập nhật hoặc bỏ sót công việc tiền đề.
- Cung cấp cái nhìn trực quan, tức thời (real-time) về tiến độ dự án và khối lượng công việc cho cấp quản lý/lãnh đạo để kịp thời điều phối nhân sự.
## 2. Phạm vi sản phẩm (Scope)
### Trong phạm vi (In-Scope – Phase 1 MVP)
- **Xác thực & Phân quyền:** Đăng nhập bằng tài khoản được cấp/mời qua email; phân quyền 3 vai trò (`Admin/Sếp`, `Manager`, `Member`).
- **Quản lý Dự án & Công việc:** Tạo dự án, phân bổ thành viên; quản lý Task và Subtask (tối đa 1 cấp); gán 1 người phụ trách chính cho mỗi việc.
- **Quy trình & Phụ thuộc:** 4 trạng thái cố định (`To Do`, `In Progress`, `In Review`, `Done`); ràng buộc phụ thuộc chặn cứng (Hard block) và chống vòng lặp (Cycle Detection).
- **Thông báo:** Thông báo trực tiếp trên web (In-app real-time) và qua Email cho các sự kiện quan trọng.
- **Tìm kiếm & Lọc:** Tìm kiếm theo tên/mã việc; lọc đa tiêu chí kèm phân trang.
- **Báo cáo:** Màn hình Executive Dashboard cho Sếp/Admin và xuất báo cáo định dạng Excel/CSV.
### Ngoài phạm vi (Out-of-Scope – Dời sang Phase 2+)
- Tự đăng ký tài khoản công khai (Public Self-registration) hoặc đăng nhập SSO (Google/Microsoft).
- Subtask lồng nhau nhiều hơn 1 cấp hoặc gán nhiều người cùng lúc cho 1 task.
- Tự định nghĩa quy trình trạng thái (Custom Workflow) riêng cho từng dự án.
- Tích hợp bắn thông báo sang ứng dụng chat bên thứ ba (Zalo, Slack, Microsoft Teams).
- Biểu đồ Gantt, chấm công/theo dõi thời gian làm việc (Time Tracking), và ứng dụng di động (Mobile App).
## 3. Danh sách Yêu cầu chức năng (Functional Requirements – FR)
| **Mã**    | **Nhóm chức năng**     | **Mô tả yêu cầu chi tiết**                                                                                                                                                                                                                                                                      |
| --------- | ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **FR-01** | Xác thực (Auth)        | Hệ thống chỉ cho phép tạo tài khoản thông qua lời mời (Invite link qua email) hoặc do `Admin` tạo trực tiếp. Người dùng đăng nhập bằng Email và Mật khẩu, có chức năng đổi/quên mật khẩu.                                                                                                       |
| **FR-02** | Phân quyền (RBAC)      | Hệ thống phân tách 3 vai trò: `Admin/Sếp` (toàn quyền hệ thống, xem mọi dự án & báo cáo), `Manager` (tạo/quản lý dự án được giao, thêm thành viên, CRUD task), `Member` (xem dự án tham gia, cập nhật trạng thái task của mình, bình luận).                                                     |
| **FR-03** | Quản lý Dự án          | `Manager` và `Admin` có thể tạo, sửa, lưu trữ (archive) dự án và thêm/xóa thành viên. `Member` chỉ nhìn thấy các dự án mà mình thuộc danh sách thành viên (Project-scoped).                                                                                                                     |
| **FR-04** | Quản lý Task & Subtask | Cho phép tạo Task trong dự án và chia nhỏ thành Subtask với độ sâu **tối đa 1 cấp**. Mỗi Task/Subtask chỉ gán cho **1 người thực hiện (Single Assignee)**; Subtask có thể giao cho người khác với người làm Task cha.                                                                           |
| **FR-05** | Ràng buộc Cha – Con    | Hệ thống **chặn** không cho chuyển Task cha sang trạng thái `Done` nếu vẫn còn ít nhất 1 Subtask chưa `Done`. Khi toàn bộ Subtask đã `Done`, hệ thống hiển thị gợi ý nhắc người phụ trách Task cha kiểm tra và tự đóng việc.                                                                    |
| **FR-06** | Trạng thái công việc   | Mọi Task/Subtask sử dụng bộ 4 trạng thái cố định: `To Do` → `In Progress` → `In Review` → `Done`. Cho phép cập nhật trạng thái qua giao diện chi tiết hoặc kéo-thả trên bảng Kanban.                                                                                                            |
| **FR-07** | Phụ thuộc công việc    | Cho phép thiết lập 1 Task phụ thuộc vào 1 hoặc nhiều Task tiền đề. Hệ thống **chặn cứng** không cho chuyển Task sau sang `In Progress`/`Done` nếu Task tiền đề chưa `Done` (hiển thị rõ mã Task đang chặn). Tự động kiểm tra và **chặn tạo vòng lặp phụ thuộc** (Cycle Detection) ngay khi lưu. |
| **FR-08** | Thông báo              | Gửi thông báo In-app (real-time) cho `Assignee` và `Người tạo/Manager` khi xảy ra 4 sự kiện: (1) Được giao việc mới, (2) Thay đổi deadline, (3) Task tiền đề vừa `Done`, (4) Được `@tag` trong bình luận. Gửi kèm Email khi được giao việc mới hoặc task sắp quá hạn 24 giờ.                    |
| **FR-09** | Tìm kiếm & Lọc         | Cho phép tìm kiếm nhanh theo Tên task hoặc Mã task. Hỗ trợ lọc kết hợp theo: Dự án, Trạng thái, Người thực hiện, và Khoảng thời gian Deadline. Kết quả hiển thị có phân trang (Pagination).                                                                                                     |
| **FR-10** | Báo cáo & Xuất file    | Màn hình Executive Dashboard (dành cho `Admin/Sếp`) hiển thị real-time: (1) Tỷ lệ `% hoàn thành` từng dự án, (2) Danh sách công việc quá hạn (Overdue), (3) Biểu đồ phân bổ khối lượng việc (Workload) theo từng nhân sự. Hỗ trợ nút xuất dữ liệu ra file Excel/CSV.                            |
## 4. Danh sách Yêu cầu phi chức năng (Non-Functional Requirements – NFR)
|**Mã**|**Tiêu chí**|**Yêu cầu cụ thể**|
|---|---|---|
|**NFR-01**|Hiệu năng (Performance)|Thời gian phản hồi API tìm kiếm và lọc công việc phải **dưới 300ms** ở mức dữ liệu 50.000 tasks (sử dụng Database Indexing và Pagination). Thời gian tải trang ban đầu dưới 2 giây.|
|**NFR-02**|Bảo mật (Security)|Mật khẩu bắt buộc mã hóa một chiều (Bcrypt/Argon2). Toàn bộ giao tiếp qua HTTPS. Kiểm soát phân quyền chặt chẽ ở tầng Backend API (ngăn chặn lỗ hổng IDOR khi người dùng tự sửa ID dự án/task trên URL).|
|**NFR-03**|Toàn vẹn dữ liệu|Mọi thao tác cập nhật trạng thái liên quan đến ràng buộc Cha – Con và Phụ thuộc phải xử lý trong Database Transaction để tránh xung đột dữ liệu khi nhiều người cập nhật cùng lúc.|
|**NFR-04**|Khả năng sử dụng (Usability)|Giao diện tối ưu cho màn hình Desktop/Laptop (độ phân giải từ 1280px trở lên). Các thông báo lỗi nghiệp vụ (như bị chặn bởi task tiền đề hoặc trùng vòng lặp) phải hiển thị rõ nguyên nhân và mã task liên quan.|
|**NFR-05**|Độ sẵn sàng & Sao lưu|Hệ thống đảm bảo thời gian hoạt động (Uptime) tối thiểu **99.5%** trong khung giờ hành chính. Cơ sở dữ liệu được sao lưu tự động (Automated Backup) định kỳ hàng ngày.|

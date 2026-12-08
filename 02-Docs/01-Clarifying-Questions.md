Các câu hỏi làm rõ yêu cầu:
##### Xác thực, phân quyền
1. "Nhân viên vào tạo tài khoản" là cho phép tự đăng ký công khai (Self-registration) hay phải do Admin mời qua email?
2. Nếu cho tự đăng ký, có giới hạn theo tên miền email công ty (ví dụ `@company.com`) hoặc cần Admin duyệt trước khi vào hệ thống không?
3. Trong đề tài gồm 3 vai trò: Nhân Viên - Quản Lý - Sếp thì "Sếp" và "Quản lý" là cùng một vai trò (Role) hay tách riêng?
4. Cụ thể ở từng thao tác (tạo/xóa dự án, tạo/sửa/xóa task, giao việc, xem báo cáo), quyền của từng vai trò khác nhau như thế nào?
5. Một nhân viên có được xem danh sách dự án và công việc của các team khác không, hay chỉ thấy những dự án mà họ được thêm vào làm thành viên?

##### Cấu trúc, Công việc
1. Độ sâu tối đa của subtask là mấy cấp? Chỉ cần 1 cấp (Task → Subtask) hay cho phép lồng nhau vô hạn (Subtask chứa Subtask)?
2. Một công việc (hoặc việc con) chỉ giao cho **1 người chịu trách nhiệm chính (Single Assignee)** hay có thể giao cho **nhiều người cùng lúc**?
3. Một việc con có thể giao cho người khác với người làm việc cha không?
4. Khi tất cả việc con đã hoàn thành, việc cha có tự động chuyển sang trạng thái "Hoàn thành" không? Ngược lại, hệ thống có chặn không cho đóng việc cha nếu vẫn còn việc con chưa xong không?

###### Trang thái, Sự phụ thuộc
1. Các trạng thái là cố định toàn hệ thống (ví dụ: _To Do → In Progress → Review → Done_) hay mỗi Quản lý được tự định nghĩa trạng thái riêng cho dự án của họ?
2. Có quy định luồng chuyển trạng thái bắt buộc không (ví dụ: không được nhảy thẳng từ _To Do_ sang _Done_ mà bỏ qua _Review_)?
3. Với quy tắc _"phải làm xong việc trước mới làm được việc sau"_:
	- Hệ thống sẽ **chặn cứng (Hard block)** không cho chuyển trạng thái việc sau sang _In Progress_/_Done_, hay chỉ **cảnh báo mềm (Soft warning)**?
	- Nếu xảy ra phụ thuộc vòng lặp (A phụ thuộc B, B phụ thuộc C, C lại phụ thuộc A) thì hệ thống cần chặn ngay lúc thiết lập quan hệ, đúng không?
	- Một việc có thể phụ thuộc vào **nhiều** việc trước cùng lúc không?

##### Hệ thống thông báo
1. Cụ thể những sự kiện nào được coi là _thay đổi quan trọng_? (Ví dụ: được giao việc mới, đổi hạn chót, đổi trạng thái, có bình luận/tag tên, hay việc bị chặn đã hoàn thành?)
2. _Người liên quan_ bao gồm những ai: Người được giao việc, Người tạo việc, Quản lý dự án, hay có thêm danh sách "Người theo dõi" (Watchers)?
3. Hệ thống chỉ cần thông báo ngay trên web (In-app notification dạng hình quả chuông / real-time), hay cần gửi cả **Email**, hoặc tích hợp bắn tin nhắn sang **Slack / Zalo / Microsoft Teams**?
4. Người dùng có cần tính năng tắt bớt loại thông báo để tránh bị spam không?

##### Tìm kiếm, Lọc, Báo cáo
1. Nhân viên cần tìm kiếm theo những trường nào (tên việc, mô tả, tên người làm, mã task) và lọc kết hợp theo những tiêu chí nào (trạng thái, độ ưu tiên, dự án, khoảng thời gian deadline)?
2. Với đội 20–50 người, ước tính dữ liệu tích lũy trong 1–2 năm khoảng bao nhiêu nghìn task để bên kỹ thuật chọn giải pháp đánh chỉ mục (Database Indexing hay Full-text Search)?
3. Sếp cần xem những chỉ số cụ thể nào trên màn hình báo cáo tiến độ (ví dụ: % hoàn thành dự án, số lượng task quá hạn, biểu đồ phân bổ khối lượng công việc theo từng nhân viên)?
4. Có cần tính năng **xuất file (Excel / PDF)** để gửi họp giao ban không, và dữ liệu báo cáo cần cập nhật real-time hay chỉ cần tổng hợp theo ngày?

Các lưu ý khi phỏng vấn khách hàng:
- Nhóm thành các mục cần hỏi và hỏi theo luồng sử dụng (Đăng nhập --> Tạo việc --> Làm việc --> Báo cáo)
- Hãy đi kèm với **phương án đề xuất mặc định**
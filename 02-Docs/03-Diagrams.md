### Bảng tổng quan 8 Use Case lõi 
(Mapping với SRS từ [[02-SRS-TaskHub]])

|**Mã UC**|**Tên Use Case**|**Actor chính**|**Tham chiếu SRS**|**Điểm kỹ thuật trọng tâm**|
|---|---|---|---|---|
|**UC01**|Đăng ký qua lời mời & Đăng nhập|Admin, Member, Manager|FR-01, FR-02, NFR-02|Invite token có hạn, mã hóa Bcrypt/Argon2, JWT/Session|
|**UC02**|Quản lý Dự án & Thành viên|Admin, Manager|FR-02, FR-03, NFR-02|Project-scoped visibility, chống lỗ hổng IDOR|
|**UC03**|Quản lý Task & Subtask|Admin, Manager|FR-04, NFR-03|Self-referencing (`parent_id`), chặn độ sâu lớn hơn 1 cấp|
|**UC04**|Chuyển đổi trạng thái Task|Member, Manager, Admin|FR-05, FR-06, FR-07, NFR-03|Hard block, DB Transaction chống xung đột đồng thời|
|**UC05**|Thiết lập phụ thuộc giữa các Task|Manager, Admin|FR-07, NFR-03|Thuật toán phát hiện chu trình (Cycle Detection - DFS/BFS)|
|**UC06**|Nhận & Quản lý Thông báo|Hệ thống, Tất cả User|FR-08|WebSocket/SSE (In-app), Async Queue + Cronjob (Email)|
|**UC07**|Tìm kiếm & Lọc Task|Member, Manager, Admin|FR-03, FR-09, NFR-01|Composite Indexing, Pagination, phản hồi dưới 300ms|
|**UC08**|Xem Báo cáo tiến độ & Xuất file|Admin/Sếp|FR-10, NFR-01|Aggregation query real-time, Streaming Export CSV/Excel|
### Đặc tả chi tiết 8 Use Case lõi
#### UC01: Đăng ký qua lời mời & Đăng nhập
- **Actor:** Admin (người mời), Nhân viên chưa có tài khoản / Đã có tài khoản.
- **Điều kiện tiên quyết:** Admin đã đăng nhập (với luồng mời); Nhân viên có email hợp lệ.
- **Luồng chính (Main Flow):**
    1. Admin nhập email và chọn vai trò (`Manager` hoặc `Member`) để tạo lời mời; hệ thống sinh token mời (hết hạn sau 24–48 giờ) và gửi link qua email.
    2. Nhân viên bấm link mời, nhập họ tên và mật khẩu mới để kích hoạt tài khoản.
    3. Nhân viên đăng nhập bằng Email và Mật khẩu; hệ thống xác thực và trả về phiên làm việc kèm thông tin phân quyền (Role).
- **Luồng ngoại lệ (Cố vấn lưu ý):**
    - Link mời hết hạn hoặc đã sử dụng → báo lỗi và yêu cầu Admin gửi lại.
    - Nhập sai mật khẩu liên tiếp (ví dụ quá 5 lần) → áp dụng rate-limit / khóa tạm thời để chống brute-force.
    - Người ngoài cố truy cập endpoint đăng ký không có invite token hợp lệ → chặn `403 Forbidden`.
#### UC02: Quản lý Dự án & Thành viên
- **Actor:** Admin, Manager.
- **Điều kiện tiên quyết:** Người dùng đã đăng nhập với vai trò `Admin` hoặc `Manager`.
- **Luồng chính (Main Flow):**
    1. Actor tạo dự án mới (tên dự án, mô tả, ngày bắt đầu/kết thúc dự kiến) hoặc chỉnh sửa/lưu trữ (archive) dự án hiện có.
    2. Actor thêm hoặc xóa nhân viên khỏi danh sách thành viên của dự án.
    3. Hệ thống cập nhật quyền nhìn thấy dữ liệu: chỉ thành viên trong danh sách (và Admin) mới thấy dự án này.
- **Luồng ngoại lệ (Cố vấn lưu ý):**
    - `Member` cố gọi trực tiếp API tạo/sửa dự án hoặc đổi ID dự án trên URL để xem dự án khác → Backend bắt buộc kiểm tra quyền sở hữu/thành viên (chống IDOR) và trả `403 Forbidden`.
    - Xóa thành viên đang giữ task chưa `Done` → hệ thống cảnh báo yêu cầu chuyển giao (reassign) các task đó trước hoặc chuyển trạng thái người làm về `Unassigned`.
#### UC03: Quản lý Task & Subtask
- **Actor:** Manager, Admin.
- **Điều kiện tiên quyết:** Dự án đang hoạt động (chưa bị archive); người được giao việc (Assignee) đã là thành viên của dự án.
- **Luồng chính (Main Flow):**
    1. Actor tạo Task trong dự án với các trường: mã task (tự sinh), tiêu đề, mô tả, deadline, và chọn **1 Assignee duy nhất**.
    2. Trong màn hình chi tiết Task, Actor tạo các Subtask (cấp 1); mỗi Subtask cũng được gán cho 1 Assignee (có thể khác người làm Task cha).
    3. Actor có thể sửa thông tin, đổi deadline hoặc xóa Task/Subtask.
- **Luồng ngoại lệ (Cố vấn lưu ý):**
    - Cố gắng tạo Subtask bên trong một Subtask khác (vi phạm độ sâu tối đa 1 cấp) → ẩn nút tạo ở Frontend và chặn cứng `400 Bad Request` ở Backend.
    - Gán Assignee là nhân viên không thuộc dự án → hệ thống từ chối lưu.
#### UC04: Chuyển đổi trạng thái Task
- **Actor:** Member (Assignee), Manager, Admin.
- **Điều kiện tiên quyết:** Task/Subtask đang tồn tại trong dự án mà Actor có quyền thao tác.
- **Luồng chính (Main Flow):**
    1. Actor kéo thả thẻ việc trên bảng Kanban hoặc đổi dropdown trạng thái trong chi tiết việc (`To Do` → `In Progress` → `In Review` → `Done`).
    2. Hệ thống mở Database Transaction, kiểm tra đồng thời ràng buộc phụ thuộc (FR-07) và ràng buộc Cha – Con (FR-05).
    3. Nếu hợp lệ, lưu trạng thái mới, ghi lịch sử thay đổi và kích hoạt sự kiện cho UC06 (nếu task vừa chuyển sang `Done`).
- **Luồng ngoại lệ (Cố vấn lưu ý):**
    - **Bị chặn bởi task tiền đề:** Chuyển sang `In Progress` hoặc `Done` khi ít nhất 1 task tiền đề chưa `Done` → chặn cứng và hiển thị toast báo rõ mã các task đang chặn.
    - **Bị chặn bởi Subtask:** Chuyển Task cha sang `Done` khi vẫn còn Subtask chưa `Done` → chặn cứng và liệt kê số lượng subtask còn lại.
    - **Hoàn thành Subtask cuối cùng:** Hệ thống không tự đóng Task cha mà chỉ hiện gợi ý/thông báo nhắc Assignee của Task cha kiểm tra và tự bấm `Done`.
#### UC05: Thiết lập phụ thuộc giữa các Task
- **Actor:** Manager, Admin.
- **Điều kiện tiên quyết:** Có ít nhất 2 task trong cùng dự án.
- **Luồng chính (Main Flow):**
    1. Tại chi tiết Task B, Actor chọn mục "Phụ thuộc vào (Blocked by)" và chọn 1 hoặc nhiều Task tiền đề (ví dụ Task A).
    2. Hệ thống nạp danh sách cạnh phụ thuộc liên quan và chạy thuật toán phát hiện chu trình (Cycle Detection).
    3. Nếu không phát sinh vòng lặp, hệ thống lưu quan hệ phụ thuộc và hiển thị trạng thái bị chặn trên UI của Task B (nếu Task A chưa `Done`).
- **Luồng ngoại lệ (Cố vấn lưu ý):**
    - Tự phụ thuộc chính mình (Task A phụ thuộc Task A) → chặn ngay `400 Bad Request`.
    - Phát hiện vòng lặp trực tiếp (A → B → A) hoặc gián tiếp nhiều bước (A → B → C → A) → hủy thao tác lưu và trả về thông báo chuỗi vòng lặp để Manager biết đường gỡ.
#### UC06: Nhận & Quản lý Thông báo
- **Actor:** Hệ thống (tự động kích hoạt), Member, Manager, Admin.
- **Điều kiện tiên quyết:** Phát sinh 1 trong 4 sự kiện cốt lõi (giao việc mới, đổi deadline, task tiền đề vừa `Done`, được `@tag` trong bình luận) hoặc tác vụ định kỳ quét task sắp quá hạn 24 giờ.
- **Luồng chính (Main Flow):**
    1. Hệ thống xác định danh sách người liên quan (Assignee, Người tạo/Manager hoặc người bị `@tag`).
    2. Lưu bản ghi thông báo vào DB và đẩy real-time lên biểu tượng quả chuông trên web (In-app Notification).
    3. Với sự kiện _giao việc mới_ hoặc _sắp quá hạn 24h_, hệ thống đẩy tác vụ vào hàng đợi bất đồng bộ (Async Queue) để gửi Email.
    4. Người dùng bấm vào thông báo để chuyển thẳng tới màn hình chi tiết task và đánh dấu đã đọc.
- **Luồng ngoại lệ (Cố vấn lưu ý):**
    - Không tự gửi thông báo cho chính người vừa thực hiện thao tác (tránh spam).
    - Dịch vụ gửi Email gặp sự cố (SMTP lỗi/timeout) → chỉ retry ngầm trong Queue, tuyệt đối không làm lỗi hay treo luồng lưu task chính của người dùng.
#### UC07: Tìm kiếm & Lọc Task
- **Actor:** Member, Manager, Admin.
- **Điều kiện tiên quyết:** Người dùng đã đăng nhập và có quyền truy cập ít nhất 1 dự án.
- **Luồng chính (Main Flow):**
    1. Người dùng nhập từ khóa (Tên task hoặc Mã task) và/hoặc chọn kết hợp các bộ lọc: Dự án, Trạng thái, Người thực hiện, Khoảng thời gian Deadline. 
    2. Backend tự động ghép thêm điều kiện lọc phạm vi dự án của người dùng (trừ Admin), thực thi câu truy vấn có đánh Index kèm phân trang (Pagination).
    3. Frontend hiển thị danh sách kết quả trong thời gian dưới 300ms. 
- **Luồng ngoại lệ (Cố vấn lưu ý):**
    - Không có task nào khớp điều kiện → hiển thị trạng thái trống (Empty State) kèm nút "Xóa bộ lọc" để thao tác lại nhanh.
    - Người dùng chọn khoảng thời gian ngược (Ngày bắt đầu lớn hơn Ngày kết thúc) → chặn ngay ở bộ lọc UI.
#### UC08: Xem Báo cáo tiến độ & Xuất file
- **Actor:** Admin/Sếp.
- **Điều kiện tiên quyết:** Người dùng đăng nhập với vai trò `Admin/Sếp`.
- **Luồng chính (Main Flow):**
    1. Admin mở màn hình Executive Dashboard.
    2. Hệ thống truy vấn tổng hợp dữ liệu real-time để hiển thị 3 khối: (1) Thanh tiến độ `% hoàn thành` từng dự án, (2) Danh sách Task quá hạn (Overdue), (3) Biểu đồ phân bổ khối lượng việc (Workload) theo từng nhân sự.  
    3. Admin chọn bộ lọc thời gian/dự án (nếu cần) và bấm nút **Export Excel/CSV** để tải file báo cáo về máy.
- **Luồng ngoại lệ (Cố vấn lưu ý):**
    - Dự án mới tạo chưa có task nào (`total_tasks = 0`) → xử lý trả về `0%`, tránh lỗi chia cho 0 (Division by zero).
    - `Member` hoặc `Manager` cố truy cập trực tiếp đường dẫn Dashboard hoặc API Export → chặn `403 Forbidden`.


### Biểu đồ Hệ thống – TaskHub (UML via Mermaid)

> **Lưu ý về phân vai:** Vai trò **Quản lý dự án (PM / Admin)** bao gồm quyền điều phối dự án, công việc và xem báo cáo tiến độ (riêng quyền xem báo cáo toàn hệ thống áp dụng cho cấp Sếp/Admin theo SRS).

---

#### 1. Sơ đồ tổng quan Use Case (Use Case Overview)

```mermaid
flowchart LR
    Guest["Khách (Chưa đăng nhập)"]
    Member["Nhân viên (Member)"]
    Manager["Quản lý dự án (PM / Admin)"]

    subgraph TaskHub["Hệ thống quản lý công việc TaskHub"]
        direction TB
        UC01(["UC01: Đăng ký qua lời mời & Đăng nhập"])
        UC02(["UC02: Quản lý Dự án & Thành viên"])
        UC03(["UC03: Quản lý Task & Subtask"])
        UC04(["UC04: Chuyển đổi trạng thái Task"])
        UC05(["UC05: Thiết lập phụ thuộc Task"])
        UC06(["UC06: Nhận & Quản lý Thông báo"])
        UC07(["UC07: Tìm kiếm & Lọc Task"])
        UC08(["UC08: Xem Báo cáo tiến độ & Xuất file"])
    end

    Guest --> UC01

    Member --> UC01
    Member --> UC04
    Member --> UC06
    Member --> UC07

    Manager --> UC01
    Manager --> UC02
    Manager --> UC03
    Manager --> UC04
    Manager --> UC05
    Manager --> UC06
    Manager --> UC07
    Manager --> UC08

    UC03 -.->|"Kích hoạt (giao việc / đổi hạn)"| UC06
    UC04 -.->|"Kích hoạt (task tiền đề Done)"| UC06
```

---

#### 2. Activity Diagram 1: Chuyển đổi trạng thái Task (UC04)

Luồng này minh họa cơ chế **chặn cứng (Hard Block)** cho ràng buộc phụ thuộc và ràng buộc Cha – Con bên trong một Database Transaction.

```mermaid
flowchart TD
    Start(["Bắt đầu: User chọn trạng thái mới cho Task"]) --> AuthCheck{"Có quyền thao tác trên Task?"}

    AuthCheck -->|"Không"| Err403["Trả lỗi 403: Không có quyền truy cập"]
    Err403 --> ShowErr1["UI hiển thị thông báo lỗi & giữ nguyên trạng thái"]
    ShowErr1 --> EndErr1(["Kết thúc (Từ chối)"])

    AuthCheck -->|"Có"| OpenTx["Mở Database Transaction"]
    OpenTx --> TargetCheck{"Trạng thái đích là In Progress hoặc Done?"}

    TargetCheck -->|"Có"| DepCheck{"Tất cả Task tiền đề đã Done?"}
    DepCheck -->|"Chưa"| Rollback1["Rollback Transaction"]
    Rollback1 --> ErrDep["Trả lỗi 409: Đang bị chặn bởi Task tiền đề #XYZ"]
    ErrDep --> ShowErr2["UI hiện Toast báo rõ mã Task đang chặn"]
    ShowErr2 --> EndErr2(["Kết thúc (Bị chặn)"])

    DepCheck -->|"Rồi"| ParentCheck{"Trạng thái đích là Done và là Task cha?"}
    TargetCheck -->|"Không"| UpdateDB["Cập nhật trạng thái mới & ghi lịch sử"]

    ParentCheck -->|"Có"| SubCheck{"Toàn bộ Subtask đã Done?"}
    SubCheck -->|"Chưa"| Rollback2["Rollback Transaction"]
    Rollback2 --> ErrSub["Trả lỗi 409: Còn Subtask chưa hoàn thành"]
    ErrSub --> ShowErr3["UI hiện Toast liệt kê số Subtask còn lại"]
    ShowErr3 --> EndErr3(["Kết thúc (Bị chặn)"])

    SubCheck -->|"Rồi"| UpdateDB
    ParentCheck -->|"Không"| UpdateDB

    UpdateDB --> CommitTx["Commit Transaction"]
    CommitTx --> DoneCheck{"Trạng thái mới là Done?"}

    DoneCheck -->|"Không"| SuccessUI["Trả 200 OK & Cập nhật bảng Kanban"]
    DoneCheck -->|"Có"| LastSubCheck{"Là Subtask cuối cùng vừa Done?"}

    LastSubCheck -->|"Có"| SuggestParent["Gửi gợi ý cho Assignee Task cha kiểm tra & tự đóng"]
    LastSubCheck -->|"Không"| TriggerNoti{"Có Task sau đang chờ Task này?"}
    SuggestParent --> TriggerNoti

    TriggerNoti -->|"Có"| CallUC06["Kích hoạt UC06: Bắn thông báo mở khóa Task sau"]
    TriggerNoti -->|"Không"| SuccessUI
    CallUC06 --> SuccessUI

    SuccessUI --> EndOk(["Kết thúc (Thành công)"])

    classDef success stroke:#2ea043,stroke-width:2px;
    classDef error stroke:#f85149,stroke-width:2px;
    class UpdateDB,CommitTx,SuccessUI,EndOk success;
    class Err403,ErrDep,ErrSub,EndErr1,EndErr2,EndErr3 error;
```

---

#### 3. Activity Diagram 2: Thiết lập phụ thuộc Task có kiểm tra vòng lặp (UC05)

Luồng này đảm bảo đồ thị phụ thuộc luôn là **DAG (Directed Acyclic Graph)**, chặn triệt để tình trạng khóa chết (deadlock) giữa các công việc.

```mermaid
flowchart TD
    Start(["Bắt đầu: PM chọn Task B phụ thuộc vào Task A"]) --> AuthCheck{"User là PM hoặc Admin của dự án?"}

    AuthCheck -->|"Không"| Err403["Trả lỗi 403: Không có quyền thiết lập phụ thuộc"]
    Err403 --> EndErr1(["Kết thúc (Từ chối)"])

    AuthCheck -->|"Có"| SelfCheck{"Task A và Task B có trùng nhau?"}
    SelfCheck -->|"Có"| ErrSelf["Trả lỗi 400: Task không thể tự phụ thuộc chính mình"]
    ErrSelf --> EndErr2(["Kết thúc (Từ chối)"])

    SelfCheck -->|"Không"| ValidCheck{"Cùng dự án & chưa tồn tại quan hệ này?"}
    ValidCheck -->|"Không"| ErrDup["Trả lỗi 400: Quan hệ không hợp lệ hoặc đã tồn tại"]
    ErrDup --> EndErr3(["Kết thúc (Từ chối)"])

    ValidCheck -->|"Có"| OpenTx["Mở Database Transaction"]
    OpenTx --> LoadGraph["Nạp danh sách cạnh phụ thuộc liên quan trong dự án"]
    LoadGraph --> RunCycle["Chạy thuật toán Cycle Detection (DFS/BFS)"]
    RunCycle --> HasCycle{"Phát hiện vòng lặp (ví dụ A -> B -> C -> A)?"}

    HasCycle -->|"Có"| Rollback["Rollback Transaction"]
    Rollback --> ErrCycle["Trả lỗi 409: Phát hiện vòng lặp phụ thuộc"]
    ErrCycle --> ShowCycle["UI hiển thị cảnh báo chuỗi Task gây vòng lặp"]
    ShowCycle --> EndErr4(["Kết thúc (Bị chặn)"])

    HasCycle -->|"Không"| SaveDep["Lưu quan hệ vào bảng task_dependencies"]
    SaveDep --> CommitTx["Commit Transaction"]
    CommitTx --> StatusA{"Task A hiện đã Done chưa?"}

    StatusA -->|"Chưa"| MarkBlocked["Gắn nhãn 'Đang bị chặn' trên thẻ Task B"]
    StatusA -->|"Rồi"| ReturnOk["Trả 201 Created & Cập nhật danh sách phụ thuộc"]
    MarkBlocked --> ReturnOk

    ReturnOk --> EndOk(["Kết thúc (Thành công)"])

    classDef success stroke:#2ea043,stroke-width:2px;
    classDef error stroke:#f85149,stroke-width:2px;
    class SaveDep,CommitTx,ReturnOk,EndOk success;
    class Err403,ErrSelf,ErrDup,ErrCycle,EndErr1,EndErr2,EndErr3,EndErr4 error;
```
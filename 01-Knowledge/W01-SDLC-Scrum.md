# Vòng đời phát triển của 1 dự án (SDLC)
##### Gồm 7 giai đoạn:
- **Thu thập và phân tích thông tin (Requirement Analysis)**
	- Yêu cầu: Phân tích nhu cầu, yêu cầu, mục tiêu và kỳ vọng
	- Kết quả:  tài liệu đặc tả yêu cầu phần mềm (UML - Mermaid)
- **Lập kế hoạch (Planning hay Defining)**
	- Yêu cầu: Lập kế hoạch thực hiện thiết kế và xây dựng dự án
		- Ai sẽ lãnh đạo dự án
		- Kết quả đầu ra hoặc triển khai dự kiến
		- Số lượng các developer cần thiết cho dự án
		- Dự án sẽ mất khoảng bao nhiêu thời gian
		- Ngân sách cần thiết cho dự án
		- Mọi cân nhắc về dự án cụ thể khác
	- Kết quả: Ra được kế hoạch thực tế
- **Thiết kế (Designing)**
	- Yêu cầu: Xác định được các yêu cầu cho kiến trúc dự án
		- Kiến trúc: Ngôn ngữ lập trình? Phương pháp? Câu hỏi liên quan?
		- Nền tảng: Chạy ở trên nền tảng gì? (Game --> bảng điều khiển, Mobile --> Apple, Android hay cả hai)
		- Liên kết: Giao tiếp với nd nào? Máy chủ trung tâm? Các ứng dụng khác? Làm thế nào điều này sẽ xảy ra?
	- Kết quả: Hoàn thành tài liệu thiết kế
- **Lập trình (Development)**
	- Yêu cầu: Bắt đầu viết code và xây dựng theo tài liệu thiết kế và thông số đã vạch ra, ngôn ngữ và framework đã chọn
	- Kết quả: Các chức năng của phần mềm
- **Kiểm thử (Testing)**
	- Yêu cầu: Thực hiện quá trình kiểm thử (Kiểm thử tham khảo tài liệu SRS)
	- Kết quả: Sản phẩm hoàn thiện hơn sau các lỗi được chỉnh sửa hoặc các yêu cầu còn thiếu được phát triển, Testing report, User Acceptant Test
- **Triển khai (Deployment)**
	- Yêu cầu: Triển khai phần mềm tới môi trường production để người dùng có thể bắt đầu sử dụng
	- Kết quả: phần mềm đưa vào hoạt động thành công và thỏa mãn tất cả các yêu cầu thông qua việc xem xét và ký tên của các bên liên quan trong  Implementation Report (báo cáo triển khai),  và Maintenance Manual (Sổ tay Bảo trì) đã được giao cho mhóm bảo trì phần mềm, Training Manual (tài liệu đào tạo) đã được chuyển cho trainer / user và Tài liệu hướng dẫn sử dụng đã được chuyển đến người sử dụng
- **Bảo trì và cập nhập**

##### Gồm 4 mô hình SDLC:
- Thác nước (Waterfall)
- Agile
- Lặp lại (Iterative)
- V (V-shaped)
- Xoắn ốc (spiral)
- Linh hoạt

# Sự khác biệt giữa Waterfall và Scrum
Waterfall là phát triển tuần tự, chia thành các giai đoạn rõ ràng, theo quy trình, hoàn thành từng giai đoạn trước khi chuyển sang giai đoạn tiếp theo

![Waterfall Diagram](../docs/Waterfall.drawio.png)

Scrum là phát triển lặp lại theo chu trình ngắn gọn (Sprint)
- **Sprint** là một chu kỳ phát triển ngắn, có thời gian cố định, thường từ 1–4 tuần
- **Backlog** là danh sách những công việc, yêu cầu hoặc tính năng cần thực hiện trong dự án

| Loại            | Ý nghĩa                                                                                     |
| --------------- | ------------------------------------------------------------------------------------------- |
| Product Backlog | Danh sách toàn bộ tính năng, yêu cầu và công việc của sản phẩm                              |
| Sprint Backlog  | Những công việc được chọn để thực hiện trong Sprint hiện tại cùng kế hoạch hoàn thành chúng |

- **Sprint Review** là buổi họp được tổ chức vào cuối Sprint để kiểm tra kết quả công việc đã hoàn thành
	- Trình bày những tính năng đã xây dựng
	- Cho khách hàng hoặc các bên liên quan xem sản phẩm
	- Thu thập phản hồi
	- Xem xét và điều chỉnh Product Backlog nếu cần
- **Sprint Retrospective**, thường gọi là Retro, là buổi họp nhìn lại quá trình làm việc của nhóm sau Sprint
	- Mục tiêu: Cải thiện cách làm việc trong Sprint tiếp theo

# Cấu trúc User Story chuẩn
Mô tả 1 chức năng dựa theo góc nhìn người dùng giúp nhóm phát triển hiểu được **ai cần chức năng gì và chức năng đó mang lại giá trị gì**

**User Story thường sử dụng mẫu:**
`Là [vai trò], tôi muốn [hành động] để [giá trị]`

**Cấu trúc cơ bản:**

| Thành phần               | Nội dung                                                | Mức đồ cần thiết |
| :----------------------- | :------------------------------------------------------ | :--------------- |
| **Story ID**             | Mã định danh, ví dụ: US-001                             | Nên có           |
| **Title**                | Tên chức năng ngắn gọn                                  | Cần có           |
| **User Story**           | Mô tả nhu cầu theo góc nhìn người dùng                  | Bắt buộc         |
| **Description**          | Giải thích thêm về chức năng và phạm vi                 | Nên có           |
| **Acceptance Criteria**  | Điều kiện để xác định chức năng hoàn thành đúng yêu cầu | Bắt buộc         |
| **Priority**             | Mức độ ưu tiên thực hiện                                | Nên có           |
| **Notes / Dependencies** | Ghi chú, quy tắc nghiệp vụ hoặc chức năng phụ thuộc     | Khi cần          |

**Nguyên tắc khi viết User Story**
Đáp ứng nguyên tắc **INVEST**:

| Nguyên tắc          | Ý nghĩa                                                     |
| ------------------- | ----------------------------------------------------------- |
| **I – Independent** | Có tính độc lập tương đối, hạn chế phụ thuộc vào Story khác |
| **N – Negotiable**  | Có thể trao đổi và điều chỉnh khi làm rõ yêu cầu            |
| **V – Valuable**    | Mang lại giá trị cho người dùng                             |
| **E – Estimable**   | Có thể ước lượng công sức thực hiện                         |
| **S – Small**       | Đủ nhỏ để có thể hoàn thành trong một khoảng thời gian ngắn |
| **T – Testable**    | Có thể kiểm tra và xác nhận kết quả                         |
Ví dụ, không nên viết một Story quá lớn như:
> Là quản trị viên, tôi muốn quản lý toàn bộ hệ thống.

Nên chia thành các Story nhỏ hơn:
- US-001: Quản lý tài khoản người dùng.
- US-002: Quản lý danh mục.
- US-003: Quản lý sản phẩm hoặc tài liệu.
- US-004: Xem báo cáo thống kê.

**Mẫu User Story**
```
USER STORY
---
Story ID: US-001
Title: [Tên chức năng]
User Story:
- As a: [Vai trò người dùng]
- I want: [Nhu cầu của người dùng] 
- So that: [Lợi ích đạt được]
Description:
[Mô tả ngắn gọn chức năng và phạm vi xử lý.]
Acceptance Criteria:
AC-01:[Điều kiện xác đinh]
	Given: [Điều kiện ban đầu]
    When: [Hành động]
    Then: [Kết quả mong đợi]
AC-02:[Điều kiện xác đinh]
	Given: [Điều kiện ban đầu]
    When: [Hành động]
    Then: [Kết quả mong đợi]
Priority: [High / Medium / Low]
Notes / Dependencies:
[Quy tắc nghiệp vụ, ghi chú hoặc chức năng phụ thuộc nếu có.]
```

# FR và NFR
**Yêu cầu chức năng (Functional Requirements - FR: hệ thống làm ĐƯỢC gì)**
- là các thông số kỹ thuật chi tiết xác định những hành động, hành vi và chức năng mà một hệ thống phải có khả năng thực hiện để đáp ứng mục đích dự kiến
- **Đặc điểm chính:**
	- Hành động cụ thể
	- Tương tác giữa người dùng và hệ thống
	- Phản hồi và đầu ra của hệ thống
	- Xử lý dữ liệu

**Yêu cầu phi chức năng (Non-Functional Requirements - NFR: hệ thống làm TỐT đến mức nào về hiệu năng, bảo mật, khả dụng)**
- là các thuộc tính chất lượng của hệ thống, xác định hệ thống hoạt động như thế nào thay vì nó thực hiện những gì
- **Đặc điểm chính:**
	- Hiệu suất
	- Khả năng mở rộng
	- Khả năng sử dụng
	- Độ tin cậy
	- Bảo mật

# Use Case Diagram (UML)
### Actor (Người sử dụng)
Là các tác nhân tương tác trực tiếp với hệ thống đang được xây dựng nhằm thực hiện một chức năng hoặc nhận kết quả từ hệ thống

**Cách xác định Actor**
Để xác định Actor, cần trả lời các câu hỏi:
1. Ai trực tiếp sử dụng hệ thống?
2. Ai quản lý hoặc vận hành hệ thống?
3. Có hệ thống bên ngoài nào trao đổi dữ liệu với hệ thống không?
4. Ai hoặc hệ thống nào nhận thông tin từ hệ thống?

**Ký hiệu:**      ![Actor](../docs/Actor.drawio.png)

### Use Case (Chức năng tương tác)
là các chức năng mà các Actor sẽ sử dụng hay thể hiện sự tương tác giữa người dùng và hệ thống

**Cách xác định Use Case**
Để tìm ra các Usse Case, cần trả lời các câu hỏi:
1. Actor cần những chức năng nào của hệ thống?
2. Actor có hành động chính là gì?
3. Actor có cần đọc, thêm mới, hủy bỏ, chỉnh sửa hay lưu trữ loại thông tin nào trong hệ thống không?
4. Công việc hàng ngày của Actor có thể được đơn giản hóa hoặc hữu hiệu hóa qua các chức năng của hệ thống?
5. Use Case có thể được tạo ra bởi sự kiện nào khác không?
6. Hệ thống cần những thông tin đầu vào/đầu ra nào? Những thông tin đó sẽ đi từ đâu đến đâu?

**Ký hiệu:**      ![UseCase](../docs/UseCase.drawio.png)

### Ranh giới hệ thống (System Boundary)
là một hình chữ nhật bao quanh các chức năng thuộc phạm vi của hệ thống đang được xây dựng

Nó giúp phân biệt:
- Những gì thuộc bên trong hệ thống
- Những gì nằm bên ngoài và tương tác với hệ thống

**Quy tắc biểu diễn:**
- Actor nằm bên ngoài hình chữ nhật
- Use Case nằm bên trong hình chữ nhật
- Tên hệ thống thường được ghi ở phía trên hình chữ nhật
- Đường nối giữa Actor và Use Case thể hiện sự tương tác

**Ký hiệu:**      ![SystemBoundary](../docs/SystemBoundary.drawio.png)

### Quan hệ trong Use Case (Relationship)
Các quan hệ trong Use Case gồm 3 loại: **Include, Extend & Generalization**.

**Mối quan hệ Include**
là mối quan hệ bao gồm hoặc bắt buộc phải có giữa các Use Case với nhau. 
Hiểu đơn giản hơn: Để Use Case A xảy ra thì phải đạt được Use Case B
**Ví dụ:** Use Case A rút tiền xảy ra thì Use Case B xác thực tài khoản phải hoàn thành

**Mối quan hệ Extend**
là biểu diễn mối quan hệ mở rộng, không bắt buộc, có thể có hoặc không giữa các Use Case với nhau
**Ví dụ:** Use Case B quên mật khẩu có thể xảy ra hoặc không và nó có liên quan đến Use Case A đăng nhập hệ thống chứ không phải bất kỳ một Use Case nào khác_

### Cú pháp vẽ luồng Mermaid
##### Flowchart – Sơ đồ luồng xử lý
được sử dụng để mô tả một quy trình từ lúc bắt đầu đến khi kết thúc, bao gồm các bước xử lý và quyết định

**Cấu trúc cơ bản (Ví dụ):**
```mermaid
flowchart LR
    A[Bắt đầu] --> B[Xử lý]
    B --> C[Kết thúc]
```
Trong đó:
- `flowchart`: Khai báo loại sơ đồ.
- `TD`: Hướng từ trên xuống dưới.
- `ID1`, `ID2`: Mã định danh của các nút.
- `-->`: Đường nối có mũi tên.

**Các hướng vẽ sơ đồ**

| Cú pháp | Hướng hiển thị                  |
| ------- | ------------------------------- |
| `TD`    | Top to Down – Trên xuống dưới   |
| `TB`    | Top to Bottom – Trên xuống dưới |
| `BT`    | Bottom to Top – Dưới lên trên   |
| `LR`    | Left to Right – Trái sang phải  |
| `RL`    | Right to Left – Phải sang trái  |

**Các hình dạng nút (Node)**

| Cú pháp     | Hình dạng       | Ý nghĩa                |
| ----------- | --------------- | ---------------------- |
| `A[Text]`   | Hình chữ nhật   | Bước xử lý             |
| `A(Text)`   | Hình bo góc     | Nút bo góc             |
| `A([Text])` | Hình viên nhộng | Bắt đầu / Kết thúc     |
| `A{Text}`   | Hình thoi       | Điều kiện / Quyết định |
| `A[(Text)]` | Hình trụ        | Cơ sở dữ liệu          |
| `A((Text))` | Hình tròn       | Nút hình tròn          |
| `A[/Text/]` | Hình bình hành  | Nhập / xuất dữ liệu    |

**Các kiểu đường nối (Connector)**

| Cú pháp            | Ý nghĩa                    |
| ------------------ | -------------------------- |
| `A --> B`          | Đường nối có mũi tên       |
| `A --- B`          | Đường nối không có mũi tên |
| `A -.-> B`         | Đường nối nét đứt          |
| `A ==> B`          | Đường nối nét đậm          |
| `A -->\|Có\| B`    | Đường nối có nhãn          |
| `A -- Không --> B` | Đường nối có nội dung      |

##### StateDiagram – Sơ đồ trạng thái
được sử dụng để mô tả vòng đời của một đối tượng thông qua các trạng thái khác nhau

**Cấu trúc cơ bản (Ví dụ):**
```mermaid
stateDiagram-v2
    [*] --> State1
    State1 --> State2
    State2 --> [*]
```
Trong đó:

|Cú pháp|Ý nghĩa|
|---|---|
|`stateDiagram-v2`|Khai báo sơ đồ trạng thái|
|`[*]`|Trạng thái bắt đầu hoặc kết thúc|
|`A --> B`|Chuyển trạng thái A sang B|
|`A --> B : Event`|Chuyển trạng thái khi có sự kiện|
|`state "Tên trạng thái" as ID`|Đặt tên hiển thị cho trạng thái|

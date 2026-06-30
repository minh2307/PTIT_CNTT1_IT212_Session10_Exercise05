# BÀI 5: BÀI TẬP SÁNG TẠO - KHỎI TẠO WORKFLOW SRS HOÀN CHỈNH

> [!NOTE]  
> **Môn học:** IT212 - Prompt Engineering / Kỹ nghệ yêu cầu  
> **Bài làm:** Bài 5 - Bài Tập Sáng Tạo - Khởi Tạo Workflow SRS Hoàn Chỉnh

---

## 1. THIẾT KẾ LUỒNG NGHIỆP VỤ (INPUT/OUTPUT & SƠ ĐỒ)

### A. Phân tích nghiệp vụ
*   **Tên tính năng:** Gợi ý sản phẩm thông minh (AI Product Recommendation).
*   **Đầu vào (Input):**
    *   `productId` (Mã sản phẩm người dùng đang xem - Bắt buộc).
    *   `userId` (Mã định danh người dùng - Tùy chọn, Nullable đối với khách vãng lai).
    *   `limit` (Số lượng sản phẩm gợi ý cần hiển thị - Mặc định là 5).
*   **Đầu ra (Output):**
    *   Mạng JSON danh sách sản phẩm gợi ý phù hợp nhất (`id`, `name`, `price`, `imageUrl`, `rating`), đã loại bỏ sản phẩm đang xem và các sản phẩm đã hết hàng trong kho.

### B. Luồng xử lý logic
1.  **Nếu người dùng đã đăng nhập (`userId` khác null):**
    *   Hệ thống truy vấn lịch sử đơn hàng đã giao (`COMPLETED`) và lịch sử xem hàng của người dùng đó để tìm các danh mục sản phẩm yêu thích (Categories).
    *   Lọc ra các sản phẩm thuộc danh mục đó nhưng loại bỏ các sản phẩm người dùng đã mua thành công gần đây (trong vòng 30 ngày) và loại bỏ sản phẩm hiện tại đang xem (`productId`).
    *   Nếu danh sách gợi ý cá nhân hóa chưa đủ số lượng (`limit`), hệ thống sẽ bù thêm bằng các sản phẩm bán chạy nhất (Best Sellers) thuộc cùng danh mục với sản phẩm đang xem.
2.  **Nếu khách vãng lai (`userId` bằng null):**
    *   Hệ thống gợi ý các sản phẩm cùng danh mục (`category_id`) với sản phẩm đang xem.
    *   Sắp xếp thứ tự ưu tiên dựa trên lượt xem cao nhất (Most Viewed) hoặc lượt mua nhiều nhất trong vòng 7 ngày qua.
3.  **Điều kiện lọc chung:**
    *   Chỉ gợi ý các sản phẩm có trạng thái kinh doanh `ACTIVE` và tồn kho khả dụng `stock_quantity > 0`.

### C. Sơ đồ luồng xử lý (ASCII Diagram)
```text
                     +---------------------------------------+
                     |    Khách xem trang Chi tiết Sản phẩm   |
                     +-------------------+-------------------+
                                         |
                                         v
                             /-----------------------\
                            /      Đăng nhập?         \
                            \                         /
                             \-----------------------/
                                    /         \
                              Có   /           \ Không
                                  v             v
                     +--------------------+     +---------------------+
                     | Lọc từ Lịch sử mua |     | Tìm các sản phẩm    |
                     | & Xem của User     |     | cùng Category/Brand |
                     | (Cá nhân hóa)      |     | (Dựa trên thuộc tính)|
                     +---------+----------+     +----------+----------+
                               |                           |
                               +-------------+-------------+
                                             |
                                             v
                               +-------------+-------------+
                               | Loại bỏ: SP đang xem &    |
                               | SP hết hàng (Stock = 0)   |
                               +-------------+-------------+
                                             |
                                             v
                               +-------------+-------------+
                               | Sắp xếp theo độ phổ biến  |
                               | Lấy Top N sản phẩm (Limit)|
                               +-------------+-------------+
                                             |
                                             v
                               +-------------+-------------+
                               | Trả về Response Payload   |
                               +---------------------------+
```

---

## 2. WORKFLOW / MEGA-PROMPT SỬ DỤNG
Dưới đây là Mega-Prompt được thiết kế để đưa vào AI Agent nhằm sinh tài liệu SRS hoàn chỉnh cho module gợi ý sản phẩm:

```text
[ROLE]
Bạn là một Principal System Analyst làm việc tại Shop AI. Hãy hỗ trợ viết tài liệu Đặc tả Yêu cầu Phần mềm (SRS) hoàn chỉnh cho module mới có tên "Gợi ý sản phẩm thông minh" (AI Product Recommendation).

[CONTEXT]
Hệ thống hiện tại đang sử dụng các bảng cơ sở dữ liệu: `users`, `products`, `orders`, `order_items`, và `product_views` (lưu log xem sản phẩm). 
Khách hàng yêu cầu thô: "Tôi muốn hệ thống tự động gợi ý các sản phẩm liên quan khi người dùng đang xem một món đồ, dựa trên lịch sử mua hàng của họ."

[OBJECTIVE & TASKS]
Hãy tạo tài liệu SRS đầy đủ bao gồm các phần chính sau:
1. USE CASE DESCRIPTION: Đặc tả Use Case "Hiển thị sản phẩm gợi ý liên quan" (gồm các trường: Actors, Pre-conditions, Post-conditions, Main Flow, Alternative Flows, Exceptions).
2. FUNCTIONAL REQUIREMENTS (Yêu cầu chức năng): Các yêu cầu đối với hệ thống Backend (quy tắc lọc dữ liệu, thuật toán gợi ý cơ bản) và Frontend (hiển thị UI Carousel sản phẩm).
3. DATA DICTIONARY (API Spec): Đặc tả chi tiết Endpoint API nhận dạng dữ liệu đầu vào và đầu ra dưới định dạng JSON Payload.

[CONSTRAINTS]
- Phải chia rõ kịch bản Đã đăng nhập (gợi ý theo lịch sử mua hàng thực tế) và Khách vãng lai (gợi ý theo sản phẩm cùng danh mục đang xem).
- Bắt buộc kiểm tra trạng thái sản phẩm và tồn kho trước khi hiển thị gợi ý.
- Sử dụng ngôn ngữ Tiếng Việt, định dạng Markdown rõ ràng, chuyên nghiệp.
```

---

## 3. KIỂM CHỨNG THỰC TẾ (TEXT LOG CUỘC HỘI THOẠI)

Dưới đây là nội dung log cuộc hội thoại thực tế chạy Mega-Prompt trên hệ thống AI Agent:

```text
User: [Gửi nội dung Mega-Prompt ở trên]

AI Assistant: 
Chào bạn, dưới đây là tài liệu Đặc tả Yêu cầu Phần mềm (SRS) hoàn chỉnh cho module "Gợi ý sản phẩm thông minh" của dự án Shop AI dựa trên yêu cầu của bạn.

================================================================================

# TÀI LIỆU ĐẶC TẢ YÊU CẦU PHẦN MỀM (SRS): MODULE GỢI Ý SẢN PHẨM THÔNG MINH

## 1. ĐẶC TẢ USE CASE: HIỂN THỊ SẢN PHẨM GỢI Ý LIÊN QUAN

*   **Mã Use Case:** UC-RECOMMEND-001
*   **Tên Use Case:** Hiển thị sản phẩm gợi ý liên quan
*   **Tác nhân (Actors):** Người dùng (Khách hàng đã đăng nhập / Khách vãng lai)
*   **Mô tả:** Hệ thống tự động phân tích và hiển thị danh sách các sản phẩm gợi ý liên quan ở phía dưới trang Chi tiết sản phẩm để kích cầu mua sắm.
*   **Tiền điều kiện (Pre-conditions):** Người dùng đang truy cập vào trang Chi tiết của một sản phẩm bất kỳ (`productId` hợp lệ).
*   **Hậu điều kiện (Post-conditions):** Danh sách sản phẩm gợi ý được kết xuất và hiển thị thành công dưới dạng Carousel (nếu có dữ liệu phù hợp).

### Luồng xử lý chính (Main Flow)
1. Người dùng truy cập vào trang chi tiết sản phẩm A.
2. Client gửi yêu cầu lấy danh sách sản phẩm gợi ý lên API `/api/v1/recommendations` kèm theo `productId` của sản phẩm A và `userId` (nếu người dùng đã đăng nhập).
3. Hệ thống Backend xác định trạng thái đăng nhập của người dùng.
4. Hệ thống phát hiện người dùng ĐÃ ĐĂNG NHẬP:
   a. Hệ thống truy vấn lịch sử đơn hàng hoàn thành và tìm các danh mục sản phẩm người dùng thường xuyên mua.
   b. Hệ thống lọc ra các sản phẩm bán chạy thuộc danh mục đó, loại bỏ sản phẩm A đang xem và các sản phẩm người dùng đã mua trong 30 ngày qua.
5. Hệ thống lọc danh sách sản phẩm thu được: chỉ giữ lại các sản phẩm có `status = 'ACTIVE'` và `stock_quantity > 0`.
6. Hệ thống trả về danh sách tối đa 5 sản phẩm gợi ý đã được xếp hạng.
7. Client nhận danh sách dữ liệu và render Carousel sản phẩm gợi ý dưới chân trang chi tiết sản phẩm.

### Luồng thay thế (Alternative Flows)
*   **Tại bước 4 (Người dùng CHƯA ĐĂNG NHẬP):**
    a. Hệ thống lấy mã danh mục (`category_id`) của sản phẩm A đang xem.
    b. Hệ thống tìm kiếm các sản phẩm khác cùng `category_id` và cùng phân khúc giá (chênh lệch tối đa +/- 20%).
    c. Hệ thống sắp xếp các sản phẩm tìm được theo số lượt xem (`views`) trong tuần giảm dần.
    d. Tiếp tục thực hiện bước 5.

### Ngoại lệ (Exceptions)
*   **Database Error:** Nếu kết nối cơ sở dữ liệu gặp lỗi, hệ thống sẽ trả về danh sách rỗng (Empty List `[]`) thay vì crash trang chi tiết. Client ẩn phần Carousel gợi ý để không ảnh hưởng đến trải nghiệm đọc thông tin sản phẩm chính.

---

## 2. YÊU CẦU CHỨC NĂNG (FUNCTIONAL REQUIREMENTS)

### Yêu cầu phía Backend (System Backend Logic)
*   **FR-REC-001:** Hệ thống phải cung cấp một RESTful API endpoint `GET /api/v1/recommendations` hỗ trợ các tham số truy vấn: `productId` (bắt buộc), `userId` (tùy chọn) và `limit` (tùy chọn).
*   **FR-REC-002:** Hệ thống phải lọc bỏ hoàn toàn các sản phẩm có `stock_quantity = 0` hoặc trạng thái `status = 'INACTIVE'` ra khỏi danh sách gợi ý.
*   **FR-REC-003:** Thuật toán gợi ý phải đảm bảo không bao giờ gợi ý lại chính sản phẩm mà người dùng đang xem.

### Yêu cầu phía Frontend (UI/UX Frontend)
*   **FR-REC-004:** Hiển thị sản phẩm gợi ý dưới dạng thanh trượt (Carousel) nằm ngang bên dưới mục thông tin chi tiết sản phẩm.
*   **FR-REC-005:** Mỗi thẻ sản phẩm gợi ý phải hiển thị đầy đủ thông tin: Ảnh sản phẩm, Tên sản phẩm, Giá bán hiện tại và Nhãn lý do gợi ý (Ví dụ: "Dành riêng cho bạn" hoặc "Sản phẩm cùng loại bán chạy").

---

## 3. TỪ ĐIỂN DỮ LIỆU (API PATHWAY & PAYLOAD SPECIFICATION)

### API Request
*   **Method:** GET
*   **Path:** `/api/v1/recommendations`
*   **Query Parameters:**
    *   `productId` (Long, Bắt buộc): ID của sản phẩm hiện tại đang xem.
    *   `limit` (Integer, Mặc định = 5): Số lượng gợi ý tối đa.

### API Response Mẫu (HTTP 200 OK)
```json
[
  {
    "id": 1024,
    "name": "Tai nghe không dây Bluetooth ShopAI Pro",
    "price": 1250000.0,
    "imageUrl": "https://cdn.shopai.com/products/tainghe1024.jpg",
    "rating": 4.8,
    "recommendationReason": "Sản phẩm cùng loại bán chạy"
  },
  {
    "id": 2048,
    "name": "Cáp sạc nhanh USB-C 100W",
    "price": 250000.0,
    "imageUrl": "https://cdn.shopai.com/products/capsac2048.jpg",
    "rating": 4.5,
    "recommendationReason": "Thường được mua kèm với sản phẩm này"
  }
]
```
```

# TÀI LIỆU ĐẶC TẢ USE CASE SRS
## TÍNH NĂNG: GỢI Ý SẢN PHẨM LIÊN QUAN (AI PRODUCT RECOMMENDATION)
### MÃ TÍNH NĂNG: FR-REC-01

---

### 1. Thông tin chung về Use Case

| Trường thông tin | Nội dung chi tiết |
| :--- | :--- |
| **Mã Use Case (ID)** | `UC-REC-01` |
| **Tên Use Case** | Gợi ý sản phẩm liên quan dựa trên trí tuệ nhân tạo (AI Product Recommendation) |
| **Mục tiêu (Goal)** | Tự động hiển thị các sản phẩm liên quan được cá nhân hóa cho người dùng khi họ đang xem chi tiết một sản phẩm, dựa trên lịch sử mua hàng và hành vi clickstream của họ, nhằm tăng tỷ lệ chuyển đổi (CR) và giá trị đơn hàng trung bình (AOV). |
| **Tác nhân chính (Primary Actor)** | Người dùng đã đăng nhập (Registered User / Customer) |
| **Tác nhân hỗ trợ (Supporting Actors)** | - **AI Recommendation Engine:** Hệ thống AI tính toán độ tương đồng và hành vi người dùng.<br>- **Product Catalog API:** Hệ thống cung cấp thông tin sản phẩm.<br>- **Customer Profile Service:** Dịch vụ quản lý hồ sơ và lịch sử mua hàng của khách hàng. |
| **Mức độ ưu tiên (Priority)** | Medium - High |

---

### 2. Tiền điều kiện (Pre-conditions) & Hậu điều kiện (Post-conditions)

#### 2.1. Tiền điều kiện (Pre-conditions)
1. Người dùng đang truy cập và xem giao diện chi tiết của một sản phẩm cụ thể (Product Detail Page) trên Web hoặc Mobile App.
2. Người dùng đã đăng nhập thành công vào hệ thống (đã có JWT Access Token hợp lệ lưu trữ thông tin `userId` ở Client).
3. Hệ thống AI Recommendation Engine đã hoàn tất huấn luyện mô hình dựa trên tập dữ liệu lịch sử mua hàng (Purchase History) và hành vi duyệt sản phẩm (Clickstream).

#### 2.2. Hậu điều kiện (Post-conditions)
1. Danh sách sản phẩm liên quan được hiển thị mượt mà dưới dạng carousel (tối đa 6 sản phẩm) tại phần "Có thể bạn cũng thích" (You may also like) trên giao diện.
2. Hành vi xem sản phẩm hiện tại của người dùng được thu thập và đẩy vào hệ thống Event Stream (ví dụ: Kafka) để cập nhật dữ liệu hành vi cho AI Engine theo thời gian thực (Real-time Clickstream Logging).
3. Không làm ảnh hưởng đến thời gian tải trang chi tiết sản phẩm chính (luồng gợi ý chạy bất đồng bộ hoặc song song với giới hạn timeout cực thấp).

---

### 3. Luồng xử lý chính (Happy Path)

```mermaid
sequenceDiagram
    autonumber
    actor Customer as Khách hàng (Client)
    participant Gateway as API Gateway
    participant BFF as Backend API (BFF)
    participant AI_Engine as AI Recommendation Engine
    participant DB as Product & Order Database
    
    Customer->>Gateway: GET /api/v1/products/{id} (Xem chi tiết sản phẩm)
    Gateway->>BFF: Chuyển tiếp request
    BFF->>DB: Lấy chi tiết sản phẩm chính
    DB-->>BFF: Trả về chi tiết sản phẩm
    BFF-->>Customer: Trả về chi tiết sản phẩm (Hiển thị ngay trang chính)

    Note over Customer: Giao diện hiển thị sản phẩm chính. <br/>Bắt đầu tải phần gợi ý liên quan.

    Customer->>Gateway: GET /api/v1/recommendations?product_id={id} [JWT Authorization]
    Gateway->>BFF: Chuyển tiếp request (Kèm userId giải mã từ JWT)
    BFF->>AI_Engine: Request gợi ý sản phẩm (userId, currentProductId, limit=6)
    Note over AI_Engine: Truy xuất lịch sử mua hàng của userId<br/>Tính toán độ tương đồng bằng mô hình AI
    AI_Engine-->>BFF: Trả về danh sách gợi ý [productId_1, productId_2, ...]
    BFF->>DB: Query thông tin chi tiết (tên, giá, ảnh) của danh sách ID gợi ý
    DB-->>BFF: Trả về danh sách chi tiết sản phẩm (status = ACTIVE)
    BFF-->>Customer: Trả về JSON danh sách 6 sản phẩm gợi ý
    Note over Customer: Hiển thị slider gợi ý cá nhân hóa thành công.
```

#### Các bước thực hiện chi tiết:

| Bước | Tác nhân | Hành động của Hệ thống | Mô tả chi tiết dữ liệu trao đổi |
| :--- | :--- | :--- | :--- |
| **1** | Người dùng | Nhấn vào một sản phẩm để xem chi tiết. | Gửi request `GET /api/v1/products/{productId}` lên API Gateway. |
| **2** | Hệ thống (BFF) | Trả về thông tin chi tiết sản phẩm chính để Frontend render ngay lập tức cho người dùng, tránh chờ đợi phần gợi ý. | Response `200 OK` chứa thông tin sản phẩm chính. |
| **3** | Hệ thống (Client) | Sau khi render xong trang chính, client tự động gửi request bất đồng bộ (Ajax/Fetch) để lấy danh sách gợi ý. | Gửi request `GET /api/v1/recommendations?product_id={productId}` kèm JWT Token trong Header. |
| **4** | Hệ thống (BFF) | Giải mã JWT Token để lấy ra `userId`. Kiểm tra quyền và gửi yêu cầu tính toán sang AI Recommendation Engine. | Gửi request nội bộ: `POST /ai/v1/predict` với payload: `{ "userId": 10293, "productId": 482, "limit": 6 }`. |
| **5** | AI Engine | Truy xuất lịch sử đơn hàng của `userId` này từ cơ sở dữ liệu/cache. Chạy mô hình tính toán (ví dụ: Matrix Factorization hoặc Content-Based kết hợp Lịch sử mua hàng). | Truy vấn các đơn hàng cũ của `userId = 10293` để tìm ra các nhóm danh mục sản phẩm khách hàng thường mua nhiều nhất. |
| **6** | AI Engine | Trích xuất ra danh sách các sản phẩm có độ tương quan cao nhất với sản phẩm hiện tại và sở thích lịch sử của khách hàng. Trả về kết quả cho BFF. | Trả về danh sách IDs sản phẩm gợi ý: `[102, 592, 381, 903, 112, 405]`. |
| **7** | Hệ thống (BFF) | Truy vấn thông tin hiển thị cơ bản của danh sách IDs này từ database (tên, giá, ảnh, đánh giá) và lọc bỏ các sản phẩm đã hết hàng hoặc ngừng kinh doanh (`status != 'ACTIVE'`). | Query DB với danh sách IDs. Nhận thông tin sản phẩm đang hoạt động. |
| **8** | Hệ thống (BFF) | Trả về danh sách sản phẩm hoàn chỉnh cho Client. | Response `200 OK` chứa mảng JSON chứa tối đa 6 sản phẩm liên quan. |
| **9** | Hệ thống (Client) | Nhận dữ liệu và kết xuất hiển thị (render) giao diện slider/carousel "Có thể bạn cũng thích". | Hiển thị sản phẩm gợi ý đẹp mắt trên UI. |

---

### 4. Luồng ngoại lệ (Alternative/Exception Flows)

#### 4.1. Luồng ngoại lệ 1: Người dùng vãng lai chưa đăng nhập (Guest User)
Luồng này xảy ra khi người dùng duyệt web ẩn danh hoặc chưa thực hiện đăng nhập vào hệ thống Shop AI, dẫn đến việc không có lịch sử mua hàng cá nhân.

*   **Điều kiện kích hoạt:** Hệ thống Gateway / Security Filter kiểm tra Authorization Header và phát hiện không có JWT Token hoặc Token không hợp lệ.
*   **Các bước xử lý của hệ thống:**
    1.  API Gateway cho phép request đi qua (vì API gợi ý được cấu hình là Public Endpoint nhưng có kiểm tra tùy chọn đăng nhập) và chuyển tiếp sang Backend API (BFF) với `userId = NULL`.
    2.  BFF phát hiện `userId` bằng `NULL`, nhận biết đây là khách vãng lai.
    3.  BFF gửi yêu cầu sang AI Recommendation Engine sử dụng cơ chế gợi ý phi cá nhân hóa (Non-personalized Recommendation):
        *   Request payload gửi AI Engine: `{ "userId": null, "productId": 482, "limit": 6 }`.
    4.  AI Recommendation Engine chuyển sang **Thuật toán dự phòng cấp 1 (Fallback Level 1 - Content-based & Popularity)**:
        *   Tìm kiếm các sản phẩm có cùng danh mục (Category) hoặc thương hiệu (Brand) với sản phẩm hiện tại `productId = 482`.
        *   Sắp xếp danh sách đó theo số lượng lượt xem (Views) hoặc số lượng đơn hàng thành công (Sales Volume) cao nhất trong 30 ngày gần nhất (Best Sellers).
    5.  AI Engine trả về danh sách IDs sản phẩm phổ biến nhất trong danh mục cho BFF.
    6.  BFF truy vấn thông tin sản phẩm từ CSDL và trả về cho Client.
    7.  Frontend hiển thị danh sách sản phẩm với tiêu đề mặc định: *"Các sản phẩm bán chạy cùng danh mục"* thay vì *"Có thể bạn cũng thích"*.

---

#### 4.2. Luồng ngoại lệ 2: AI Recommendation Engine gặp sự cố hoặc quá tải (System Timeout/Failure)
Luồng này xảy ra khi hệ thống AI Engine bị sập, gặp lỗi xử lý bên trong (HTTP 500), hoặc phản hồi quá chậm vượt quá ngưỡng thời gian cho phép (Timeout $\ge$ 500ms).

*   **Điều kiện kích hoạt:** Cuộc gọi từ BFF sang AI Engine ném ra lỗi kết nối (`Connection Refused`), lỗi nội bộ (`HTTP 500`), hoặc hết thời gian chờ (`SocketTimeoutException`).
*   **Các bước xử lý của hệ thống:**
    1.  BFF đã triển khai mẫu thiết kế **Circuit Breaker** (Sử dụng thư viện Resilience4j). Khi phát hiện AI Engine gặp sự cố hoặc quá tải liên tục, Circuit Breaker sẽ chuyển sang trạng thái `OPEN` (Ngắt mạch) để dừng gửi request sang AI Engine, tránh làm nghẽn luồng xử lý chính.
    2.  Hệ thống lập tức kích hoạt **Thuật toán dự phòng cấp 2 (Fallback Level 2 - Database Rule-based fallback)**:
        *   BFF không gọi AI Engine nữa mà thực hiện truy vấn trực tiếp xuống Database Replicas.
        *   Câu lệnh SQL lấy ra 6 sản phẩm ngẫu nhiên hoặc bán chạy nhất có cùng danh mục với sản phẩm hiện tại đang hoạt động (`status = 'ACTIVE'`).
        *   *Ví dụ câu lệnh tối ưu hóa:*
            ```sql
            SELECT id, name, price, image_url 
            FROM products 
            WHERE category_id = :current_category_id 
              AND status = 'ACTIVE' 
              AND id != :current_product_id
            ORDER BY sales_count DESC 
            LIMIT 6;
            ```
    3.  BFF nhận kết quả từ database dự phòng và định dạng lại cấu trúc JSON phản hồi giống như dữ liệu chuẩn của AI Engine.
    4.  Hệ thống ghi nhận một thông tin lỗi (Error Log) vào hệ thống Log tập trung (ELK Stack / Prometheus) để thông báo cho đội ngũ vận hành hệ thống kiểm tra tình trạng sức khỏe của AI Engine:
        *   `Log Level: ERROR`
        *   `Log Message: "AI Recommendation Engine is unreachable or timeout. Activating database fallback flow."`
    5.  BFF gửi kết quả dự phòng về cho Client.
    6.  Client hiển thị danh sách sản phẩm gợi ý bình thường trên giao diện. Người dùng không nhận thấy bất kỳ lỗi hay sự gián đoạn nào (Graceful Degradation - Suy giảm tính năng mềm dẻo).

---

### 5. Phân rã Yêu cầu chức năng chi tiết (Low-level Functional Requirements)

Dưới đây là danh sách các yêu cầu chức năng chi tiết ở mức độ thấp (Low-level FR) phục vụ cho đội ngũ Phát triển (Dev) thiết kế API/Database và đội ngũ Kiểm thử (QA) viết các ca kiểm thử chi tiết.

#### Bảng đặc tả yêu cầu chức năng chi tiết (FR-REC-BR):

| Mã chức năng (ID) | Tên chức năng | Mô tả chi tiết hành vi hệ thống | Mức độ ưu tiên |
| :--- | :--- | :--- | :--- |
| **Nhóm 1: Thu thập Dữ liệu đầu vào (Data Ingestion)** | | | |
| `FR-REC-IN-01` | Ghi nhận sự kiện xem sản phẩm (Product View Tracking) | Khi người dùng truy cập trang chi tiết sản phẩm, Frontend gửi bất đồng bộ sự kiện xem sản phẩm (`VIEW_PRODUCT`) về Event Stream. Payload bao gồm: `userId` (hoặc `anonymousSessionId`), `productId`, `categoryId`, và `timestamp`. | High |
| `FR-REC-IN-02` | Xác định danh tính phiên làm việc (Identity Identification) | Hệ thống trích xuất `userId` từ JWT Authorization Header của request. Nếu request không chứa token hoặc token hết hạn, hệ thống tự động kiểm tra cookie `visitor_session_id`. Nếu cookie chưa tồn tại, hệ thống tạo mới một UUID v4 làm `anonymousSessionId` và đặt vào Client cookie với thời hạn 365 ngày. | High |
| **Nhóm 2: Xử lý Logic Nghiệp vụ (Business Logic)** | | | |
| `FR-REC-BL-01` | Lọc sản phẩm đã mua gần đây (Exclude Recently Purchased) | Hệ thống truy vấn lịch sử đơn hàng của `userId` hiện tại và tự động loại bỏ các sản phẩm đã mua thành công (ở trạng thái đơn `COMPLETED`) trong vòng 30 ngày qua khỏi danh sách gợi ý của AI. | Medium |
| `FR-REC-BL-02` | Lọc sản phẩm không sẵn sàng kinh doanh (Filter Out-of-Stock/Inactive) | Trước khi trả về kết quả gợi ý, hệ thống phải so khớp chéo với CSDL Product Catalog để loại bỏ hoàn toàn các sản phẩm đang hết hàng (`available_stock <= 0`) hoặc sản phẩm đã bị khóa/ngừng kinh doanh (`status != 'ACTIVE'` hoặc `is_deleted = true`). | High |
| `FR-REC-BL-03` | Loại trừ sản phẩm hiện tại đang duyệt (Exclude Current Product) | Hệ thống phải đảm bảo sản phẩm đang xem (`currentProductId` trong request tham số) không xuất hiện trong danh sách gợi ý liên quan trả về. | High |
| **Nhóm 3: Hiển thị & Phản hồi (UI/Output)** | | | |
| `FR-REC-UI-01` | Sắp xếp theo điểm tương đồng AI (Sort by Recommendation Score) | Các sản phẩm gợi ý trả về từ AI Engine phải được sắp xếp theo thứ tự giảm dần của độ tương quan (Confidence Score/Recommendation Score, dải điểm [0, 1]) được tính toán từ mô hình học máy. | High |
| `FR-REC-UI-02` | Giới hạn số lượng kết quả phản hồi (Result Limit Rule) | Backend API giới hạn tối đa phản hồi không quá 10 sản phẩm (`limit <= 10`). Frontend sẽ nhận dữ liệu và kết xuất hiển thị mặc định 6 sản phẩm đầu tiên trên giao diện slider, và cho phép người dùng cuộn (slide) để xem thêm tối đa tổng số 10 sản phẩm. | High |
| `FR-REC-UI-03` | Hiển thị tiêu đề động trên giao diện (Dynamic UI Header) | Frontend sẽ hiển thị tiêu đề khu vực gợi ý dựa trên kiểu người dùng:<br>- Người dùng đã đăng nhập: *"Có thể bạn cũng thích"* (Cá nhân hóa).<br>- Khách vãng lai / Lỗi AI: *"Sản phẩm bán chạy cùng danh mục"* (Mặc định). | Medium |

---

### 6. Từ điển dữ liệu sơ bộ (Data Dictionary) cho API gợi ý sản phẩm

Dưới đây là từ điển dữ liệu đặc tả cấu trúc tham số đầu vào (Input Package) và cấu trúc dữ liệu phản hồi (Output JSON Response) của endpoint API `/api/v1/recommendations`.

#### 6.1. Bảng Dữ liệu đầu vào (Input Package / Request Parameters)
Thông tin đầu vào được gửi thông qua HTTP Query Parameters hoặc trích xuất tự động từ ngữ cảnh bảo mật (Security Context/JWT Header) tại Backend.

| Tên trường (Field Name) | Kiểu dữ liệu (Data Type) | Ràng buộc (Constraint) | Mô tả ý nghĩa nghiệp vụ |
| :--- | :--- | :--- | :--- |
| `userId` | `Long` | Tùy chọn (Optional) | ID duy nhất của người dùng đã đăng nhập hệ thống. Trích xuất tự động từ JWT Token ở phần Header. Bắt buộc đối với các thuật toán cá nhân hóa. |
| `sessionId` | `String (UUID v4)` | Tùy chọn (Optional) | ID phiên làm việc ẩn danh của khách vãng lai, được lưu trong cookie `visitor_session_id` ở trình duyệt. Bắt buộc nếu `userId` là rỗng (`null`). |
| `currentProductId` | `Long` | Bắt buộc (Required) | ID của sản phẩm hiện tại mà người dùng đang xem trên giao diện. Được truyền lên qua Query Parameter `product_id`. |
| `limit` | `Integer` | Tùy chọn (Optional) | Số lượng sản phẩm tối đa yêu cầu phản hồi từ API. Giá trị hợp lệ nằm trong khoảng `[1, 10]`, giá trị mặc định nếu không truyền là `6`. |

#### 6.2. Bảng Dữ liệu đầu ra (Output JSON Response)
Cấu trúc phản hồi JSON trả về từ API Backend cho Client để render giao diện gợi ý sản phẩm.

| Tên trường (Field Name) | Kiểu dữ liệu (Data Type) | Ràng buộc (Constraint) | Mô tả ý nghĩa nghiệp vụ |
| :--- | :--- | :--- | :--- |
| `status` | `String` | Bắt buộc (Required) | Trạng thái của phản hồi. Nhận giá trị: `"success"` (thành công) hoặc `"error"` (thất bại). |
| `code` | `Integer` | Bắt buộc (Required) | Mã trạng thái HTTP phản hồi (Ví dụ: `200` khi thành công, `400` khi tham số sai, `500` khi lỗi hệ thống). |
| `message` | `String` | Bắt buộc (Required) | Thông điệp mô tả kết quả xử lý (Ví dụ: `"Lấy danh sách gợi ý thành công."`). |
| `data` | `Array [Object]` | Bắt buộc (Required) | Mảng chứa danh sách tối đa 10 sản phẩm được gợi ý, sắp xếp theo thứ tự ưu tiên giảm dần. |
| `data[].recommendedProductId` | `Long` | Bắt buộc (Required) | ID duy nhất của sản phẩm được gợi ý, tương ứng với khóa chính trong bảng sản phẩm (`Product`). |
| `data[].name` | `String` | Bắt buộc (Required) | Tên đầy đủ của sản phẩm gợi ý để hiển thị trên UI. |
| `data[].price` | `Decimal (12, 2)` | Bắt buộc (Required) | Giá bán hiện hành của sản phẩm được gợi ý (đã áp dụng các chương trình khuyến mãi nếu có). |
| `data[].imageUrl` | `String` | Bắt buộc (Required) | Đường dẫn URL tuyệt đối đến hình ảnh đại diện chính của sản phẩm gợi ý. |
| `data[].recommendationScore` | `Double` | Bắt buộc (Required) | Điểm số độ tương quan/độ tin cậy được tính bởi AI Engine. Có dải giá trị từ `[0.0, 1.0]`. Điểm càng cao biểu thị độ ưu tiên gợi ý càng lớn. |
| `data[].algorithmType` | `String (Enum)` | Bắt buộc (Required) | Tên thuật toán được hệ thống sử dụng để tìm ra sản phẩm gợi ý này. Nhận các giá trị:<br>- `COLLABORATIVE_FILTERING`: Cá nhân hóa dựa trên lịch sử mua hàng.<br>- `CONTENT_BASED`: Dựa trên nội dung/danh mục sản phẩm đang xem.<br>- `POPULARITY_FALLBACK`: Dự phòng sản phẩm hot bán chạy.<br>- `DB_FALLBACK`: Dự phòng CSDL khi AI Engine lỗi. |



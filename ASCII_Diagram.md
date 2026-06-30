[Người dùng xem Sản phẩm X] 
          │
          ▼
   ( Thu thập Input ) ──► [ User_ID / Session_ID ] & [ Product_ID của X ]
          │
          ▼
[ AI Recommendation Engine ] ◄── ( Lấy dữ liệu Lịch sử mua hàng từ DB )
          │
          ▼
   ( Tính toán & Lọc ) ──► Loại bỏ sản phẩm đã mua / hết hàng
          │
          ▼
   ( Output trả về )   ──► Danh sách 10 Sản phẩm gợi ý (Định dạng JSON)
          │
          ▼
[ Hiển thị trên UI ]   ──► Slider "Sản phẩm tương tự bạn có thể thích"
## Báo cáo trực quan hóa Power BI (`Power_BI/`)
Tệp báo cáo tương tác Power BI được lưu tại thư mục [`Power_BI/`](./Power_BI) gồm 2 trang: **Overview** (tổng quan KPI và phân khúc hành khách) và **Service & Delay** (đánh giá 14 tiêu chí dịch vụ và tác động của độ trễ chuyến bay).

### Hướng dẫn kết nối lại nguồn dữ liệu đã xử lý cho tệp `.pbix`
Khi mở tệp `.pbix` trên máy tính khác và nhấn **Refresh**, vui lòng trỏ lại đường dẫn tới tệp `airline_cleaned.csv` theo các bước sau:
1. Tải tệp `.pbix` trong thư mục `Power_BI/` và tệp `airline_cleaned.csv` ở thư mục gốc về cùng một thư mục trên máy tính.
2. Mở tệp `.pbix` bằng **Power BI Desktop**.
3. Tại thẻ **Home**, bấm vào mũi tên nhỏ bên dưới nút **Transform data** → chọn **Data source settings**.
4. Chọn dòng nguồn dữ liệu `airline_cleaned.csv` → nhấn **Change Source...** → nhấn **Browse...** và chọn tới tệp `airline_cleaned.csv` vừa tải về máy → nhấn **OK**.
5. Nhấn **Close**, sau đó bấm nút **Refresh** trên thanh công cụ **Home** để cập nhật toàn bộ dữ liệu (kiểm tra đối chiếu: Tổng hành khách = `129,487`, Tỷ lệ hài lòng = `43.45%`).

# Prima Bay Telesale Desk

Website tĩnh hỗ trợ thương hiệu tư vấn bất động sản cá nhân.

## Tính năng
- Kịch bản gọi và khai thác nhu cầu.
- 12 tình huống xử lý từ chối.
- Mẫu tin nhắn chăm sóc khách hàng.
- Nhập CSV bảng hàng, tìm kiếm và lọc trạng thái.
- Công cụ ước tính khoản vay.
- Checklist luyện mở đầu cuộc gọi.

## Chạy website
GitHub Pages sử dụng file `index.html` tại thư mục gốc của nhánh `main`.

Vào **Settings → Pages → Build and deployment**, chọn **Deploy from a branch**, branch **main**, folder **/(root)** rồi Save.

## Lưu ý
Bảng hàng nhập từ CSV được lưu trong localStorage của trình duyệt trên thiết bị hiện tại, không đồng bộ giữa các thiết bị và không có cơ sở dữ liệu. Giá, tình trạng căn, pháp lý và chính sách chỉ được sử dụng sau khi đối chiếu tài liệu chính thức còn hiệu lực.

CSV cần các cột: `ma_can,loai_can,dien_tich,gia_ty,trang_thai`.

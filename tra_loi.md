# S10_B03 – Ô Mưa Phùn

## Vì sao biểu mẫu tìm kiếm dùng GET thay vì POST?

Tìm kiếm chỉ lấy thông tin sản phẩm và không làm thay đổi dữ liệu trên máy chủ. Khi dùng GET, từ khóa nằm trong địa chỉ trang nên người dùng có thể lưu hoặc chia sẻ đường dẫn để tìm lại cùng từ khóa. Với POST, từ khóa nằm trong phần thân yêu cầu nên chỉ sao chép địa chỉ trang sẽ không giữ được từ khóa.

Ví dụ, khi nhập “ô” rồi bấm **Tìm**, trình duyệt gửi yêu cầu đến `/tim-kiem?tu_khoa=%C3%B4`.

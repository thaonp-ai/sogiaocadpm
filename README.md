# Sổ giao ca Xưởng Phụ trợ

Website sổ giao nhận ca trưởng ca Xưởng Phụ trợ – Nhà máy Đạm Phú Mỹ.

- Chạy trên **Cloudflare Workers**, dữ liệu lưu ở **D1** (database `so-giao-ca`, biến `DB`).
- `worker.js` chứa cả giao diện và API (`/api/...`). Bảng dữ liệu tự tạo ở lần chạy đầu; danh sách nhân sự và thiết bị ban đầu được nạp sẵn.
- Lần đầu mở website: tạo tài khoản quản trị. Sau đó cấp tài khoản cho mọi người ở tab **Tài khoản** (nhập từ Excel).
- Cập nhật danh sách nhân sự / thiết bị: tab **Tài khoản** › **Nạp danh sách nhân sự** / **Nạp danh sách thiết bị**.
- **Đăng nhập dùng chung với Xưởng Phụ Trợ** (28/12/2026): mở sogiaoca.xuongphutro.com khi chưa đăng nhập → tự chuyển sang trang đăng nhập của xuongphutro.com rồi quay lại. Máy chủ hỏi `xuongphutro.com/api/auth/me` qua service binding `XPT` (Worker `xuongphutrodpm`). Tài khoản cùng tên đã có ở đây giữ vai trò ở đây; chưa có thì tự tạo (quản trị Xưởng Phụ Trợ → admin, còn lại → Chỉ xem). Đăng xuất ở đây = đăng xuất cả Xưởng Phụ Trợ. Tài khoản riêng của Sổ giao ca vẫn dùng được (nút dưới, hoặc mở `?local=1`).

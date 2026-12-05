# Sổ giao ca Xưởng Phụ trợ

Website sổ giao nhận ca trưởng ca Xưởng Phụ trợ – Nhà máy Đạm Phú Mỹ.

- Chạy trên **Cloudflare Workers**, dữ liệu lưu ở **D1** (database `so-giao-ca`, biến `DB`).
- `worker.js` chứa cả giao diện và API (`/api/...`). Bảng dữ liệu tự tạo ở lần chạy đầu; danh sách nhân sự và thiết bị ban đầu được nạp sẵn.
- Lần đầu mở website: tạo tài khoản quản trị. Sau đó cấp tài khoản cho mọi người ở tab **Tài khoản** (nhập từ Excel).
- Cập nhật danh sách nhân sự / thiết bị: tab **Tài khoản** › **Nạp danh sách nhân sự** / **Nạp danh sách thiết bị**.

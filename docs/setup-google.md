# Kết nối Google

Bản cài chính thức có sẵn cấu hình Google. Người dùng không cần nhập Client ID, secret hoặc URL dịch vụ. Hồ sơ Google đang chờ duyệt, nên Google có thể hiện cảnh báo ứng dụng chưa xác minh.

| Thiết bị | Cách đăng nhập |
|---|---|
| Windows | **Kết nối tài khoản Google** → đăng nhập và cấp quyền trong trình duyệt |
Local, USB và chuyển ảnh qua Wi-Fi không cần tài khoản Google.

## Google Drive

Kết nối rồi **Lưu kết nối** ngay; chưa cần chọn thư mục. Tài khoản đã lưu nằm ở **Cài đặt → Tài khoản đã kết nối**. Mở lại nguồn, vào **Nâng cao → Chọn / đổi thư mục** để chọn nhiều thư mục bất cứ lúc nào. Nguồn chưa có thư mục được lưu ở trạng thái tắt. Sau khi chọn thư mục, **Lưu & áp dụng** để bắt đầu dùng ảnh.

Wallta yêu cầu quyền đọc Drive và dùng API để đọc các thư mục ảnh đã chọn. Xóa nguồn sẽ xóa kết nối của nguồn đó, không xóa ảnh gốc trên Drive. Thu hồi toàn bộ quyền tại [Google Account permissions](https://myaccount.google.com/permissions).

## Google Photos

Kết nối tài khoản rồi **Mở Google Photos**, chọn ảnh và bấm **Done**. Quay lại Wallta và chờ ảnh nhập xong trước khi lưu. Mở nguồn đã lưu và bấm **Chọn lại ảnh** để thay bộ ảnh; hủy lần chọn mới giữ bộ ảnh cũ.

Photos Picker chỉ cấp quyền cho những ảnh đã chọn. Wallta tải bản sao về thiết bị, không tự đồng bộ album. Xóa nguồn đã nhập sẽ xóa bản sao do Wallta quản lý, giữ ảnh gốc trong Google Photos. Tích hợp Ambient cũ dành riêng cho project được Google duyệt trong Photos Partner Program.

## Bản tự build

- **Windows:** tạo OAuth client loại Desktop app; cung cấp JSON qua biến môi trường WALLTA_GOOGLE_OAUTH_CLIENT_JSON khi build, hoặc WALLTA_GOOGLE_OAUTH_CLIENT_FILE để chạy thử local. Không commit file credential. Callback loopback và PKCE được Wallta quản lý.
- **Drive công khai:** tạo API key giới hạn cho Drive API. Trong Nâng cao, nhập link/ID thư mục công khai và API key. Không dùng key để thay thế OAuth cho ảnh riêng.

OAuth scopes: drive.readonly, photospicker.mediaitems.readonly và quyền email để hiển thị tài khoản. Dùng project ở chế độ Testing thì thêm tài khoản vào Test users.

Relay Laravel trong thư mục [relay](../relay/README.md) vẫn có cho các bản cũ hoặc triển khai riêng. Bản Windows chính thức không yêu cầu nhập URL relay.

Tài liệu chính thức: [Photos Picker](https://developers.google.com/photos/picker/guides/get-started-picker), [OAuth for desktop apps](https://developers.google.com/identity/protocols/oauth2/native-app).

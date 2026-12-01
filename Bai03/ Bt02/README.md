# BÀI TẬP 02 – CLIPBOARDAPP

## 1. Thông tin sinh viên

- Họ và tên: Võ Thành Phúc
- Mã sinh viên: CDCNTT18A22
- Lớp: CD-CNT18A
- Môn học: Lập trình React Native
- Bài 3: Sử dụng API trong React Native

## 2. Link ứng dụng Expo

- Tên ứng dụng: ClipboardApp
- Link Expo: [DÁN_LINK_EXPO_VÀO_ĐÂY](https://snack.expo.dev/@thanhphuc79/clipboardapp)

## 3. Mục tiêu

Xây dựng ứng dụng quản lý văn bản sử dụng Clipboard API để sao chép, dán và xóa nội dung, kết hợp Keyboard API để điều khiển bàn phím.

## 4. Nội dung thực hiện

- Tạo ô nhập nội dung văn bản.
- Thiết kế ba nút Sao chép, Dán và Xóa.
- Hiển thị nội dung được dán từ Clipboard.
- Tự động ẩn bàn phím sau khi sao chép.
- Hiển thị số ký tự đang nhập.
- Kiểm tra trường hợp chưa nhập nội dung.
- Hiển thị thông báo kết quả thao tác.
- Sử dụng bộ nhớ dự phòng khi Web chặn Clipboard.

## 5. Các thành phần sử dụng

| Thành phần | Chức năng |
|---|---|
| View | Bố trí giao diện |
| Text | Hiển thị văn bản |
| TextInput | Nhập nội dung |
| TouchableOpacity | Tạo nút chức năng |
| Clipboard | Sao chép và dán văn bản |
| Keyboard | Điều khiển bàn phím |
| useState | Quản lý trạng thái |
| useRef | Lưu nội dung dự phòng |
| StyleSheet | Định dạng giao diện |
| Ionicons | Hiển thị biểu tượng |
| Platform | Phân biệt Web và điện thoại |
| ScrollView | Cuộn giao diện |

## 6. Hình ảnh giao diện và kết quả

### 6.1. Giao diện ban đầu

<img width="729" height="690" alt="image" src="https://github.com/user-attachments/assets/c3a606ce-3f43-4ed2-ba07-6414b45a0524" />

### 6.2. Nhập nội dung văn bản

<img width="671" height="203" alt="image" src="https://github.com/user-attachments/assets/9b62b053-bf85-40cb-b950-5a653b0f21e1" />

### 6.3. Hiển thị số ký tự

<img width="90" height="38" alt="image" src="https://github.com/user-attachments/assets/1d77019a-e8d2-4568-8626-c36c059f4972" />

### 6.4. Sao chép nội dung và ẩn bàn phím

<img width="664" height="357" alt="image" src="https://github.com/user-attachments/assets/93554b07-bf1c-4b52-8dfa-9ff4a9094c29" />

### 6.5. Dán nội dung

<img width="696" height="266" alt="image" src="https://github.com/user-attachments/assets/21861819-2716-404d-ae66-6defc49687a9" />

### 6.6. Xóa nội dung

<img width="676" height="108" alt="image" src="https://github.com/user-attachments/assets/8a19866a-faee-4093-abfc-4ba8e911d32a" />

## 7. Kết quả dự kiến

- Giao diện đơn giản, rõ ràng và dễ sử dụng.
- Thực hiện được các chức năng sao chép, dán và xóa.
- Tự động ẩn bàn phím sau khi sao chép.
- Số ký tự được cập nhật khi nhập văn bản.
- Hiển thị thông báo khi chưa nhập nội dung.

Lưu ý: Trên Web, ứng dụng sử dụng bộ nhớ dự phòng
nếu trình duyệt không cho phép đọc Clipboard.
Kiểm tra Clipboard thật và bàn phím trên Expo Go.

## 8. Kết luận

Qua bài thực hành, sinh viên hiểu được cách sử dụng
Clipboard API, Keyboard API, quản lý trạng thái và
xử lý sự kiện trong React Native.


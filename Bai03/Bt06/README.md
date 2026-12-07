# BÀI 06: OFFLINE NOTE APP

## 1. Thông tin bài tập

- **Tên ứng dụng:** OfflineNoteApp
- **Nền tảng:** React Native
- **Công cụ thực hiện:** Expo Snack
- **Mục tiêu:** Xây dựng ứng dụng ghi chú có khả năng lưu trữ dữ liệu khi không có kết nối Internet.

## 2. Link ứng dụng Expo

**Expo Snack:** https://snack.expo.dev/@thanhphuc79/offlinenoteapp

## 3. Các chức năng của ứng dụng

- Thêm ghi chú mới.
- Chỉnh sửa ghi chú.
- Xóa ghi chú và xác nhận trước khi xóa.
- Tìm kiếm ghi chú.
- Phân loại ghi chú theo danh mục.
- Đánh dấu ghi chú quan trọng.
- Tự động lưu bản nháp khi ứng dụng chuyển sang chạy nền.
- Khôi phục bản nháp khi mở lại ứng dụng.
- Sao chép và dán nội dung ghi chú.
- Lưu dữ liệu bằng AsyncStorage để sử dụng khi không có Internet.
- Vuốt sang trái để xóa ghi chú, vuốt sang phải để đánh dấu quan trọng.

## 4. Các thành phần và API sử dụng

### App.js
Thành phần chính quản lý dữ liệu, giao diện, thêm, sửa, xóa, tìm kiếm và phân loại ghi chú.

### NoteCard
Thành phần hiển thị từng ghi chú, nội dung, danh mục, ngày tạo và các nút thao tác.

### Các API sử dụng
- AsyncStorage: Lưu và đọc dữ liệu ghi chú.
- AppState: Theo dõi trạng thái hoạt động của ứng dụng.
- Clipboard: Sao chép và dán nội dung.
- Keyboard: Điều khiển bàn phím.
- PanResponder: Xử lý thao tác vuốt.
- Alert: Hiển thị thông báo và xác nhận xóa.

## 5. Hình ảnh giao diện ứng dụng

### 5.1. Giao diện chính

<img width="551" height="651" alt="image" src="https://github.com/user-attachments/assets/ab71d5aa-3ea1-4d2b-8e91-7076c1026223" />

### 5.2. Thêm ghi chú mới

<img width="502" height="269" alt="image" src="https://github.com/user-attachments/assets/cf3f1698-8c23-497c-9f9e-74cd4a5d0b69" />

### 5.3. Chỉnh sửa ghi chú

<img width="517" height="270" alt="image" src="https://github.com/user-attachments/assets/a9ca47c8-5dd9-409a-b6fd-1eb33405b1fe" />

### 5.4. Xóa ghi chú và xác nhận

<img width="1078" height="763" alt="image" src="https://github.com/user-attachments/assets/eac6a1ac-4da9-48de-bc7b-77d88bf325d4" />

### 5.5. Tìm kiếm và phân loại ghi chú

<img width="516" height="82" alt="image" src="https://github.com/user-attachments/assets/91daa1ff-d8fd-46eb-9757-849a13798dcc" />

### 5.6. Đánh dấu ghi chú quan trọng

<img width="527" height="204" alt="image" src="https://github.com/user-attachments/assets/489d7e26-3144-42d7-8e6e-ad0dab612ceb" />

### 5.7. Sao chép và dán nội dung

<img width="464" height="215" alt="image" src="https://github.com/user-attachments/assets/075b18c3-946f-4bd4-9f61-35ca901fa072" />

<img width="486" height="189" alt="image" src="https://github.com/user-attachments/assets/716e18d2-b79e-4c14-8a97-b494c6b52683" />

### 5.8. Danh mục ghi chú

<img width="533" height="433" alt="image" src="https://github.com/user-attachments/assets/21f77a12-0199-4842-9d2b-34d305ae05b6" />

## 7. Kết luận

Ứng dụng OfflineNoteApp đã xây dựng các chức năng quản lý ghi chú cơ bản, hỗ trợ lưu trữ dữ liệu cục bộ, khôi phục bản nháp và thao tác với ghi chú. Ứng dụng được thực hiện bằng React Native và Expo Snack.

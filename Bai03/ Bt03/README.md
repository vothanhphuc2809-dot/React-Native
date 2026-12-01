# BÀI TẬP 03 – SCREENAPP

## 1. Thông tin sinh viên

- Họ và tên: Võ Thành Phúc
- Mã sinh viên: CDCNTT18A22
- Lớp: CD-CNT18A
- Môn học: Lập trình React Native
- Bài 3: Sử dụng API trong React Native

## 2. Link ứng dụng Expo

- Tên ứng dụng: ScreenApp
- Link Expo: https://snack.expo.dev/@thanhphuc79/-screenapp
  
## 3. Mục tiêu

Xây dựng ứng dụng nhận diện kích thước màn hình sử dụng API useWindowDimensions() trong React Native để xác định chiều rộng, chiều cao, hướng màn hình và tự động điều chỉnh bố cục danh sách sản phẩm.

## 4. Nội dung thực hiện

- Hiển thị chiều rộng và chiều cao vùng hiển thị.
- Xác định giao diện đang ở chế độ ngang hay dọc.
- Thiết kế danh sách gồm sáu thẻ sản phẩm.
- Hiển thị một cột khi vùng hiển thị hẹp.
- Hiển thị hai hoặc ba cột khi vùng hiển thị rộng.
- Tự động cập nhật giao diện khi kích thước cửa sổ thay đổi.
- Tách mỗi thẻ sản phẩm thành một Component riêng.
- Hiển thị tên, mô tả và giá của từng sản phẩm.

## 5. Các thành phần sử dụng

| Thành phần | Chức năng |
|---|---|
| View | Bố trí giao diện |
| Text | Hiển thị nội dung văn bản |
| ScrollView | Cuộn danh sách sản phẩm |
| StyleSheet | Định dạng giao diện |
| useWindowDimensions() | Lấy chiều rộng và chiều cao vùng hiển thị |
| ProductCard | Component hiển thị thẻ sản phẩm |
| Props | Truyền dữ liệu vào Component |
| map() | Hiển thị danh sách sản phẩm |
| flexDirection | Sắp xếp các thẻ sản phẩm |
| flexWrap | Tự động xuống dòng |
| Math.round() | Làm tròn kích thước hiển thị |

### 5.1. Component App.js

- Khai báo danh sách gồm sáu sản phẩm.
- Lấy chiều rộng và chiều cao vùng hiển thị.
- Xác định chế độ ngang hoặc dọc.
- Tính toán số cột và chiều rộng thẻ sản phẩm.
- Hiển thị danh sách bằng Component ProductCard.

### 5.2. Component ProductCard.js

- Nhận dữ liệu sản phẩm và chiều rộng thông qua props.
- Hiển thị tên sản phẩm.
- Hiển thị mô tả sản phẩm.
- Hiển thị giá sản phẩm.
- Tái sử dụng Component cho cả sáu sản phẩm.

### 6. Hình ảnh minh họa

### 6.1. Hiển thị chiều rộng và chiều cao vùng hiển thị

<img width="358" height="146" alt="image" src="https://github.com/user-attachments/assets/7e5ba89a-0847-4f05-ae77-8d550acefa60" />

### 6.2. Giao diện chế độ dọc – 1 cột

<img width="383" height="684" alt="image" src="https://github.com/user-attachments/assets/a2776914-cef1-4716-a12d-153962a7d81e" />

### 6.3. Giao diện hiển thị 2 cột

<img width="827" height="689" alt="image" src="https://github.com/user-attachments/assets/15ec941c-d7e2-48c2-b00d-0186e6d50c81" />

### 6.4. Giao diện chế độ ngang – 3 cột

<img width="989" height="685" alt="image" src="https://github.com/user-attachments/assets/6ab92a10-e12b-4025-a4b6-3d52d66288ed" />


## 7. Kết quả dự kiến

- Giao diện đơn giản, rõ ràng và dễ sử dụng.
- Hiển thị chính xác chiều rộng và chiều cao vùng hiển thị.
- Xác định được chế độ ngang hoặc dọc.
- Hiển thị đầy đủ sáu thẻ sản phẩm.
- Tự động thay đổi bố cục giữa một, hai và ba cột.
- Tự động cập nhật khi kích thước cửa sổ thay đổi.
- Sử dụng Component ProductCard riêng để hiển thị sản phẩm.

Ứng dụng đã chạy thành công trên Expo Snack ở chế độ Web. Giao diện đã hiển thị đầy đủ sáu sản phẩm với bố cục ba cột.

## 8. Kết luận

Qua bài thực hành, sinh viên hiểu được cách sử dụng API useWindowDimensions(), cách nhận diện hướng màn hình, xây dựng giao diện Responsive, truyền dữ liệu thông

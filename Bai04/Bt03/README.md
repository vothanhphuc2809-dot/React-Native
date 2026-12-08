# BÀI 04 – BÀI TẬP 03
# STUDENTAPP – NEXUS CAMPUS

## 1. Giới thiệu ứng dụng

StudentApp là ứng dụng quản lý sinh viên và lớp học
được xây dựng bằng React Native trên Expo Snack.

Ứng dụng sử dụng giao diện NEXUS CAMPUS và cơ sở
dữ liệu SQLite để quản lý, tìm kiếm, sắp xếp,
thống kê và lưu trữ thông tin sinh viên.

## 2. Link ứng dụng Expo

- Tên ứng dụng: StudentApp
- Môi trường: Expo Snack SDK 56
- Nền tảng kiểm thử: Android và web

link expo: https://snack.expo.dev/@thanhphuc79/studentapp

## 3. Công nghệ sử dụng

- React Native
- Expo Snack
- Expo SQLite
- React Native Paper
- Expo Vector Icons
- React Hooks
- SQL

## 4. Thiết kế cơ sở dữ liệu

### Bảng classes

| Trường | Kiểu dữ liệu |
|---|---|
| id | INTEGER PRIMARY KEY |
| name | TEXT UNIQUE |

### Bảng students

| Trường | Kiểu dữ liệu |
|---|---|
| id | INTEGER PRIMARY KEY |
| class_id | INTEGER |
| code | TEXT UNIQUE |
| fullname | TEXT |
| email | TEXT |
| phone | TEXT |
| score | REAL |

Hai bảng có quan hệ một–nhiều thông qua
khóa ngoại students.class_id.

Dữ liệu mẫu gồm:
- 3 lớp học.
- 20 sinh viên.

## 5. Chức năng ứng dụng

- Thêm, sửa, xóa và hiển thị lớp học.
- Thêm, sửa, xóa và hiển thị sinh viên.
- Tìm kiếm theo mã hoặc họ tên sinh viên.
- Lọc sinh viên theo lớp.
- Sắp xếp theo họ tên hoặc điểm.
- Thống kê số lượng sinh viên từng lớp.
- Tính điểm trung bình từng lớp.
- Kiểm tra dữ liệu đầu vào.
- Không cho phép trùng mã sinh viên.
- Sử dụng truy vấn SQL có tham số.
- Lưu trữ dữ liệu bằng SQLite.
- Tách module cơ sở dữ liệu khỏi giao diện.

## 6. Các component

| Component | Chức năng |
|---|---|
| Header | Hiển thị tiêu đề và thống kê tổng quan |
| Navigation | Chuyển đổi màn hình |
| StudentCard | Hiển thị thông tin sinh viên |
| ClassCard | Hiển thị thông tin lớp học |
| StudentForm | Thêm và sửa sinh viên |
| ClassForm | Thêm và sửa lớp học |
| SearchFilter | Tìm kiếm, lọc và sắp xếp |
| Statistics | Thống kê sinh viên và điểm |
| ConfirmDialog | Xác nhận thao tác xóa |

### Khởi tạo SQLite

```javascript
db = await SQLite.openDatabaseAsync('campus.db');
```

### Thêm lớp học bằng truy vấn có tham số

```javascript
await database.runAsync(
  'INSERT INTO classes(name) VALUES (?)',
  [validName]
);
```

### Xóa sinh viên

```javascript
await database.runAsync(
  'DELETE FROM students WHERE id = ?',
  [id]
);
```

### Thống kê số lượng và điểm trung bình

```sql
SELECT
  classes.id,
  classes.name,
  COUNT(students.id) AS total,
  COALESCE(
    ROUND(AVG(students.score), 2),
    0
  ) AS average
FROM classes
LEFT JOIN students
ON classes.id = students.class_id
GROUP BY classes.id, classes.name;
```

## 8. Hình ảnh minh chứng

### Ảnh 01 – Giao diện chính

<img width="767" height="655" alt="image" src="https://github.com/user-attachments/assets/2feae0b4-c509-49e4-80d7-011037762bdc" />

<img width="762" height="668" alt="image" src="https://github.com/user-attachments/assets/0deb31c2-ca81-4f9d-9ad7-b929e1739828" />

### Ảnh 02 – Danh sách sinh viên

<img width="764" height="613" alt="image" src="https://github.com/user-attachments/assets/83aa6611-7b77-4478-8f3e-0adf4305ca2e" />

<img width="764" height="579" alt="image" src="https://github.com/user-attachments/assets/d1497eef-db67-4d49-9b7f-c3c5668094e9" />

<img width="751" height="605" alt="image" src="https://github.com/user-attachments/assets/7c255f0b-5249-4770-9e86-391db2d570dc" />

<img width="742" height="565" alt="image" src="https://github.com/user-attachments/assets/da3f0e0c-7e8e-4c2e-abf8-5da64bedcd5d" />

<img width="719" height="565" alt="image" src="https://github.com/user-attachments/assets/1bc7c184-1447-4ec2-a300-6649658b012a" />

<img width="759" height="554" alt="image" src="https://github.com/user-attachments/assets/80beea22-a505-4b37-90f9-002a30d7400a" />

<img width="745" height="574" alt="image" src="https://github.com/user-attachments/assets/8f507fac-c179-4cd7-a830-49cd505be703" />

<img width="733" height="529" alt="image" src="https://github.com/user-attachments/assets/d196baf7-aa7c-4319-9eac-afa4e37ab999" />

<img width="723" height="560" alt="image" src="https://github.com/user-attachments/assets/d63101ec-bdfd-4258-a836-826f52d6becc" />

<img width="738" height="579" alt="image" src="https://github.com/user-attachments/assets/4a8b1823-1b44-4ad9-8a1a-bf509b4b6d00" />

<img width="718" height="308" alt="image" src="https://github.com/user-attachments/assets/46a9c1e2-7592-47ff-8e8f-6d96a71706bf" />

### Ảnh 03 – Thêm sinh viên

<img width="488" height="499" alt="image" src="https://github.com/user-attachments/assets/59b702fb-c0e3-4934-bba2-d36238adec09" />

### Ảnh 04 – Chỉnh sửa sinh viên

<img width="426" height="92" alt="image" src="https://github.com/user-attachments/assets/d15f6452-34de-4471-b499-e7fd3a979140" />

### Ảnh 05 – Xóa sinh viên

<img width="238" height="82" alt="image" src="https://github.com/user-attachments/assets/066334c2-be3b-4b91-ae19-865a3b327a59" />

### Ảnh 10 – Tìm kiếm sinh viên

<img width="732" height="129" alt="image" src="https://github.com/user-attachments/assets/31bd56f9-bf7b-4129-a7f1-291a77fda64e" />

### Ảnh 11 – Lọc theo lớp

<img width="381" height="79" alt="image" src="https://github.com/user-attachments/assets/704bdb52-4dc5-4aad-86f5-ed2571d3cb57" />

### Ảnh 12 – Sắp xếp sinh viên

<img width="338" height="89" alt="image" src="https://github.com/user-attachments/assets/6119d388-d40b-410c-9d49-7ce6db8f0712" />

### Ảnh 13 – Thống kê

<img width="554" height="559" alt="image" src="https://github.com/user-attachments/assets/5df6d681-2da1-4912-b002-050216579c30" />

### Ảnh 15 – Kiểm tra sau khi khởi động lại

<img width="547" height="393" alt="image" src="https://github.com/user-attachments/assets/2cf5045b-fccf-4cf2-9796-422dba872a59" />

### Ảnh 16 – Danh sách lớp học

<img width="535" height="559" alt="image" src="https://github.com/user-attachments/assets/6078e30d-8f48-4baf-8cc2-0b38deb37e41" />

### Ảnh 17 – Thêm lớp học

<img width="491" height="246" alt="image" src="https://github.com/user-attachments/assets/f7b16eb7-1bea-4bba-9bc9-a3b393670db9" />

### Ảnh 04 – Sửa lớp học

<img width="491" height="234" alt="image" src="https://github.com/user-attachments/assets/b4389c19-4749-4777-95b6-3c136a0e2e5c" />

### Ảnh 05 – Xóa lớp học

<img width="495" height="249" alt="image" src="https://github.com/user-attachments/assets/e1088214-781c-42f5-ae78-d8f618c513f6" />

## 9. Hướng dẫn chạy ứng dụng

1. Mở link Expo Snack.
2. Chọn nền tảng Android.
3. Khởi tạo cơ sở dữ liệu SQLite.
4. Thực hiện các chức năng quản lý sinh viên,
   lớp học, tìm kiếm và thống kê.

Lưu ý: Sử dụng Android để kiểm thử expo-sqlite
do môi trường Web của Expo Snack có giới hạn
hỗ trợ SQLite.

## 10. Kết luận

Ứng dụng StudentApp được xây dựng nhằm đáp ứng
các yêu cầu quản lý sinh viên và lớp học bằng SQLite.

Mã nguồn được tổ chức thành các component riêng,
tách biệt giao diện và xử lý cơ sở dữ liệu,
giúp thuận tiện cho việc bảo trì và phát triển.


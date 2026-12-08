# BÀI TẬP 02 – NOTEBOOKAPP

## 1. Giới thiệu ứng dụng

- Tên ứng dụng: NotebookApp
- Chủ đề giao diện: ZEN NOTES
- Môn học: Lập trình React Native
- Bài 4 – Bài tập 02
- Môi trường phát triển: Expo Snack
- Expo SDK: 56
- Thư viện: expo-file-system

NotebookApp là ứng dụng quản lý sổ tay cá nhân,
cho phép người dùng thêm, sửa, xóa, tìm kiếm
và phân loại ghi chú.

Ứng dụng sử dụng File System để lưu trữ
danh sách ghi chú dưới dạng tệp JSON,
hỗ trợ sao lưu và khôi phục dữ liệu.

## 2. Link ứng dụng Expo Snack

https://snack.expo.dev/@thanhphuc79/-notebookapp

## 3. Các chức năng của ứng dụng

- Thêm ghi chú mới.
- Chỉnh sửa ghi chú.
- Xóa ghi chú có xác nhận.
- Tìm kiếm ghi chú theo từ khóa.
- Tìm kiếm tiếng Việt không dấu.
- Phân loại ghi chú theo danh mục.
- Hiển thị số lượng ghi chú từng danh mục.
- Hiển thị danh sách bằng FlatList.
- Lưu dữ liệu vào tệp notes.json.
- Đọc dữ liệu khi khởi động ứng dụng.
- Sao lưu vào tệp notes_backup.json.
- Khôi phục dữ liệu từ bản sao lưu.
- Xóa toàn bộ dữ liệu chính.
- Kiểm tra dữ liệu đầu vào.
- Xử lý tệp không tồn tại.
- Xử lý dữ liệu JSON không hợp lệ.

## 4. Công nghệ sử dụng

- React Native.
- Expo Snack.
- JavaScript.
- Expo File System.
- React Hooks: useState, useEffect, useRef.
- FlatList.
- TextInput.
- Modal.
- Pressable.
- StyleSheet.

## 5. Cấu trúc thư mục

<img width="234" height="602" alt="image" src="https://github.com/user-attachments/assets/aabe8238-ae03-4b6b-b7e5-7dac5e919075" />

## 6. Các component 

### 6.1. App.js

Quản lý danh sách ghi chú, trạng thái tìm kiếm,
danh mục và các chức năng xử lý dữ liệu.

```javascript
const [notes, setNotes] = useState([]);
const [search, setSearch] = useState('');
const [category, setCategory] = useState('Tất cả');
```

Sử dụng FlatList để hiển thị danh sách ghi chú.

```javascript
<FlatList
  data={filteredNotes}
  keyExtractor={(item) => item.id}
  renderItem={({ item }) => (
    <NoteCard
      note={item}
      onEdit={openEdit}
      onDelete={handleDelete}
      disabled={busy || invalid}
    />
  )}
/>
```

### 6.2. Header

Hiển thị tên ứng dụng, tổng số ghi chú
và nút thêm ghi chú mới.

```javascript
<Header
  count={notes.length}
  onAdd={openAdd}
  disabled={busy || invalid}
/>
```

[Mã nguồn Header.js](./components/Header.js)

### 6.3. CategoryStats

Thống kê số lượng ghi chú theo từng danh mục.

```javascript
const count = item.name === 'Tất cả'
  ? notes.length
  : notes.filter(
      (note) => note.category === item.name
    ).length;
```

Các danh mục gồm:

- Học tập.
- Công việc.
- Cá nhân.
- Ý tưởng.
- Khác.

### 6.4. SearchBar

Cho phép nhập từ khóa tìm kiếm ghi chú.

```javascript
<TextInput
  value={value}
  onChangeText={onChange}
  placeholder="Tìm ghi chú..."
  style={styles.input}
/>
```

Tìm kiếm theo mã, tiêu đề, nội dung và danh mục.

```javascript
const matchesSearch = normalize(
  note.id + ' ' +
  note.title + ' ' +
  note.content + ' ' +
  note.category
).includes(keyword);
```

### 6.5. NoteCard

Hiển thị thông tin của từng ghi chú, gồm:

- Mã ghi chú.
- Tiêu đề.
- Nội dung.
- Danh mục.
- Ngày cập nhật.

```javascript
<Text style={styles.id}>
  #{note.id}
</Text>

<Text style={styles.title}>
  {note.title}
</Text>

<Text style={styles.content}>
  {note.content}
</Text>

<Text style={styles.date}>
  {new Date(note.updatedAt)
    .toLocaleString('vi-VN')}
</Text>
```

### 6.6. NoteForm

Hiển thị hộp thoại thêm hoặc chỉnh sửa ghi chú.

```javascript
const [title, setTitle] = useState('');
const [content, setContent] = useState('');
const [category, setCategory] = useState('Học tập');
```

Kiểm tra tính hợp lệ của dữ liệu đầu vào.

```javascript
if (!title.trim()) {
  setError('Vui lòng nhập tiêu đề.');
  return;
}

if (!content.trim()) {
  setError('Vui lòng nhập nội dung.');
  return;
}
```


### 6.7. BackupPanel

Hiển thị thông tin tệp dữ liệu chính,
tệp sao lưu và các nút thao tác.

```javascript
<BackupPanel
  backupInfo={backupInfo}
  mode={STORAGE_MODE}
  onBackup={handleBackup}
  onRestore={handleRestore}
  onClear={handleClear}
  busy={busy}
  invalid={invalid}
/>
```

Các chức năng:

- Sao lưu toàn bộ ghi chú.
- Khôi phục từ bản sao lưu.
- Xóa dữ liệu chính.
- Hiển thị số lượng ghi chú đã sao lưu.

### 6.8. ConfirmDialog

Hiển thị hộp thoại xác nhận trước khi xóa,
sao lưu hoặc khôi phục dữ liệu.

```javascript
<ConfirmDialog
  visible={!!dialog}
  title={dialog?.title || ''}
  message={dialog?.message || ''}
  danger={dialog?.danger}
  onCancel={() => setDialog(null)}
  onConfirm={confirmAction}
/>
```

### 6.9. Categories

Khai báo tên danh mục, biểu tượng,
màu chữ và màu nền tương ứng.

```javascript
{
  name: 'Học tập',
  icon: '📚',
  color: '#2563EB',
  background: '#DBEAFE',
}
```

## 7. Xử lý dữ liệu bằng File System

### 7.1. Khai báo thư viện

```javascript
import * as FileSystem from 'expo-file-system/legacy';
```

### 7.2. Khai báo đường dẫn tệp

```javascript
const DIRECTORY = FileSystem.documentDirectory;

const NOTES_FILE = DIRECTORY
  ? DIRECTORY + 'notes.json'
  : null;

const BACKUP_FILE = DIRECTORY
  ? DIRECTORY + 'notes_backup.json'
  : null;
```

### 7.3. Cấu trúc dữ liệu ghi chú

Ví dụ một ghi chú được lưu dưới dạng JSON:

```json
{
  "id": "N001",
  "title": "Ôn tập React Native",
  "content": "Ôn lại FlatList và React Hooks.",
  "category": "Học tập",
  "updatedAt": "2026-12-08T02:00:00.000Z"
}
```

### 7.4. Lưu danh sách ghi chú

```javascript
export async function saveNotes(notes) {
  validateNotes(notes);

  await writeFile(
    'notes.json',
    NOTES_FILE,
    JSON.stringify(notes, null, 2)
  );
}
```

Trên thiết bị Android hoặc iOS,
hàm writeFile sử dụng:

```javascript
await FileSystem.writeAsStringAsync(
  path,
  content
);
```

### 7.5. Đọc dữ liệu khi khởi động

```javascript
const result = await loadNotes();

setNotes(result.notes);
```

Đọc nội dung tệp:

```javascript
return await FileSystem.readAsStringAsync(path);
```

### 7.6. Xử lý tệp không tồn tại

```javascript
if (!exists) {
  await saveNotes([]);

  return {
    notes: [],
    warning: 'Đã tạo tệp notes.json mới.',
  };
}
```

### 7.7. Kiểm tra dữ liệu không hợp lệ

```javascript
if (!Array.isArray(data)) {
  throw new Error(
    'Dữ liệu không phải danh sách ghi chú.'
  );
}
```

Ứng dụng kiểm tra thêm mã ghi chú,
tiêu đề, nội dung, danh mục,
ngày cập nhật và mã bị trùng.

Nếu dữ liệu không hợp lệ, ứng dụng
hiển thị cảnh báo thay vì tự ý ghi đè tệp.

### 7.8. Sao lưu dữ liệu

```javascript
export async function backupNotes(notes) {
  validateNotes(notes);

  await writeFile(
    'notes_backup.json',
    BACKUP_FILE,
    JSON.stringify(notes, null, 2)
  );

  return notes.length;
}
```

### 7.9. Khôi phục dữ liệu

```javascript
const restored = await restoreNotes();

setNotes(restored);
setInvalid(false);
setSearch('');
setCategory('Tất cả');
```

### 7.10. Xóa toàn bộ dữ liệu

```javascript
export async function clearNotes() {
  await saveNotes([]);
  return [];
}
```

## 8. Hình ảnh minh chứng

### 8.1. Cấu trúc thư mục

<img width="235" height="596" alt="image" src="https://github.com/user-attachments/assets/fb399e82-38cb-4b3e-82ef-72d95bcf685c" />

### 8.2. Thư viện Expo File System

<img width="688" height="231" alt="image" src="https://github.com/user-attachments/assets/35c2219b-510b-47c1-8d4f-1d58212daa88" />

### 8.3. Giao diện ban đầu

<img width="615" height="663" alt="image" src="https://github.com/user-attachments/assets/ca92ba23-4af2-43d8-9832-baf75965f03a" />

### 8.4. Form thêm ghi chú

<img width="598" height="259" alt="image" src="https://github.com/user-attachments/assets/419d2a8e-e0c0-4c12-8585-8ab251a750ca" />

### 8.5. Kiểm tra tiêu đề bỏ trống

<img width="469" height="110" alt="image" src="https://github.com/user-attachments/assets/2c952b7a-e64d-410e-95e3-029ca73403b3" />

### 8.6. Kiểm tra nội dung bỏ trống

<img width="470" height="174" alt="image" src="https://github.com/user-attachments/assets/755868ee-42aa-4999-b2bf-39e39c7352da" />

### 8.7. Thêm ghi chú thành công

<img width="628" height="112" alt="image" src="https://github.com/user-attachments/assets/6e481d24-3c2c-4cf1-a703-f85e0de07046" />

### 8.8. Danh sách 7 ghi chú

<img width="661" height="532" alt="image" src="https://github.com/user-attachments/assets/eca8dc5d-16e4-43a4-a372-117c1a216a70" />

<img width="646" height="488" alt="image" src="https://github.com/user-attachments/assets/295c7b93-acdb-41e5-b5cf-3d51c4a915ce" />

<img width="637" height="495" alt="image" src="https://github.com/user-attachments/assets/cf7b9167-0c9b-4ee3-a835-593797433cb9" />

<img width="649" height="265" alt="image" src="https://github.com/user-attachments/assets/16d396f0-69b7-4fa2-8495-a3fa388ba8f1" />

### 8.9. Thống kê theo danh mục

<img width="658" height="296" alt="image" src="https://github.com/user-attachments/assets/c31f6531-86d1-40b5-bc1a-d28417763cab" />

### 8.10. Form chỉnh sửa ghi chú

<img width="637" height="122" alt="image" src="https://github.com/user-attachments/assets/fb53ee9e-8cde-4a25-bb3d-cea36f0fe8ca" />

### 8.11. Chỉnh sửa thành công

<img width="628" height="99" alt="image" src="https://github.com/user-attachments/assets/f427b050-2fc3-45a1-a3c1-e97dd482ed8c" />

### 8.12. Tìm kiếm ghi chú

<img width="680" height="87" alt="image" src="https://github.com/user-attachments/assets/6d6744ab-d24b-4757-8d15-4b593f650f44" />

### 8.13. Không tìm thấy ghi chú

<img width="654" height="430" alt="image" src="https://github.com/user-attachments/assets/1776ecad-a1bf-43c0-8360-8076aaca4285" />

### 8.14. Lọc theo danh mục

<img width="667" height="318" alt="image" src="https://github.com/user-attachments/assets/c846b0e7-eb96-4c82-8f5b-db7680fcb5f6" />

### 8.15. Xác nhận xóa ghi chú

<img width="406" height="248" alt="image" src="https://github.com/user-attachments/assets/a0e78349-e639-4c2e-9329-0757bf1dd5ee" />

### 8.16. Xóa ghi chú thành công

<img width="645" height="108" alt="image" src="https://github.com/user-attachments/assets/1e3a5376-dd82-438d-a2a1-a79a610236d7" />

### 8.17. Xác nhận sao lưu

<img width="393" height="262" alt="image" src="https://github.com/user-attachments/assets/afbdee5c-00c3-4a52-bed1-bc89f9d1c981" />

### 8.18. Sao lưu thành công 6 ghi chú

<img width="594" height="81" alt="image" src="https://github.com/user-attachments/assets/12f591c1-0f89-476a-9e8a-9d0bc0e1cb0a" />

### 8.19. Xác nhận xóa toàn bộ dữ liệu

<img width="393" height="275" alt="image" src="https://github.com/user-attachments/assets/77113670-79e2-4dad-a909-c807be8dd7ec" />

### 8.20-. Danh sách rỗng sau khi xóa

<img width="605" height="416" alt="image" src="https://github.com/user-attachments/assets/cc241f87-9329-4324-b9fb-47538eac760f" />

### 8.21. Xác nhận khôi phục dữ liệu

<img width="395" height="273" alt="image" src="https://github.com/user-attachments/assets/a2ff4623-0da2-48f3-8f06-dc6651461bc8" />

### 8.22. Khôi phục thành công 6 ghi chú

<img width="634" height="120" alt="image" src="https://github.com/user-attachments/assets/f1ebbde6-0d37-4902-8acb-52a27906a566" />

## 9. Kiểm thử ứng dụng

| STT | Nội dung kiểm thử | Kết quả mong đợi |
|---|---|---|
| 1 | Thêm ghi chú | Hiển thị ghi chú mới |
| 2 | Tiêu đề rỗng | Hiển thị cảnh báo |
| 3 | Nội dung rỗng | Hiển thị cảnh báo |
| 4 | Sửa ghi chú | Cập nhật nội dung và thời gian |
| 5 | Xóa ghi chú | Giảm số lượng ghi chú |
| 6 | Tìm kiếm | Hiển thị kết quả phù hợp |
| 7 | Lọc danh mục | Hiển thị đúng danh mục |
| 8 | Thống kê | Đếm đúng số lượng |
| 9 | Tạo 10 ghi chú | Tổng số bằng 10 |
| 10 | Đóng và mở lại | Dữ liệu được giữ nguyên |
| 11 | Sao lưu | Bản sao lưu chứa 10 ghi chú |
| 12 | Xóa dữ liệu | Danh sách chính bằng 0 |
| 13 | Khôi phục | Danh sách trở lại 10 ghi chú |
| 14 | Tệp không tồn tại | Tạo danh sách rỗng |
| 15 | Dữ liệu không hợp lệ | Hiển thị cảnh báo |
| 16 | Chưa có bản sao lưu | Thông báo lỗi phù hợp |

## 10. Kiểm thử sao lưu và khôi phục

### Bước 1: Tạo dữ liệu

Tạo 10 ghi chú thuộc các danh mục:

| Danh mục | Số lượng |
|---|---:|
| Học tập | 2 |
| Công việc | 1 |
| Cá nhân | 1 |
| Ý tưởng | 2 |
| Khác | 0 |
| Tổng cộng | 6 |

### Bước 2: Sao lưu

Nhấn nút Sao lưu và xác nhận.

Kết quả mong đợi:
notes_backup.json chứa đủ 10 ghi chú.

### Bước 3: Xóa dữ liệu

Nhấn nút Xóa dữ liệu và xác nhận.

Kết quả mong đợi:

- Dữ liệu chính: 0 ghi chú.
- Bản sao lưu: 6 ghi chú.

### Bước 4: Khôi phục

Nhấn nút Khôi phục và xác nhận.

Kết quả mong đợi:
toàn bộ 6 ghi chú xuất hiện trở lại.

### Bước 5: Kiểm tra lưu trữ

Đóng hoàn toàn ứng dụng và mở lại
trên Android hoặc iOS.

Kiểm tra số lượng và nội dung ghi chú
có được giữ nguyên hay không.

Kết quả thực tế: cập nhật sau khi kiểm thử.

## 11. Hướng dẫn chạy ứng dụng

### Trên Expo Snack

1. Truy cập link NotebookApp ở mục 2.
2. Mở ứng dụng.
3. Chọn Web để xem thử giao diện.

### Trên điện thoại

1. Cài đặt Expo Go tương thích.
2. Mở NotebookApp trên Expo Snack.
3. Chọn My Device.
4. Quét mã QR để chạy ứng dụng.
5. Kiểm tra trạng thái FILE SYSTEM.
6. Thực hiện các chức năng kiểm thử.

### Lưu ý về môi trường

Chế độ WEB DEMO sử dụng bộ nhớ tạm
để xem thử giao diện và các thao tác.

Để kiểm thử lưu trữ tệp JSON thực tế,
cần sử dụng Android hoặc iOS
ở chế độ FILE SYSTEM.

## 12. Kết luận

NotebookApp được xây dựng bằng React Native
và thư viện Expo File System.

Ứng dụng hỗ trợ quản lý ghi chú,
tìm kiếm, phân loại, thống kê,
lưu trữ, sao lưu và khôi phục dữ liệu.

Mã nguồn được tổ chức thành các component
riêng biệt, giúp dễ quản lý và bảo trì.

---

**ZEN NOTES – NotebookApp**

**React Native | Expo | File System**


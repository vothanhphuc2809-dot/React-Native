# BÀI TẬP 01 – SETTINGSAPP

## 1. Giới thiệu ứng dụng

- Tên ứng dụng: SettingsApp
- Tên giao diện: AURORA SETTINGS
- Môn học: Lập trình React Native
- Bài 4 – Bài tập 01
- Môi trường phát triển: Expo Snack
- Thư viện: AsyncStorage

SettingsApp là ứng dụng quản lý thông tin và
cài đặt cá nhân, cho phép người dùng tùy chỉnh
giao diện, ngôn ngữ, cỡ chữ và thông báo.

Toàn bộ cấu hình được lưu bằng AsyncStorage
và tự động khôi phục khi mở lại ứng dụng.

## 2. Link ứng dụng Expo Snack

https://snack.expo.dev/@thanhphuc79/-settingsapp

## 3. Yêu cầu và chức năng

- Nhập và chỉnh sửa họ tên.
- Nhập và chỉnh sửa email.
- Lựa chọn ngôn ngữ Tiếng Việt hoặc English.
- Thay đổi cỡ chữ nhỏ, vừa và lớn.
- Chuyển đổi giao diện sáng và tối.
- Bật/tắt tùy chọn thông báo bằng Switch.
- Tự động lưu cấu hình bằng AsyncStorage.
- Tự động khôi phục cấu hình khi mở lại.
- Khôi phục cài đặt mặc định.
- Hiển thị hộp thoại xác nhận trước khi đặt lại.

## 4. Công nghệ sử dụng

- React Native.
- Expo Snack.
- JavaScript.
- React Hooks: useState, useEffect, useRef.
- AsyncStorage.
- TextInput.
- Switch.
- Pressable.
- Modal.
- ScrollView.
- StyleSheet.

## 5. Cấu trúc thư mục

  <img width="244" height="450" alt="image" src="https://github.com/user-attachments/assets/96bba796-382f-437e-8bca-5c63cd4d4d98" />

## 6. Các component và mã nguồn

### 6.1. App.js

Quản lý trạng thái cấu hình, giao diện,
ngôn ngữ và kết nối các component.

```javascript
const [settings, setSettings] = useState({
  ...DEFAULT_SETTINGS,
});
```

[Mã nguồn App.js](./App.js)

### 6.2. Header

Hiển thị tên ứng dụng, tiêu đề và trạng thái
lưu cấu hình.

```javascript
<Header
  theme={theme}
  status={t[status]}
  t={t}
/>
```

[Mã nguồn Header](./components/Header.js)

### 6.3. ProfileSettings

Cho phép người dùng nhập và cập nhật họ tên,
email. Avatar tự động hiển thị chữ cái đầu
của họ tên.

```javascript
<TextInput
  value={settings.fullName}
  onChangeText={(value) =>
    update('fullName', value)
  }
/>
```

```javascript
<TextInput
  value={settings.email}
  onChangeText={(value) =>
    update('email', value)
  }
/>
```

[Mã nguồn ProfileSettings](./components/ProfileSettings.js)

### 6.4. AppearanceSettings

Cho phép thay đổi ngôn ngữ, cỡ chữ và
chuyển đổi giao diện sáng/tối.

```javascript
const FONT_SIZES = {
  small: 13,
  medium: 15,
  large: 19,
};
```

```javascript
const theme = settings.darkMode
  ? THEMES.dark
  : THEMES.light;
```

```javascript
<Switch
  value={settings.darkMode}
  onValueChange={(value) =>
    update('darkMode', value)
  }
/>
```

[Mã nguồn AppearanceSettings](./components/AppearanceSettings.js)

### 6.5. NotificationSettings

Sử dụng Switch để bật hoặc tắt tùy chọn
thông báo.

```javascript
<Switch
  value={settings.notifications}
  onValueChange={(value) =>
    update('notifications', value)
  }
/>
```

[Mã nguồn NotificationSettings](./components/NotificationSettings.js)

### 6.6. ResetSettings

Hiển thị hộp thoại xác nhận trước khi
khôi phục cài đặt mặc định.

```javascript
const [visible, setVisible] = useState(false);
```

```javascript
onPress={() => {
  setVisible(false);
  onReset();
}}
```

Khi người dùng chọn Hủy, cấu hình hiện tại
được giữ nguyên.

[Mã nguồn ResetSettings](./components/ResetSettings.js)

### 6.7. AsyncStorage

Lưu toàn bộ cấu hình dưới dạng JSON.

```javascript
import AsyncStorage from
  '@react-native-async-storage/async-storage';
```

```javascript
export async function saveSettings(settings) {
  await AsyncStorage.setItem(
    STORAGE_KEY,
    JSON.stringify(settings)
  );
}
```

Đọc và khôi phục cấu hình đã lưu.

```javascript
export async function loadSettings() {
  const data = await AsyncStorage.getItem(
    STORAGE_KEY
  );

  return data
    ? { ...DEFAULT_SETTINGS, ...JSON.parse(data) }
    : { ...DEFAULT_SETTINGS };
}
```

[Mã nguồn storage.js](./utils/storage.js)

### 6.8. Cấu hình mặc định

```javascript
export const DEFAULT_SETTINGS = {
  fullName: '',
  email: '',
  language: 'vi',
  fontSize: 'medium',
  darkMode: false,
  notifications: true,
};
```

Khôi phục cấu hình mặc định:

```javascript
function resetSettings() {
  persistSettings(
    { ...DEFAULT_SETTINGS },
    'restored'
  );
}
```

## 7. Hình ảnh minh chứng

### 7.1. Giao diện mặc định

<img width="717" height="657" alt="image" src="https://github.com/user-attachments/assets/d2e1c865-2d2b-4dcc-b975-2ae7a59cce31" />

<img width="620" height="552" alt="image" src="https://github.com/user-attachments/assets/79899ec9-5c07-48fe-8deb-decab13b8974" />

<img width="608" height="544" alt="image" src="https://github.com/user-attachments/assets/5a87aed8-e487-401b-8e55-22dec2d4c254" />

### 7.2. Thay đổi họ tên và Email

<img width="614" height="427" alt="image" src="https://github.com/user-attachments/assets/49bd8769-7a16-4e7a-9eb2-5f39d0f8dbee" />

### 7.4. Ngôn ngữ Tiếng Việt

<img width="308" height="146" alt="image" src="https://github.com/user-attachments/assets/aae7fba5-a653-4703-aa2e-560e1af082c9" />

### 7.5. Ngôn ngữ English

<img width="293" height="80" alt="image" src="https://github.com/user-attachments/assets/d49f1388-a918-4e36-9578-c59ce291480b" />

### 7.6. Thay đổi cỡ chữ nhỏ , vừa , lớn

<img width="590" height="151" alt="image" src="https://github.com/user-attachments/assets/9dbb3780-fedc-457b-84f9-b6d2ea3da5bb" />

### 7.7. Giao diện tối

<img width="636" height="100" alt="image" src="https://github.com/user-attachments/assets/d2f8733b-8d88-4732-bcb2-b4ee752b023f" />

### 7.8. Giao diện sáng

<img width="703" height="126" alt="image" src="https://github.com/user-attachments/assets/31596ada-0075-416b-9f19-0a133b9b3aea" />

### 7.9. Bật thông báo

<img width="608" height="193" alt="image" src="https://github.com/user-attachments/assets/c012627c-43b2-4971-8b91-3450f94e095a" />

### 7.10. Tắt thông báo

<img width="634" height="200" alt="image" src="https://github.com/user-attachments/assets/af50454b-9313-474b-8030-efebb49efe84" />

### 7.11. Khôi phục dữ liệu sau khi mở lại

<img width="972" height="653" alt="image" src="https://github.com/user-attachments/assets/ebf65bad-62c7-4c0b-b18b-0d3dc362516a" />

### 7.12. Hộp thoại xác nhận đặt lại

<img width="410" height="282" alt="image" src="https://github.com/user-attachments/assets/51c92f49-2a46-4cd0-9c00-98592daf55d2" />

### 7.13. Hủy thao tác đặt lại

<img width="208" height="286" alt="image" src="https://github.com/user-attachments/assets/3368736f-76b9-450d-b6cf-3c2beaf2cd71" />

### 7.14. Khôi phục cài đặt mặc định

<img width="616" height="653" alt="image" src="https://github.com/user-attachments/assets/db18846b-5802-420e-89ac-0e69c6913479" />

## 8. Kiểm thử ứng dụng

| STT | Nội dung kiểm thử | Kết quả mong đợi |
|---|---|---|
| 1 | Nhập họ tên | Hiển thị đúng họ tên |
| 2 | Nhập email | Hiển thị đúng email |
| 3 | Đổi ngôn ngữ | Giao diện đổi ngôn ngữ |
| 4 | Đổi cỡ chữ | Cỡ chữ thay đổi |
| 5 | Bật chế độ tối | Hiển thị giao diện tối |
| 6 | Tắt chế độ tối | Hiển thị giao diện sáng |
| 7 | Bật thông báo | Switch bật |
| 8 | Tắt thông báo | Switch tắt |
| 9 | Đóng và mở lại | Giữ nguyên cấu hình |
| 10 | Nhấn đặt lại | Hiện hộp thoại xác nhận |
| 11 | Nhấn Hủy | Giữ nguyên dữ liệu |
| 12 | Xác nhận đặt lại | Trở về mặc định |

## 9. Kiểm thử AsyncStorage

Các bước thực hiện:

1. Nhập họ tên và email.
2. Chuyển ngôn ngữ sang English.
3. Chọn cỡ chữ Large.
4. Bật giao diện tối.
5. Tắt thông báo.
6. Đợi trạng thái lưu cấu hình thành công.
7. Đóng hoàn toàn ứng dụng.
8. Mở lại ứng dụng.
9. Kiểm tra toàn bộ cấu hình đã nhập.

Kết quả thực tế: cập nhật sau khi kiểm thử.

## 10. Hướng dẫn chạy ứng dụng

### Chạy trên Expo Snack

1. Truy cập đường dẫn Expo Snack ở mục 2.
2. Chọn Web, Android hoặc iOS.
3. Trải nghiệm các chức năng của ứng dụng.

### Chạy trên điện thoại

1. Cài đặt Expo Go.
2. Mở dự án SettingsApp trên Expo Snack.
3. Chọn My Device.
4. Quét mã QR bằng thiết bị tương thích.
5. Kiểm thử các chức năng.

## 11. Kết luận

SettingsApp được xây dựng nhằm đáp ứng
các yêu cầu về quản lý cài đặt cá nhân,
thay đổi giao diện, ngôn ngữ, cỡ chữ
và tùy chọn thông báo.

Ứng dụng sử dụng AsyncStorage để lưu trữ
và khôi phục cấu hình, đồng thời cung cấp
chức năng đặt lại cài đặt có xác nhận.

---

**AURORA SETTINGS – SettingsApp**

**React Native | Expo | AsyncStorage**


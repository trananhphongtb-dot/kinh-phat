# Kinh Phật — APK scaffold

App tra cứu + trắc nghiệm 8 kinh Phật (Pháp Cú, Tâm Kinh, Kim Cang, A Di Đà,
Vu Lan, Địa Tạng, Pháp Hoa, Lăng Nghiêm), tiếng Việt là chính; Pháp Cú đủ
Việt–Anh–Pāli; nghe tự động đọc, chạy offline.

- **App ID:** `com.tranphong.kinhphat`
- **App name:** Kinh Phật
- **Version:** 1.0.$GITHUB_RUN_NUMBER (versionCode = $GITHUB_RUN_NUMBER)
- **Web source:** bản web `kinh-phat` (đã xuất ra `www/index.html` + 8 file JSON
  trong `www/assets/sutras/`)
- **Keystore:** `keystore/kinhphat-release.keystore` (alias `kinhphat`, SHA-1
  `10:6F:9D:6C:76:36:7F:0B:C3:B0:FB:D4:F7:B8:83:38:BB:F9:08:1A`, SHA-256
  `19:25:DE:04:51:F9:BD:BF:05:70:1E:FC:44:8B:FD:50:AE:80:19:D2:45:89:A0:19:69:B4:90:60:B8:C1:CD:81`,
  hết hạn 2054). Mật khẩu trong
  `keystore/storepass.txt` / `keypass.txt` — KHÔNG đưa vào repo.
- **Repo GitHub:** `trananhphongtb-dot/kinh-phat` (chưa tạo — tạo public rồi
  upload qua browser)

## Workflows

- `build-apk.yml` — push lên main → build debug APK (`kinhphat-apk`), ký bằng
  fixed debug keystore ở repo root (giống app Kinh Thánh / Kinh Koran).
- `build-aab.yml` — chạy tay (workflow_dispatch) → build AAB KHÔNG ký
  (`kinhphat-aab-unsigned`); ký local bằng jarsigner với keystore trên
  (giống quy trình Kinh Koran, vì secrets GitHub của Koran bị sai).

## Lưu ý phiên bản (bài học từ app Kinh Thánh)

Capacitor KHÔNG lấy versionName từ package.json — file `android/app/build.gradle`
sinh ra luôn có versionName mặc định `"1.0"`. Khi nâng phiên bản, sửa literal
trong sed của CẢ HAI workflow: sed luôn thay `"1.0"` (mẫu mặc định) thành
version mới, không nối chuỗi từ version cũ.

## Icon

`assets/icon.png` hiện là icon TẠM (hoa sen vàng vẽ bằng PIL trên nền nâu) —
thay bằng icon chính thức trước khi nộp Play Console.

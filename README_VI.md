# BLOX AUTO 0.2 — Khung quan sát màn hình Android

## Bản này có gì?
- Màn hình chính tiếng Việt.
- Yêu cầu quyền hiển thị nút nổi.
- Nút nổi nhỏ có thể mở lại ứng dụng hoặc tự ẩn.
- Nút yêu cầu quyền chia sẻ/chụp màn hình qua MediaProjection.
- Sau khi người dùng đồng ý, dịch vụ nhận các khung hình trong bộ nhớ trên thiết bị.
- Không lưu ảnh và không gửi ảnh lên mạng.

## Chưa có
- Nhận diện NPC viền đỏ / biểu tượng Haki.
- Điều khiển joystick, camera hoặc nút lướt.
- Tự mở SERVER VIP ROBLOX, chọn Roblox VN hoặc tự lặp chu trình.
- Bộ điều khiển tự động hoàn chỉnh.

Đây là bản nền tảng kỹ thuật để kiểm tra quyền và luồng hình ảnh, không phải bot chơi game hoàn chỉnh.

## Build bằng GitHub trên điện thoại
1. Tải ZIP và giải nén bằng ứng dụng quản lý tệp.
2. Mở https://github.com/new và đăng nhập GitHub.
3. Đặt tên repository, ví dụ `BloxAuto-Android`, chọn Public hoặc Private rồi nhấn Create repository.
4. Trong repository, chọn **Add file → Upload files**.
5. Tải lên toàn bộ nội dung trong thư mục `BloxAuto_Android_Project_0_2`, bao gồm thư mục ẩn `.github`.
   - Nếu giao diện web trên điện thoại không tiện tải thư mục ẩn, dùng GitHub Desktop trên máy tính hoặc Git client có hỗ trợ dotfiles.
   - Đảm bảo file `.github/workflows/android.yml` được tải lên đúng đường dẫn.
6. Nhấn **Commit changes**.
7. Mở tab **Actions** → workflow **Build BLOX AUTO APK** → **Run workflow**.
8. Khi workflow xanh thành công, mở lần chạy đó, kéo xuống **Artifacts**.
9. Tải `BloxAuto-debug-apk`, giải nén và lấy `app-debug.apk`.

## Quyền khi chạy
- Quyền hiển thị trên ứng dụng khác: vào Cài đặt Android và cho phép BLOX AUTO.
- Quyền chụp màn hình: bấm nút trong app và xác nhận hộp thoại Android. Hệ thống có thể hiển thị thông báo/chỉ báo đang chia sẻ màn hình.
- Không có cách hợp lệ để app tự cấp các quyền này âm thầm.

## Build requirements
- JDK 17
- Gradle 8.9
- Android SDK Platform 35
- Android Gradle Plugin 8.7.3

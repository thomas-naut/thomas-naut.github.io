# Thomas Naut — Trang cá nhân và chính sách ứng dụng

`index.html` là trang giới thiệu chung. ScreenTransfer có chính sách quyền riêng tư tại `screen-transfer/privacy-policy/`. Cartube có trang riêng tại `cartube/`, chính sách quyền riêng tư tại `cartube/privacy-policy/` và điều khoản dịch vụ tại `cartube/terms-of-service/`.

| Nội dung | File nguồn | Nếu repo là `thomas-naut.github.io` | Nếu repo vẫn là `privacy-policy` |
|---|---|---|---|
| Trang thông tin chung | `index.html` | `https://thomas-naut.github.io/` | `https://thomas-naut.github.io/privacy-policy/` |
| Trang Đèn Pin Đa Năng | `flash-light/privacy-policy/index.html` | `https://thomas-naut.github.io/flash-light/privacy-policy/` | `https://thomas-naut.github.io/privacy-policy/flash-light/privacy-policy/` |
| Chính sách quyền riêng tư ScreenTransfer | `screen-transfer/privacy-policy/index.html` | `https://thomas-naut.github.io/screen-transfer/privacy-policy/` | `https://thomas-naut.github.io/privacy-policy/screen-transfer/privacy-policy/` |
| Trang Cartube | `cartube/index.html` | `https://thomas-naut.github.io/cartube/` | `https://thomas-naut.github.io/privacy-policy/cartube/` |
| Chính sách quyền riêng tư Cartube | `cartube/privacy-policy/index.html` | `https://thomas-naut.github.io/cartube/privacy-policy/` | `https://thomas-naut.github.io/privacy-policy/cartube/privacy-policy/` |
| Điều khoản dịch vụ Cartube | `cartube/terms-of-service/index.html` | `https://thomas-naut.github.io/cartube/terms-of-service/` | `https://thomas-naut.github.io/privacy-policy/cartube/terms-of-service/` |

Repo GitHub hiện đã được đổi tên thành `thomas-naut/thomas-naut.github.io`, nên các URL chính thức là cột `thomas-naut.github.io`. Cột `privacy-policy` chỉ áp dụng nếu nội dung được publish từ một project repo riêng tên `privacy-policy`.

## Cập nhật URL privacy policy trong Google Play Console

1. Chọn đúng ứng dụng: **Đèn Pin Đa Năng**, **ScreenTransfer** hoặc **Cartube**.
2. Mở **Monitor and improve → Policy and programs → App content**.
3. Trong tab **Actioned**, tìm **Privacy policy** và chọn **Manage**. Nếu chưa thấy mục này, kiểm tra tab **Needs attention**.
4. Thay URL bằng URL privacy policy ở hàng tương ứng rồi lưu.

URL cần mở công khai, không yêu cầu đăng nhập. Cartube cũng có liên kết privacy policy và terms of service trong **Cài đặt → Thông tin pháp lý**; cần phát hành bản Android mới để liên kết trong app đến được người dùng. Play Console cần URL privacy policy trong trường riêng. [Hướng dẫn Google Play về App content](https://support.google.com/googleplay/android-developer/answer/9859455)

## Chuẩn bị xác minh Google OAuth cho Cartube

Trang Cartube hiện nêu rõ mục đích ứng dụng, cách dùng dữ liệu Google, tên **Cartube**, liên kết privacy policy và việc app không dùng Google API cho AI NCII. Trước khi gửi lại hồ sơ:

1. Dùng homepage `https://thomas-naut.github.io/cartube/` và privacy policy `https://thomas-naut.github.io/cartube/privacy-policy/`, khớp với user site đang publish.
2. Đặt repo và GitHub Pages ở chế độ public. Mở homepage và privacy policy trong cửa sổ riêng tư để xác nhận trang hiện ra không cần đăng nhập và không chuyển sang URL khác.
3. Trong Google Search Console, thêm URL-prefix property `https://thomas-naut.github.io/cartube/`. Chọn xác minh bằng HTML tag, chèn meta tag Search Console cấp vào phần `<head>` của `cartube/index.html`, publish, rồi bấm Verify. Giữ nguyên tag sau khi xác minh. [Hướng dẫn xác minh quyền sở hữu](https://support.google.com/webmasters/answer/9008080)
4. Trong Google Auth Platform, dùng tên app chính xác `Cartube`, homepage `https://thomas-naut.github.io/cartube/` và privacy policy `https://thomas-naut.github.io/cartube/privacy-policy/`. Đảm bảo URL khớp với trang đã xác minh và app name trên consent screen khớp với trang. Sau khi domain được xác minh, chờ 24 giờ như email hướng dẫn rồi gửi lại verification. [Yêu cầu homepage](https://support.google.com/cloud/answer/13807376) · [Yêu cầu privacy policy](https://support.google.com/cloud/answer/13806988) · [Yêu cầu branding](https://support.google.com/cloud/answer/13804963)

Nếu Search Console hoặc OAuth verification không chấp nhận domain GitHub Pages, hãy dùng domain riêng do bạn kiểm soát và publish cả homepage lẫn privacy policy trên domain đó.

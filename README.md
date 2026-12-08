# Thomas Naut — Trang cá nhân và chính sách ứng dụng

`index.html` là trang giới thiệu chung. Cartube có trang riêng tại `cartube/`, chính sách quyền riêng tư tại `cartube/privacy-policy/` và điều khoản dịch vụ tại `cartube/terms-of-service/`.

| Nội dung | File nguồn | Nếu repo là `thomas-naut.github.io` | Nếu repo vẫn là `privacy-policy` |
|---|---|---|---|
| Trang thông tin chung | `index.html` | `https://thomas-naut.github.io/` | `https://thomas-naut.github.io/privacy-policy/` |
| Trang Đèn Pin Đa Năng | `flash-light/privacy-policy/index.html` | `https://thomas-naut.github.io/flash-light/privacy-policy/` | `https://thomas-naut.github.io/privacy-policy/flash-light/privacy-policy/` |
| Trang Cartube | `cartube/index.html` | `https://thomas-naut.github.io/cartube/` | `https://thomas-naut.github.io/privacy-policy/cartube/` |
| Chính sách quyền riêng tư Cartube | `cartube/privacy-policy/index.html` | `https://thomas-naut.github.io/cartube/privacy-policy/` | `https://thomas-naut.github.io/privacy-policy/cartube/privacy-policy/` |
| Điều khoản dịch vụ Cartube | `cartube/terms-of-service/index.html` | `https://thomas-naut.github.io/cartube/terms-of-service/` | `https://thomas-naut.github.io/privacy-policy/cartube/terms-of-service/` |

Remote hiện tại là `thomas-naut/privacy-policy`. Để trang thông tin nằm ở domain gốc `https://thomas-naut.github.io`, GitHub Pages cần publish từ repo tên chính xác `thomas-naut.github.io`. Dùng URL trong cột tương ứng với repo đang publish; chỉ nhập URL sau khi trang mở được công khai.

## Cập nhật URL privacy policy trong Google Play Console

1. Chọn đúng ứng dụng: **Đèn Pin Đa Năng** hoặc **Cartube**.
2. Mở **Monitor and improve → Policy and programs → App content**.
3. Trong tab **Actioned**, tìm **Privacy policy** và chọn **Manage**. Nếu chưa thấy mục này, kiểm tra tab **Needs attention**.
4. Thay URL bằng URL privacy policy ở hàng tương ứng rồi lưu.

URL cần mở công khai, không yêu cầu đăng nhập. Cartube cũng có liên kết privacy policy và terms of service trong **Cài đặt → Thông tin pháp lý**; cần phát hành bản Android mới để liên kết trong app đến được người dùng. Play Console cần URL privacy policy trong trường riêng. [Hướng dẫn Google Play về App content](https://support.google.com/googleplay/android-developer/answer/9859455)

## Chuẩn bị xác minh Google OAuth cho Cartube

Trang Cartube hiện nêu rõ mục đích ứng dụng, cách dùng dữ liệu Google, tên **Cartube**, liên kết privacy policy và việc app không dùng Google API cho AI NCII. Trước khi gửi lại hồ sơ:

1. Dùng URL đúng theo repo đang publish. Remote của checkout này là `thomas-naut/privacy-policy`, nên GitHub Pages project site dùng homepage `https://thomas-naut.github.io/privacy-policy/cartube/` và privacy policy `https://thomas-naut.github.io/privacy-policy/cartube/privacy-policy/`. Hai URL không có tiền tố `/privacy-policy/` chỉ đúng nếu nội dung được publish từ repo user site `thomas-naut.github.io`.
2. Đặt repo và GitHub Pages ở chế độ public. Mở homepage và privacy policy trong cửa sổ riêng tư để xác nhận trang hiện ra không cần đăng nhập và không chuyển sang URL khác.
3. Trong Google Search Console, thêm URL-prefix property khớp chính xác với homepage công khai ở bước 1. Chọn xác minh bằng HTML tag, chèn meta tag Google cấp vào phần `<head>` của `cartube/index.html`, publish, rồi bấm Verify. Giữ nguyên tag sau khi xác minh. [Hướng dẫn xác minh quyền sở hữu](https://support.google.com/webmasters/answer/9008080)
4. Trong Google Auth Platform, dùng tên app chính xác `Cartube`, homepage `https://thomas-naut.github.io/privacy-policy/cartube/` và privacy policy `https://thomas-naut.github.io/privacy-policy/cartube/privacy-policy/` (nếu đang publish repo này). Hai trang phải mở công khai, thuộc domain đã xác minh và tên trên consent screen phải khớp với trang. Gửi lại verification sau khi mọi mục đã sẵn sàng; Google báo có thể mất 24 giờ để cập nhật trạng thái xác minh domain. [Yêu cầu homepage](https://support.google.com/cloud/answer/13807376) · [Yêu cầu privacy policy](https://support.google.com/cloud/answer/13806988) · [Yêu cầu branding](https://support.google.com/cloud/answer/13804963)

Nếu Search Console hoặc OAuth verification không chấp nhận domain GitHub Pages, hãy dùng domain riêng do bạn kiểm soát và publish cả homepage lẫn privacy policy trên domain đó.

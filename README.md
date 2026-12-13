# zsu! · Trinity Edition

Game nhịp điệu cho **Windows x64** và **Linux x64**, gồm cả Arch Linux và CachyOS.

**[Tải zsu! mới nhất](https://github.com/memchoxd/zsu-releases/releases/latest)** · [Trang cộng đồng](https://zsu-web.onichan.io) · [Danh sách bản phát hành](https://github.com/memchoxd/zsu-releases/releases)

## Cài đặt

Trong mục **Assets** của bản phát hành, chọn tệp theo hệ điều hành của bạn.

| Hệ điều hành | Tệp cần tải | Cách cài |
| --- | --- | --- |
| Windows x64 | `zsu-…-windows-x64-setup.exe` | Mở bộ cài rồi chạy **zsu!** từ Start Menu. |
| Linux x64 | `zsu-…-linux-x64.run` | Mở terminal tại thư mục đã tải và chạy `bash` kèm tên tệp, ví dụ `bash zsu-1.0.5-linux-x64.run`. |

Thoát game trước khi cài thủ công. Bộ cài Linux dùng tài khoản hiện tại, không cần `sudo`. Trên Windows, bộ cài chưa có chữ ký Authenticode. Bạn có thể đối chiếu mã SHA-256 của bộ cài với tệp `SHA256SUMS` trong cùng bản phát hành.

## Cập nhật tự động

Từ **1.0.4**, mỗi lần mở game, zsu! kiểm tra bản ổn định trên GitHub Releases. Nếu có phiên bản mới, game tải bộ cài cho máy bạn, xác minh chữ ký Ed25519 của thông tin phát hành và kiểm tra mã SHA-256 của tệp, sau đó cài đặt và mở lại. Hồ sơ, beatmap đã tải và cài đặt cá nhân được giữ nguyên.

- Đang dùng **1.0.3 trở xuống**? Cài bản mới nhất thủ công một lần để bật tính năng này.
- Từ **1.0.5**, nút **Thoát** đóng ứng dụng và xóa tệp đang tải dở. Nút này bị vô hiệu hóa khi bắt đầu cài đặt.
- Nếu không thể tải hoặc xác minh bản mới, game tự mở bản hiện tại và thử lại ở lần mở tiếp theo.
- Bạn chỉ cần một bộ cài. Game tự đọc tệp `update.json`.

## Gỡ cài đặt

- **Windows** · Mở Settings → Apps → Installed apps → zsu! → Uninstall.
- **Linux** · Đóng game, sau đó chạy `~/.local/bin/zsu-uninstall`.

Kho này dành cho việc phân phối các bản phát hành. Khi báo lỗi, hãy ghi rõ hệ điều hành, phiên bản và các bước gặp lỗi. Đừng gửi mật khẩu, mã đăng nhập hoặc thư mục hồ sơ cá nhân.

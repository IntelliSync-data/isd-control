<p align="center"><img src="flutter/assets/logo.png" width="220" alt="ISD"></p>

# ISD Control

Ứng dụng điều khiển máy từ xa cho các máy của ISD. Server đã gắn sẵn, cài xong là dùng được.

## Tải về

| Máy | Link tải |
|---|---|
| **Windows** (64-bit), bản cài đặt | [ISDControl-1.5.5-windows-x64-install.exe](https://github.com/IntelliSync-data/isd-control/releases/download/v1.5.5/ISDControl-1.5.5-windows-x64-install.exe) |
| **Windows** (64-bit), chạy luôn không cần cài | [ISDControl-1.5.5-windows-x64-portable.exe](https://github.com/IntelliSync-data/isd-control/releases/download/v1.5.5/ISDControl-1.5.5-windows-x64-portable.exe) |
| **Mac chip Apple** (M1 trở lên) | [ISDControl-1.5.5-macos-apple-silicon.dmg](https://github.com/IntelliSync-data/isd-control/releases/download/v1.5.5/ISDControl-1.5.5-macos-apple-silicon.dmg) |
| **Mac chip Intel** | [ISDControl-1.5.5-macos-intel.dmg](https://github.com/IntelliSync-data/isd-control/releases/download/v1.5.5/ISDControl-1.5.5-macos-intel.dmg) |
| **Ubuntu** 22.04, 24.04 (chip Intel/AMD) | [ISDControl-1.5.5-ubuntu-x64.deb](https://github.com/IntelliSync-data/isd-control/releases/download/v1.5.5/ISDControl-1.5.5-ubuntu-x64.deb) |

Các phiên bản: [Releases](https://github.com/IntelliSync-data/isd-control/releases).

## Cài đặt

**Windows:** chạy file `install.exe`. App chưa ký số nên Windows có thể cảnh báo, chọn cho chạy tiếp.

**Mac:** mở file `.dmg`, kéo ISDControl vào Applications rồi mở. Lần đầu macOS thường sẽ chặn, làm theo phần dưới đây.

### Mac không cho mở app

App chưa ký số với Apple nên macOS báo **"ISDControl" Not Opened** (*chưa được mở*), kèm dòng *Apple could not verify…* (*Apple không thể xác minh…*). Mỗi máy thường chỉ phải làm một lần cho mỗi phiên bản:

1. Ở thông báo đó, bấm **Done** (*Xong*). Đừng bấm **Move to Trash** (*Chuyển vào Thùng rác*), bấm là app bị xoá.
2. Bấm biểu tượng Apple ở góc trên bên trái màn hình → **System Settings** → **Privacy & Security** (*Quyền riêng tư & Bảo mật*).
3. Kéo xuống phần **Security**, tìm dòng nói ISDControl đã bị chặn, bấm **Open Anyway** (*Vẫn mở*).
4. Nếu macOS hỏi lại thì xác nhận mở, rồi nhập mật khẩu đăng nhập của máy Mac.

Không thấy nút **Open Anyway**? Nút này chỉ hiện khoảng một tiếng sau khi app bị chặn. Mở lại ISDControl cho nó báo chặn lần nữa rồi quay lại bước 2. Máy do công ty quản lý mà vẫn không có nút thì nhờ người quản trị máy.

Chỉ làm vậy với file tải từ trang này. Xem thêm [hướng dẫn của Apple](https://support.apple.com/guide/mac-help/open-a-mac-app-from-an-unknown-developer-mh40616/mac).

### Cho phép điều khiển máy Mac

Máy Mac muốn được điều khiển thì bấm **Configure** trong app và cấp các quyền được hỏi. Sau khi cập nhật phiên bản mới, có thể phải cấp lại.

### Ubuntu

Mở Terminal trong thư mục chứa file vừa tải (thường là Downloads) rồi chạy:

```bash
sudo apt install ./ISDControl-1.5.5-ubuntu-x64.deb
```

Cài xong, tìm **ISD Control** trong danh sách ứng dụng. Gỡ ra thì chạy `sudo apt remove isdcontrol`.

Nếu máy Ubuntu dùng Wayland (mặc định ở các bản mới), khi có người điều khiển, máy có thể hỏi chia sẻ màn hình, người ngồi máy phải bấm đồng ý.

## Sử dụng

1. Mở ISD Control trên cả hai máy, đợi góc dưới báo **Ready**.
2. Trên máy điều khiển, nhập **ID** của máy kia rồi bấm **Connect**.
3. Nhập mật khẩu đang hiện trên máy kia.

Chỉ đưa ID và mật khẩu cho người mình tin. Muốn vào máy khi không có ai ngồi đó thì đặt mật khẩu cố định riêng cho từng máy, đừng dùng chung.

## Dành cho người build

Vào **Actions → Build ISD Control → Run workflow** để build thử, hoặc đẩy một tag `v*` để tạo bản phát hành.

Khác với bản gốc: đổi tên và icon (file và service tên `ISDControl`), gắn sẵn server `control.eron.website` cùng khoá công khai, không tự cập nhật từ RustDesk, chỉ build Windows x64, macOS và Ubuntu x64.

## Giấy phép

[AGPL-3.0](LICENCE). This is a modified version of [RustDesk](https://github.com/rustdesk/rustdesk) 1.5.5 (Copyright © Purslane Tech Pte. Ltd.), changed in December 2026. It is not affiliated with or endorsed by RustDesk.

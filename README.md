<p align="center"><img src="flutter/assets/logo.png" width="220" alt="ISD"></p>

# ISD Control

Ứng dụng điều khiển máy từ xa cho các máy của ISD. Server đã gắn sẵn, cài xong là dùng được.

## Tải về

| Máy | Link tải |
|---|---|
| **Windows** (64-bit), bản cài đặt | [ISDControl-1.5.5-windows-x64-install.exe](https://github.com/eronnguyentronghuan/isd-control/releases/download/v1.5.5/ISDControl-1.5.5-windows-x64-install.exe) |
| **Windows** (64-bit), chạy luôn không cần cài | [ISDControl-1.5.5-windows-x64-portable.exe](https://github.com/eronnguyentronghuan/isd-control/releases/download/v1.5.5/ISDControl-1.5.5-windows-x64-portable.exe) |
| **Mac chip Apple** (M1 trở lên) | [ISDControl-1.5.5-macos-apple-silicon.dmg](https://github.com/eronnguyentronghuan/isd-control/releases/download/v1.5.5/ISDControl-1.5.5-macos-apple-silicon.dmg) |
| **Mac chip Intel** | [ISDControl-1.5.5-macos-intel.dmg](https://github.com/eronnguyentronghuan/isd-control/releases/download/v1.5.5/ISDControl-1.5.5-macos-intel.dmg) |

Các phiên bản: [Releases](https://github.com/eronnguyentronghuan/isd-control/releases).

## Cài đặt

**Windows:** chạy file `install.exe`. App chưa ký số nên Windows có thể cảnh báo, chọn cho chạy tiếp.

**Mac:** mở file `.dmg`, kéo ISDControl vào Applications rồi mở. Nếu macOS chặn, vào **System Settings → Privacy & Security** để cho phép. Máy Mac muốn được điều khiển thì bấm **Configure** trong app và cấp các quyền được hỏi.

## Sử dụng

1. Mở ISD Control trên cả hai máy, đợi góc dưới báo **Ready**.
2. Trên máy điều khiển, nhập **ID** của máy kia rồi bấm **Connect**.
3. Nhập mật khẩu đang hiện trên máy kia.

Chỉ đưa ID và mật khẩu cho người mình tin. Muốn vào máy khi không có ai ngồi đó thì đặt mật khẩu cố định riêng cho từng máy, đừng dùng chung.

## Dành cho người build

Vào **Actions → Build ISD Control → Run workflow** để build thử, hoặc đẩy một tag `v*` để tạo bản phát hành.

Khác với bản gốc: đổi tên và icon (file và service tên `ISDControl`), gắn sẵn server `control.eron.website` cùng khoá công khai, không tự cập nhật từ RustDesk, chỉ build Windows x64 và macOS.

## Giấy phép

[AGPL-3.0](LICENCE). This is a modified version of [RustDesk](https://github.com/rustdesk/rustdesk) 1.5.5 (Copyright © Purslane Tech Pte. Ltd.), changed in December 2026. It is not affiliated with or endorsed by RustDesk.
